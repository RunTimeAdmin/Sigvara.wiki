# Troubleshooting & FAQ

<cite>
**Referenced Files in This Document**   
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [SECURITY.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/SECURITY.md)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [chain.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js)
- [response-cache.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document is a practical troubleshooting and FAQ guide for Sigvara’s ecosystem. It focuses on agent registration, score computation, slash disputes, integration issues, performance tuning, security incident response, diagnostics, known limitations, and planned improvements. The guidance maps directly to the protocol contracts, the oracle implementation, and the SDK usage patterns documented in the repository.

## Project Structure
Sigvara consists of:
- On-chain registries: identity, staking, reputation, and optional oracle bonding.
- Off-chain components: an oracle that computes scores from payment-backed evidence and watchdog flags, plus supporting utilities such as backoff, caching, and metrics.
- SDK and examples: TypeScript helpers for agent-to-agent authentication, gating, DID resolution, and registration flows.

```mermaid
graph TB
subgraph "On-chain"
ID["SigvaraIdentity"]
ST["SigvaraStaking"]
REP["SigvaraReputation"]
end
subgraph "Off-chain"
OR["Oracle"]
SDK["TypeScript SDK"]
CACHE["Response Cache"]
end
OR --> REP
OR --> ID
ST --> ID
ST --> REP
SDK --> REP
SDK --> ID
OR --> CACHE
```

**Diagram sources**
- [overview.md:104-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L157)
- [architecture.md:10-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L10-L42)

**Section sources**
- [overview.md:104-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L157)
- [architecture.md:10-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L10-L42)

## Core Components
- SigvaraIdentity: anchors agent identities, Ed25519 keys, operator control, status transitions, and two-step operator transfer.
- SigvaraStaking: manages bonds, unbonding, slashing initiation/dispute/execution, and proceeds distribution.
- SigvaraReputation: stores computed scores, enforces challenge windows, maturity, evidence roots, and bonded-oracle checks.
- Oracle scoring: pure functions compute six factors; chain helpers provide RPC resilience, slot-race handling, and fee-gating.
- Response cache: LRU cache with revision-based invalidation for expensive evidence responses.

**Section sources**
- [SigvaraIdentity.sol:22-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L162)
- [SigvaraStaking.sol:31-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L223)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [chain.js:69-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L69-L213)
- [response-cache.js:1-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L34)

## Architecture Overview
The system follows an optimistic scoring model:
- The oracle proposes a score with an evidence root.
- A challenge window allows the committee to reject bad proposals.
- Finalization is permissionless after the window.
- Slashing can zero reputation and mark agents terminal.

```mermaid
sequenceDiagram
participant UC as "User / Counterparty"
participant OR as "Oracle"
participant REP as "SigvaraReputation"
participant CM as "Committee"
UC->>OR : "Attestation + settlement tx"
OR->>REP : "proposeReputation(didHash, data, evidenceRoot)"
REP-->>OR : "ScoreProposed"
Note over REP : "Challenge window open"
alt "Committee rejects during window"
CM->>REP : "rejectReputation(didHash)"
REP-->>CM : "ScoreRejected"
else "Window elapses unchallenged"
UC->>REP : "finalizeReputation(didHash)"
REP-->>UC : "ReputationUpdated(totalScore)"
end
```

**Diagram sources**
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [SigvaraReputation.sol:375-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L538)

**Section sources**
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [SigvaraReputation.sol:375-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L538)

## Detailed Component Analysis

### Agent Registration Troubleshooting
Common symptoms:
- Registration reverts with signature or key errors.
- Agent remains PendingBond after deposit.
- Operator cannot rotate key or transfer ownership.

Resolution steps:
1. Verify the agent address signed the registration digest returned by the registry.
   - The digest must be unsigned before signing; wallets apply EIP-191 automatically.
   - Ensure the signer is the agent address itself (EOA or ERC-1271).
2. Confirm the agent is registered and not already present under the same didHash.
3. Deposit stake to reach minimumStake to transition from PendingBond to Active.
4. If key compromise occurred:
   - Suspend the agent immediately.
   - Rotate the Ed25519 public key.
   - Reinstate only after rebonding if needed.
5. For operator transfer:
   - Offer transfer, then accept from the new operator.
   - Transfers are blocked while slash is pending.

```mermaid
flowchart TD
Start(["Registration Entry"]) --> Digest["Compute registrationDigest()"]
Digest --> Sign["Agent signs digest off-chain"]
Sign --> Register["Call registerAgent(agentAddress, pubKey, signature)"]
Register --> Status{"Status = PendingBond?"}
Status --> |Yes| Stake["Deposit stake >= minimumStake"]
Stake --> Activate["updateStatus(PendingBond -> Active)"]
Status --> |No| Error["AlreadyRegistered or BadSignature"]
Activate --> End(["Active"])
Error --> End
```

**Diagram sources**
- [overview.md:332-359](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L332-L359)
- [SigvaraIdentity.sol:242-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L323)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)

