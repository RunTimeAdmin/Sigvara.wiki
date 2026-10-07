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
- [README.md:70-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L70-L120)
- [architecture.md:10-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L10-L40)

**Section sources**
- [README.md:70-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L70-L120)
- [architecture.md:10-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L10-L40)

## Core Components
- SigvaraIdentity: anchors agent identities, Ed25519 keys, operator control, status transitions, and two-step operator transfer.
- SigvaraStaking: manages bonds, unbonding, slashing initiation/dispute/execution, and proceeds distribution.
- SigvaraReputation: stores computed scores, enforces challenge windows, maturity, evidence roots, and bonded-oracle checks.
- Oracle scoring: pure functions compute six factors; chain helpers provide RPC resilience, slot-race handling, and fee-gating.
- Response cache: LRU cache with revision-based invalidation for expensive evidence responses.

**Section sources**
- [SigvaraIdentity.sol:20-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L20-L158)
- [SigvaraStaking.sol:30-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L30-L184)
- [SigvaraReputation.sol:22-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L22-L78)
- [scoring.js:1-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L1-L156)
- [chain.js:44-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L44-L66)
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
- [README.md:325-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L325-L364)
- [SigvaraReputation.sol:317-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L317-L450)

**Section sources**
- [README.md:325-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L325-L364)
- [SigvaraReputation.sol:317-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L317-L450)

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
- [README.md:271-298](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L271-L298)
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L229-L309)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L305)

**Section sources**
- [README.md:271-298](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L271-L298)
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L229-L309)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L305)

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
5. Adjust maturity rate through governance if necessary; it cannot be set to zero.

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
- [SigvaraReputation.sol:367-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L367-L431)
- [SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L517-L528)

**Section sources**
- [SigvaraReputation.sol:367-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L367-L431)
- [SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L517-L528)

### Slash Dispute Handling
Common symptoms:
- Agent stuck in Suspended state.
- Slash proposal never executed or canceled.
- Dispute freeze persists beyond expected period.

Resolution steps:
1. Initiate slash:
   - Committee calls initiateSlash with victim and evidence hash.
   - Agent becomes Suspended immediately.
2. Dispute:
   - Operator calls disputeSlash within the challenge deadline.
   - Proposal moves to Disputed; stake remains frozen.
3. Resolution:
   - Committee resolves: uphold executes slash; drop cancels and reinstates if bonded.
   - If unresolved, anyone may expireDispute after the resolution period.
4. Execution:
   - Anyone may executeSlash after the challenge period without dispute.
   - Distribution: 50% burn, 25% victim, 25% reporter.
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
C->>S : "resolveDispute(didHash, uphold/drop)"
else "Undisputed"
Any->>S : "executeSlash(didHash)"
S->>I : "updateStatus(Slashed)"
S->>R : "zeroReputation(didHash)"
end
```

**Diagram sources**
- [README.md:229-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L229-L257)
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)

**Section sources**
- [README.md:229-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L229-L257)
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)

### Integration Scenarios
Common symptoms:
- SDK gate rejects agents unexpectedly.
- Agent-to-agent authentication fails.
- On-chain consumers cannot read scores reliably.

Resolution steps:
1. Gate checks:
   - Verify proof validity, replay protection, active status, and threshold.
   - Use a shared NonceStore behind load balancers.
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
- [README.md:300-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L300-L323)

**Section sources**
- [README.md:300-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L300-L323)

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
+cancelSlash()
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
- [SigvaraIdentity.sol:284-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L284-L456)
- [SigvaraStaking.sol:262-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L591)
- [SigvaraReputation.sol:317-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L317-L644)
- [chain.js:411-507](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L411-L507)

**Section sources**
- [SigvaraIdentity.sol:284-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L284-L456)
- [SigvaraStaking.sol:262-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L591)
- [SigvaraReputation.sol:317-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L317-L644)
- [chain.js:411-507](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L411-L507)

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
- [chain.js:90-146](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L90-L146)
- [chain.js:162-195](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L162-L195)
- [chain.js:372-397](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L372-L397)
- [response-cache.js:1-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L34)
- [response-cache.js:35-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L99)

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
- [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L284-L309)
- [SigvaraIdentity.sol:316-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L316-L385)
- [SigvaraIdentity.sol:398-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L398-L456)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L305)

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
- Governance-adjust maturity rate if needed; zero is rejected.

Errors to watch:
- ScoreOutOfRange
- NoScorePending
- ChallengeWindowActive
- IdentityRegistryNotSet
- StakeViewNotSet
- AgentNotRegistered
- AgentSlashed
- AgentNotBonded

**Section sources**
- [SigvaraReputation.sol:367-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L367-L431)
- [SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L517-L528)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L636-L644)

### Oracle Operator Errors
Symptoms:
- Slot taken repeatedly.
- Rate-limited writes.
- Operator standing denied.

Checklist:
- Distinguish slot-taken from real failures using isSlotTaken.
- Classify rate limiting using isRateLimited; do not retry writes.
- Check operatorStanding at startup; ensure wallet is admitted and bonded.
- Use proposeIfEmpty for checker mode to avoid overwriting primary proposals.

Errors to watch:
- ScoreAlreadyPending
- OracleNotBonded
- Provider throttling (-32005, 429)

**Section sources**
- [chain.js:411-461](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L411-L461)
- [chain.js:226-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L226-L241)

### Slash Lifecycle Problems
Symptoms:
- Agent remains Suspended.
- Slash proposal never executed or canceled.
- Dispute freeze persists.

Checklist:
- Verify challenge deadline and dispute deadlines.
- Committee must resolve disputed slashes; otherwise expireDispute after period.
- ExecuteSlash requires undisputed window to have elapsed.
- After execution, identity becomes Slashed and reputation is zeroed.

Errors to watch:
- ChallengePeriodActive
- ChallengePeriodExpired
- SlashAlreadyPending
- SlashNotDisputed
- DisputeResolutionActive

**Section sources**
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)

### Security Incident Response
Key procedures:
- Key compromise:
  - Immediately suspend the agent.
  - Rotate Ed25519 key.
  - Reinstate after rebonding if required.
- Slash dispute:
  - Committee upholds or drops; expired disputes can be cleared.
- Emergency:
  - Follow the security policy and report privately.
  - Coordinate disclosure after fix availability.

**Section sources**
- [README.md:368-377](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L368-L377)
- [SECURITY.md:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/SECURITY.md#L1-L24)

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
  - Slashed stake is partially burned, with portions awarded to victims and reporters. Fees may gate epoch scoring when configured.

Operational questions:
- Why is my score not finalizing?
  - Check factor caps, scorable status, evidence root, and challenge window timing.
- Why does the gate reject my agent?
  - Verify proof validity, replay protection, active status, and threshold.
- How do I recover from a compromised key?
  - Suspend, rotate key, reinstate after rebonding.

**Section sources**
- [README.md:198-219](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L198-L219)
- [README.md:223-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L223-L267)
- [README.md:381-475](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L381-L475)