**Section sources**
- [overview.md:332-359](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L332-L359)
- [SigvaraIdentity.sol:242-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L323)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)

### Score Computation Troubleshooting
Common symptoms:
- Scores do not finalize.
- Committee rejects proposed scores.
- Evidence verification fails.
- Maturity feels too slow or too fast.

Resolution steps:
1. Check factor caps: each factor must not exceed its maximum.
2. Ensure the agent is scorable:
   - Registered and not slashed.
   - Bonded according to the stake view.
3. Validate evidence root:
   - Rebuild Merkle proof for each payment leaf.
   - Compare against stored evidenceRoots.
4. Use chain timestamps for time-sensitive logic to avoid host clock skew.
5. Adjust maturity rate through governance if necessary; it cannot be set to zero, and on `main` not above 100 points a day.
6. On `main`, finalizing also asks whether the proposer could still make the proposal: if it has lost `ORACLE_ROLE` or its operator standing, `finalizeReputation` reverts `ProposerNotAuthorized` and a replacement proposal (the primary's next epoch, or a checker's `proposeIfEmpty`) takes its place. The Arc testnet proxy has made this check since 26 October 2026 ([arc.md:357-366](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L357-L366), [arc.md:664](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L664-L664)).

```mermaid
flowchart TD
Start(["Score Proposal"]) --> ValidateFactors["Validate factor caps"]
ValidateFactors --> Scorable{"Agent scorable?"}
Scorable --> |No| Reject["Revert: NotRegistered/Slashed/NotBonded"]
Scorable --> |Yes| StorePending["Store PendingScore + evidenceRoot"]
StorePending --> Window{"Challenge window active?"}
Window --> |Reject| Cancel["Committee rejects proposal"]
Window --> |Finalize| Mature["Set matured anchor and timestamp"]
Mature --> End(["Live score"])
```

**Diagram sources**
- [SigvaraReputation.sol:433-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L433-L518)
- [SigvaraReputation.sol:656-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L656-L667)

**Section sources**
- [SigvaraReputation.sol:433-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L433-L518)
- [SigvaraReputation.sol:656-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L656-L667)

### Slash Dispute Handling
Common symptoms:
- Agent stuck in Suspended state.
- Slash proposal never executed or canceled.
- Dispute freeze persists beyond expected period.

Resolution steps:
1. Initiate slash:
   - Committee calls initiateSlash with victim and evidence hash.
   - Agent becomes Suspended immediately.
   - On `main` it reverts `SlashCooldownActive` if a proposal for the agent was dropped less than one challenge period ago.
2. Dispute:
   - Operator calls disputeSlash within the challenge deadline.
   - Proposal moves to Disputed; stake remains frozen.
3. Resolution:
   - On `main` the admin resolves, not the committee: uphold executes the slash, but only after the challenge deadline fixed when the slash was filed (`ChallengePeriodActive` before then); drop cancels at any time and reinstates if bonded. The admin can also `vetoSlash` a pending or disputed proposal. The Arc testnet contracts have worked this way since 26 October 2026. An uphold is also refused once the dispute can be expired (`DisputeResolutionExpired`), on the testnet since the staking upgrade of 28 October 2026.
   - If unresolved, anyone may expireDispute after the resolution period (14 days).
4. Execution:
   - Anyone may executeSlash after the challenge period without dispute, as long as the reporter still holds the committee role. On `main`, a pending slash that nobody executes can be dropped by anyone with `expireSlash` 14 days after its deadline, so execute promptly. Until someone does, it can still be executed, so a late execution and an expiry race, and whichever lands first stands ([0005-governance-and-emergency-powers.md:253-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md#L253-L255)).
   - Distribution: 75% burn, 25% victim, nothing to the reporter.
   - Identity marked Slashed; reputation zeroed.

```mermaid
sequenceDiagram
participant V as "Victim"
participant C as "Committee"
participant S as "SigvaraStaking"
participant I as "SigvaraIdentity"
participant R as "SigvaraReputation"
V->>C : "Report agent + evidence"
C->>S : "initiateSlash(didHash, victim, evidenceHash)"
S->>I : "updateStatus(Suspended)"
Note over S : "Challenge period begins"
alt "Operator disputes"
Op->>S : "disputeSlash(didHash)"
Admin->>S : "resolveDispute(didHash, uphold/drop)"
else "Undisputed"
Any->>S : "executeSlash(didHash)"
S->>I : "updateStatus(Slashed)"
S->>R : "zeroReputation(didHash)"
end
```

**Diagram sources**
- [overview.md:268-297](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L268-L297)
- [SigvaraStaking.sol:482-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L800)

**Section sources**
- [overview.md:268-297](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L268-L297)
- [SigvaraStaking.sol:482-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L800)

### Integration Scenarios
Common symptoms:
- SDK gate rejects agents unexpectedly.
- Agent-to-agent authentication fails.
- On-chain consumers cannot read scores reliably.

Resolution steps:
1. Gate checks:
   - Verify proof validity, replay protection, active status, and threshold.
   - Use a shared NonceStore with an atomic `consume` behind load balancers, and set `instances: 'multiple'` so the gate refuses to start without one.
2. Agent-to-agent auth:
   - Verifier issues a challenge payload including DID, nonce, and timestamp.
   - Prover signs with Ed25519 private key.
   - Verifier resolves public key from chain and verifies signature and threshold.
3. On-chain reads:
   - Use getTotalScore/meetsThreshold for decisions.
   - Handle provider failures gracefully; consider retries and backoff.

```mermaid
sequenceDiagram
participant A as "Agent A"
participant B as "Agent B"
participant ID as "SigvaraIdentity"
participant REP as "SigvaraReputation"
B->>A : "Challenge : SIGVARA-VERIFY : {DID} : {nonce} : {timestamp}"
A->>A : "Sign payload with Ed25519"
A->>B : "{did, signature}"
B->>ID : "getIdentity(didHash)"
ID-->>B : "{pubKey, status}"
B->>REP : "meetsThreshold(didHash, threshold)"
REP-->>B : "true/false"
alt "Valid and meets threshold"
B-->>A : "Action permitted"
else "Invalid or below threshold"
B-->>A : "Rejected"
end
```

**Diagram sources**
- [overview.md:361-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L361-L384)

**Section sources**
- [overview.md:361-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L361-L384)

## Dependency Analysis
Key dependencies:
- SigvaraStaking depends on SigvaraIdentity for status and operator checks.
- SigvaraReputation depends on SigvaraIdentity for scorable checks and optionally on an operator bond registry.
- Oracle chain helpers depend on ethers contracts and implement backoff, slot-race detection, and rate-limit classification.

```mermaid
classDiagram
class SigvaraIdentity {
+registerAgent()
+rotatePublicKey()
+updateStatus()
+offerOperatorTransfer()
+acceptOperatorTransfer()
}
class SigvaraStaking {
+depositStake()
+initiateWithdrawal()
+claimWithdrawal()
+initiateSlash()
+disputeSlash()
+resolveDispute()
+expireDispute()
+expireSlash()
+cancelSlash()
+vetoSlash()
+executeSlash()
}
class SigvaraReputation {
+proposeReputation()
+proposeIfEmpty()
+finalizeReputation()
+rejectReputation()
+zeroReputation()
+getTotalScore()
+verifyEvidence()
}
class ChainHelpers {
+readWithBackoff()
+isSlotTaken()
+isRateLimited()
+proposeScore()
+finalizeScore()
+getPendingScore()
+getTotalScore()
}
SigvaraStaking --> SigvaraIdentity : "status checks"
SigvaraReputation --> SigvaraIdentity : "scorable checks"
ChainHelpers --> SigvaraReputation : "propose/finalize"
ChainHelpers --> SigvaraIdentity : "identity queries"
```

**Diagram sources**
- [SigvaraIdentity.sol:297-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L470)
- [SigvaraStaking.sol:325-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L800)
- [SigvaraReputation.sol:375-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L824)
- [chain.js:1074-1214](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1074-L1214)

**Section sources**
- [SigvaraIdentity.sol:297-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L470)
- [SigvaraStaking.sol:325-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L800)
- [SigvaraReputation.sol:375-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L824)
- [chain.js:1074-1214](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1074-L1214)

## Performance Considerations
Gas optimization tips:
- Batch operations where possible; avoid redundant reads in hot paths.
- Prefer paged accessors for large operator agent lists.
- Use view calls locally when safe (e.g., didHash derivation verified once per process).
- Avoid unnecessary token approvals; check allowance before depositing.

Query performance:
- Use readWithBackoff for transient RPC failures; distinguish genuine reverts from node errors.
- Chunk log scans to respect provider limits and checkpoint progress frequently.
- Cache stake view contract instance to reduce repeated lookups.

Caching strategies:
- Use response cache for expensive endpoints like evidence generation.
- Size cache by serialized bytes; evict least-recently-used entries.
- Invalidate via revision tokens rather than explicit invalidation calls.

**Section sources**
- [chain.js:239-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L239-L254)
- [chain.js:380-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L380-L469)
- [chain.js:669-698](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L669-L698)
- [response-cache.js:1-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L34)
- [response-cache.js:35-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L123)

## Troubleshooting Guide

### Agent Registration Issues
Symptoms:
- BadRegistrationSignature or AlreadyRegistered.
- PendingBond never becomes Active.
- Cannot rotate key or transfer operator.

Checklist:
- Confirm agent signed the registration digest returned by the registry.
- Ensure the agent address is not already registered.
- Deposit stake at least equal to minimumStake to activate.
- For key compromise: suspend, rotate key, reinstate after rebonding.
- For operator transfer: offer then accept; transfers blocked during slash pending.

Errors to watch:
- BadRegistrationSignature
- AlreadyRegistered
- InsufficientCollateral
- TransferWhileSlashPending
- SlashSuspensionLocked

**Section sources**
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [SigvaraIdentity.sol:330-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L330-L399)
- [SigvaraIdentity.sol:412-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L412-L470)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)

### Score Computation Failures
Symptoms:
- proposeReputation reverts with factor out-of-range.
- finalizeReputation reverts with NoScorePending or ChallengeWindowActive.
- Evidence verification returns false.

Checklist:
- Validate all six factors against their caps.
- Ensure agent is scorable (registered, not slashed, bonded).
- Recompute evidence root and verify leaf proofs.
- Use chain timestamps for timing checks.
- Governance-adjust maturity rate if needed; zero is rejected, and on `main` so is anything above 100 points a day.
- On `main`, `finalizeReputation` reverts `ProposerNotAuthorized` for a proposal whose proposer has lost its standing; a replacement proposal supersedes it.

Errors to watch:
- ScoreOutOfRange
- NoScorePending
- ChallengeWindowActive
- ProposerNotAuthorized
- IdentityRegistryNotSet
- StakeViewNotSet
- AgentNotRegistered
- AgentSlashed
- AgentNotBonded

**Section sources**
- [SigvaraReputation.sol:433-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L433-L518)
- [SigvaraReputation.sol:656-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L656-L667)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)

### Oracle Operator Errors
Symptoms:
- Slot taken repeatedly.
- Rate-limited writes.
- Operator standing denied.

Checklist:
- Distinguish slot-taken from real failures using isSlotTaken.
- Classify rate limiting using isRateLimited; do not retry writes.
- Check operatorStanding at startup; ensure wallet is admitted and bonded.
- Use proposeIfEmpty for checker mode to avoid overwriting primary proposals. It also replaces a pending proposal whose proposer has lost its authority, on the Arc testnet since 26 October 2026 (the September contract reverted for any pending proposal).
- Tell a transaction the oracle would not sign (a fee above `MAX_FEE_GWEI` or a worst-case cost above `MAX_TX_COST`) or never saw mined from the contract refusing it: they are counted in `sigvara_oracle_tx_refused_total{reason}`, and the cause is the RPC.
- If the oracle will not start, read the first lines of its log. It names every numeric setting it cannot use, a wrong `ORACLE_MODE`, a key that is not 64 hex characters (the value is never printed), a non-loopback bind with no write credential, a state file it cannot use, and an RPC on a chain other than `EXPECTED_CHAIN_ID`.

Errors to watch:
- ScoreAlreadyPending
- OracleNotBonded
- ProposerNotAuthorized
- AlreadyCharged (the oracle counts it as paid)
- Provider throttling (-32005, 429)

**Section sources**
- [chain.js:1074-1154](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1074-L1154)
- [read-retry.js:75-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/read-retry.js#L75-L83)
- [chain.js:508-523](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L508-L523)

### Slash Lifecycle Problems
Symptoms:
- Agent remains Suspended.
- Slash proposal never executed or canceled.
- Dispute freeze persists.

Checklist:
- Verify challenge deadline and dispute deadlines.
- The admin must resolve disputed slashes; otherwise expireDispute after period.
- ExecuteSlash requires undisputed window to have elapsed, and the reporter to still hold the committee role (`ReporterNotAuthorized` otherwise).
- On `main`, a pending slash that nobody executes or cancels can be expired with `expireSlash` once 14 days have passed since its deadline.
- On Arc testnet, since 5 November 2026, two keepers execute a slash once its deadline has passed, unless its agent is on `KEEPER_SKIP_AGENTS`; on 19 November 2026 the primary keeper executed its first, against one of the simulation's ring agents, in [this transaction](https://explorer.testnet.arc.io/tx/0x801de41e50e7113b23c942265feea145d56f53cae6d8f483c85f9c2d14633337). They do not execute past the lapse. Read `[keeper] run at block N: ...` in `docker logs sigvara-keeper` ([operations-runbook.md:820-829](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L820-L829)). `scripts/check-live.mjs services` fails when a Pending slash is more than six hours past its deadline, unless it is held on purpose.
- After execution, identity becomes Slashed and reputation is zeroed.

Errors to watch:
- ChallengePeriodActive
- ChallengePeriodExpired
- SlashAlreadyPending
- SlashNotDisputed
- DisputeResolutionActive
- DisputeResolutionExpired
- SlashCooldownActive
- ExecutionPeriodActive
- VictimIsReporter, VictimIsCommittee and VictimIsAdmin, when filing

**Section sources**
- [SigvaraStaking.sol:482-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L800)

### Security Incident Response
Key procedures:
- Key compromise:
  - Immediately suspend the agent.
  - Rotate Ed25519 key.
  - Reinstate after rebonding if required.
- Slash dispute:
  - The admin upholds or drops; expired disputes can be cleared.
- Emergency:
  - Follow the security policy and report privately.
  - Coordinate disclosure after fix availability.

**Section sources**
- [overview.md:429-438](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L429-L438)
- [SECURITY.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/SECURITY.md)

## Conclusion
This guide consolidates common failure modes across registration, scoring, slashing, and integration, with concrete resolutions mapped to the protocol contracts and oracle implementation. Use the diagnostic helpers for RPC resilience, classify slot races and throttling correctly, and rely on evidence roots and maturity mechanics to maintain trustworthiness. For ongoing issues, consult the security policy and coordinate responsibly.

## Appendices

### Frequently Asked Questions

Conceptual questions:
- What does the reputation score represent?
  - It is a normalized, capped sum of six factors derived from payment-backed attestations, community flags, external trust, and counterparty standing. Only bonded agents are scored.
- How does staking work?
  - Operators deposit stake to back agents. Bonds enable slashing; withdrawals enter an unbonding queue still subject to slash sweeps.
- What is the protocol economics model?
  - Slashed stake is mostly burned: 75% goes to the burn address and 25% is credited to the victim, and the committee member who filed the slash takes nothing. Fees may gate epoch scoring when configured.

Operational questions:
- Why is my score not finalizing?
  - Check factor caps, scorable status, evidence root, and challenge window timing.
- Why does the gate reject my agent?
  - Verify proof validity, replay protection, active status, and threshold.
- How do I recover from a compromised key?
  - Suspend, rotate key, reinstate after rebonding.
- Are the testnet services up?
  - [sigvara.xyz/status](https://sigvara.xyz/status) reads each one from its public endpoint in your browser: the oracle operators and their last epoch, disagreements between them, and how far behind the event index is. The team runs them, so it is their own report of themselves. A second card shows how the scores spread and what followed each band.
- How do I check an agent from my own service or contract?
  - [sigvara.xyz/integrate](https://sigvara.xyz/integrate) has the call: `isTrusted(agent, minScore, minBond)` on `SigvaraReader`, at `0x99B15D0a2cdaf8610D3fBa6C7c0ed2D48b34fa17` on Arc testnet. It tells you about an address, not that your caller controls it.

**Section sources**
- [overview.md:237-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L237-L258)
- [overview.md:262-328](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L262-L328)
- [overview.md:442-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L442-L546)
