# Protocol Architecture

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [whitepaper.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md)
- [0001-erc8004-as-identity-layer.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [index.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts)
- [SigvaraReader.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
- [0004-operator-custody.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0004-operator-custody.md)
- [0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)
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

## Introduction
Sigvara is a computed-reputation and staked-slashing layer built on top of ERC-8004 identity and feedback registries. It turns on-chain payment history, verified outcomes, community flags, and external trust into a normalized reputation score, then enforces economic accountability through bonds and slashing. The oracle computes scores off-chain and publishes them to `SigvaraReputation`, where they are subject to a challenge window before finalization. Agents register with a deterministic DID, post stake, and become slashable only after bonding. Consumers gate access using the matured score, while CounterAudit and watchdog scanners feed positive and negative signals into the system.

This document explains how identity management, reputation scoring, and staking/slashing interact; how payment attestations flow through the oracle to final scores; the trust model and security assumptions; ERC-8004 integration and DID methodology; component interactions between smart contracts, oracle services, and client applications; the optimistic scoring model with challenge windows; the bonded operator system; technology stack decisions; trade-offs; and scalability considerations.

**Section sources**
- [overview.md:1-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L1-L17)
- [whitepaper.md:10-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md#L10-L29)

## Project Structure
The repository separates protocol logic, documentation, oracle implementation, SDK, deployment scripts, tests, and site assets:

- Contracts under `src/` implement identity, reputation, staking, and oracle-bond accounting.
- Documentation under `docs/` describes architecture, reputation model, payment-backed attestations, ERC-8004 adoption, tokenomics, and readiness reviews.
- The oracle service under `oracle/` implements epoch computation, payment scanning, evidence Merkle roots, checker mode, and HTTP endpoints.
- The TypeScript SDK under `packages/sdk/` exposes agent registration, challenge-response verification, staking helpers, gates, and DID utilities.
- Scripts under `script/` deploy and upgrade UUPS proxies; tests cover unit, fuzz, invariant, E2E, and fork scenarios.

```mermaid
graph TB
subgraph "Contracts"
ID["SigvaraIdentity"]
REP["SigvaraReputation"]
STK["SigvaraStaking"]
OB["SigvaraOracleBond"]
end
subgraph "Off-chain"
ORA["Oracle Service<br/>epoch + scoring + scan"]
CA["CounterAudit"]
WD["Watchdog Scanners"]
SDK["SDK / Client Apps"]
end
CA --> |"Attestations"| ORA
WD --> |"Flags"| ORA
ORA --> |"Propose/Finalize"| REP
STK --> |"Slash/Zero Score"| REP
ID --> |"Agent Status + DID"| ORA
ID --> |"Status Checks"| STK
OB --> |"Operator Bond Check"| REP
SDK --> |"Read Scores + Verify Evidence"| REP
```

**Diagram sources**
- [SigvaraIdentity.sol:22-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L32)
- [SigvaraReputation.sol:15-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L77)
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)
- [index.js:1-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L47)

**Section sources**
- [overview.md:104-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L158)
- [architecture.md:1-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L42)

## Core Components
- **SigvaraIdentity**: Stores agent DIDs, operators, Ed25519 public keys, status transitions, transfer offers, and slash-suspension locks. It derives `didHash` deterministically from chain ID and agent address, and gates activation on minimum stake via a stake view.
- **SigvaraReputation**: Stores six-factor reputation data, pending proposals, evidence roots, maturity state, and threshold checks. It enforces factor caps, requires scorable agents, supports optimistic proposal/finalize, committee rejection, and slash-triggered zeroing.
- **SigvaraStaking**: Manages agent bonds, unbonding queues, slash initiation/dispute/resolution/execution, and proceeds distribution. It suspends agents during challenges and zeroes reputation on slash execution.
- **SigvaraOracleBond**: Manages oracle operator performance bonds, admission, exit cooldowns, partial slashing, and active-operator checks used by reputation to gate proposers.
- **Oracle Service**: Computes epochs, scans payments, aggregates factors, builds Merkle evidence roots, proposes or finalizes scores, and runs checker mode for divergence detection.
- **SDK**: Provides agent registration, challenge-response flows, stake deposit helpers, reputation gating, DID parsing/formatting, and cryptographic key utilities.
- **Shared bases and the reader (main)**: all four registries inherit `TimelockedGrants` and `InflowGuard`. With the timelock holding `UPGRADER_ROLE` (the mainnet plan), granting a role that moves funds or changes an agent’s standing takes its delay, while revoking one is instant, and a guardian can pause new registrations, stake deposits, score proposals and bond deposits for three days at a time. `SigvaraReader` is a separate stateless contract that answers `isTrusted`, `isTrustedFresh` and `trust` for on-chain consumers; the protocol itself never calls it. It is deployed on Arc testnet at `0x99B15D0a2cdaf8610D3fBa6C7c0ed2D48b34fa17`.
- **SigvaraValidator**: A separate, non-upgradeable contract, owned by the ERC-8004 publisher's key, that answers ERC-8004 validation requests with the linked agent's spendable score and refuses any answer `SigvaraReputation` does not hold. It is deployed on Arc testnet at `0x66A2F051C32CD897082840fe3bae59Df3833c263`.

**Section sources**
- [SigvaraIdentity.sol:22-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L108)
- [SigvaraReputation.sol:15-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L77)
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)
- [index.js:1-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L47)
- [index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)
- [SigvaraValidator.sol:9-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraValidator.sol#L9-L41)

## Architecture Overview
The high-level signal topology connects signal sources to ERC-8004 registries, Sigvara’s trust layer, and consumers:

```mermaid
graph TB
subgraph "Signal Sources"
PY["Payers<br/>signed outcomes (delivered)"]
CA["CounterAudit<br/>seals packets, carries payer outcomes"]
WD["Watchdog scanners<br/>rug / abuse flags"]
end
subgraph "ERC-8004 Identity + Feedback"
EID["Identity Registry<br/>agent identity"]
EREP["Reputation Registry<br/>raw feedback"]
end
subgraph "Sigvara Trust Layer"
ORA["Reputation Oracle<br/>computes the score"]
REP["SigvaraReputation<br/>computed-score anchor"]
STK["SigvaraStaking<br/>bonds + slashing"]
end
CONS["SDK · Consumers · On-chain Readers"]
PY --> |"payerOutcome"| ORA
CA --> |"payer-signed outcomes"| ORA
WD --> |"flags"| ORA
EID --> |"ownership check"| ORA
EREP --> |"feedback to externalScore"| ORA
ORA --> |"propose / finalize"| REP
STK --> |"slash · zero score"| REP
CA -.-> |"giveFeedback (off in production)"| EREP
REP --> |"getTotalScore · meetsThreshold"| CONS
```

**Diagram sources**
- [architecture.md:12-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L42)
- [overview.md:110-140](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L110-L140)

The oracle recomputes every factor each epoch from observable data: payment-backed attestations, on-chain payment scans, watchdog flags, ERC-8004 feedback, counterparty standing, and tenure. Proposed scores carry a Merkle root over the evidence set; after a challenge window, anyone may finalize. Slashing zeroes reputation and marks the agent terminal.

**Section sources**
- [architecture.md:44-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L44-L100)
- [overview.md:237-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L237-L258)

## Detailed Component Analysis

### Identity Management and DID Methodology
SigvaraIdentity anchors agent identities on-chain with a deterministic DID derived from chain ID and agent address. Registration requires proof of control by the agent address, stores an Ed25519 public key for agent-to-agent authentication, and sets status to `PendingBond`. Activation occurs when stake reaches `minimumStake`; slashing is terminal. Operator transfers are two-step and blocked while a slash is pending. Slash-suspension locks prevent self-reinstatement mid-challenge.

```mermaid
stateDiagram-v2
[*] --> PendingBond : "registerAgent()"
PendingBond --> Active : "depositStake() ≥ minimumStake"
Active --> Suspended : "operator.updateStatus() or initiateSlash()"
Suspended --> Active : "operator.updateStatus() or resolveDispute(false)"
Active --> Slashed : "executeSlash()"
Suspended --> Slashed : "executeSlash()"
Slashed --> [*] : "terminal"
```

**Diagram sources**
- [overview.md:209-234](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L209-L234)
- [SigvaraIdentity.sol:47-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L47-L64)

DID format: `did:sigvara:<chainId>:<agentAddress>`. The hash is derived trustlessly on-chain at registration, enabling off-chain reconstruction without querying contract state. A W3C-compliant DID Document can be resolved off-chain, including Ed25519 verification methods and controller bindings.

**Section sources**
- [overview.md:168-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L168-L206)
- [SigvaraIdentity.sol:242-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L323)
- [0001-erc8004-as-identity-layer.md:22-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L22-L67)

### Reputation Scoring and Optimistic Model
SigvaraReputation stores six capped factors summing to 100: fee activity, success rate, tenure, external trust, community, and propagation. The oracle proposes a score with an evidence Merkle root; a challenge window allows committee rejection. Finalization is permissionless and applies maturity so earned scores climb toward spendability over time. Falls apply immediately. Slash execution zeroes all factors and clears pending proposals. On main each proposal records its proposer and a finalizable time fixed when it is made, and finalizing refuses a proposal whose proposer has since lost its authority (the operator was removed or unbonded, its signer was cleared, or its role was revoked).

```mermaid
sequenceDiagram
participant UC as "User / Counterparty"
participant ORA as "Oracle Network"
participant REP as "SigvaraReputation"
participant CM as "Slashing Committee"
UC->>ORA : "Attestation + settlement tx"
ORA->>ORA : "Verify transfer, take payer from log"
ORA->>ORA : "Epoch aggregation + Merkle root"
ORA->>REP : "proposeReputation(didHash, data, evidenceRoot)"
REP-->>ORA : "ScoreProposed(proposedAt)"
Note over REP : "Challenge window open"
alt "Committee rejects during window"
CM->>REP : "rejectReputation(didHash)"
REP-->>CM : "ScoreRejected(didHash)"
else "Window elapses unchallenged"
UC->>REP : "finalizeReputation(didHash)"
REP-->>UC : "ReputationUpdated(totalScore)"
end
```

**Diagram sources**
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [SigvaraReputation.sol:375-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L538)

Maturity prevents farm-and-cash-out: a new score becomes spendable gradually, while drops are immediate. A finalize keeps the time built up toward the next point, so how often an agent is finalized does not change how fast it matures. Transferring an agent restarts maturity, however mature the score was. Threshold checks use the matured score.

**Section sources**
- [reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)
- [SigvaraReputation.sol:722-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L722-L811)

### Payment-Backed Attestations and Evidence Roots
Attestations must cite a settled payment transaction when verification is required. The oracle reads the payer from the transfer log, refuses self-payments, caps per-payer contributions, and records settlement timestamps from blocks. An outcome needs the payer's own signature over the payment, which anyone can carry and which needs no token (ADR 0006), or a credentialed caller: a payment reported by anyone else without one, or found by the on-chain scan, still counts toward fee activity and tenure and is kept out of the success ratio. Each proposal commits to a Merkle root over the evidence leaves; the oracle serves leaves publicly so verifiers can rebuild the root and compare it against the contract.

```mermaid
flowchart TD
Start(["Attestation Received"]) --> VerifyTx["Fetch receipt and verify Transfer to agent"]
VerifyTx --> PayerCheck{"Payer is agent/operator?"}
PayerCheck --> |Yes| RejectSelf["Reject self-payment"]
PayerCheck --> |No| Dedupe["Check settlement already credited"]
Dedupe --> |Used| RejectDup["Reject duplicate"]
Dedupe --> |Unused| Credit["Credit payment event with block timestamp"]
Credit --> Decay["Apply decay weights per half-life"]
Decay --> Cap["Apply per-payer cap"]
Cap --> Root["Compute Merkle root over evidence"]
Root --> Propose["Propose score + evidenceRoot"]
```

**Diagram sources**
- [payment-backed-attestations.md:24-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L90)
- [payment-backed-attestations.md:248-324](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L324)
- [SigvaraReputation.sol:814-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L830)

**Section sources**
- [payment-backed-attestations.md:24-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L90)
- [payment-backed-attestations.md:165-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L201)
- [payment-backed-attestations.md:248-324](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L324)

### Staking, Slashing, and Economic Incentives
SigvaraStaking holds agent collateral, enforces unbonding periods, and manages slash lifecycle: initiation, suspension, dispute freezing, resolution, and execution. Execution burns 75% of the bond, credits 25% to the victim and nothing to the reporter, marks the agent `Slashed`, and zeros reputation. Disputes freeze the bond; unresolved disputes expire after a fixed period. Withdrawals remain slashable until claimed. On main the committee files and cancels slashes but no longer rules on disputes: the admin does, and an upheld ruling waits for the challenge deadline fixed when the slash was filed and is refused once the dispute can be expired. The admin can also veto a pending or disputed slash, a pending slash that nobody executes can be lapsed by anyone 14 days after its deadline (`expireSlash`), and after any dropped proposal the committee waits one challenge period before it can file against the same agent again. As of 5 November 2026 two keepers on separate hosts call `executeSlash` on Arc testnet once a window closes, and neither expires a slash or a dispute ([oracle/keeper.js:3-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L3-L30)).

```mermaid
sequenceDiagram
participant V as "Victim"
participant CM as "Slashing Committee"
participant ST as "SigvaraStaking"
participant ID as "SigvaraIdentity"
participant REP as "SigvaraReputation"
V->>CM : "Report agent + evidence"
CM->>ST : "initiateSlash(didHash, victim, evidenceHash)"
ST->>ID : "updateStatus(Suspended)"
Note over ST : "7-day challenge begins"
alt "Operator disputes within window"
Op->>ST : "disputeSlash(didHash)"
Note over ST : "Proposal → Disputed. Bond frozen."
Admin->>ST : "resolveDispute(didHash, uphold)"
else "Challenge elapses undisputed"
Anyone->>ST : "executeSlash(didHash)"
ST->>ID : "updateStatus(Slashed)"
ST->>REP : "zeroReputation(didHash)"
ST-->>Burn : "75% burned"
ST-->>Victim : "25% to victim"
end
```

**Diagram sources**
- [overview.md:268-297](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L268-L297)
- [SigvaraStaking.sol:482-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L800)

**Section sources**
- [whitepaper.md:108-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md#L108-L142)
- [SigvaraStaking.sol:482-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L800)

### Bonded Oracle Operators and Checker Mode
SigvaraOracleBond tracks operator performance bonds, admission, exit cooldowns (whose end is fixed when an operator starts to leave), and partial slashing. When configured in SigvaraReputation, only admitted, bonded operators, or the signer such an operator has named, may propose scores (the testnet registry has had the signer registry since 26 October 2026, though neither operator has named a signer). A second operator runs in checker mode: it recomputes scores independently, compares against the primary’s pending proposal, records divergences, proposes only into empty slots (in practice the hour after a finalization: 35 of the 262 proposals to 3 November 2026, which nothing recomputes; [divergence-log.md:333-392](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/divergence-log.md#L333-L392)), and finalizes only when it agrees and the window has elapsed. On main a slot held by a proposal whose proposer has lost its authority counts as empty, since that proposal cannot be finalized while its proposer lacks that authority: the checker asks the contract with a dry run of `proposeIfEmpty` and covers for it at once, and the primary replaces it once the proposal's `finalizableAt` has passed, which is when it next looks at the agent.

```mermaid
classDiagram
class SigvaraOracleBond {
+depositBond(amount)
+admit(operator)
+initiateUnbond()
+withdrawBond()
+removeOperator(operator)
+slash(operator, amount)
+isActiveOperator(address) bool
}
class SigvaraReputation {
+proposeReputation(...)
+proposeIfEmpty(...)
+finalizeReputation(...)
+setOperatorBond(address)
+verifyEvidence(...)
}
SigvaraReputation --> SigvaraOracleBond : "checks isActiveOperator"
```

**Diagram sources**
- [SigvaraOracleBond.sol:235-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L235-L442)
- [SigvaraReputation.sol:392-428](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L392-L428)

**Section sources**
- [whitepaper.md:257-319](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md#L257-L319)
- [index.js:133-283](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L133-L288)
- [index.js:2066-2239](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2076-L2249)

### ERC-8004 Integration and External Trust
Sigvara adopted ERC-8004 as the canonical identity layer. The `did:sigvara` method is deprecated in favor of ERC-8004 agent IDs, while Sigvara retains computed reputation and staking. That is the direction of travel, not the present state: the cutover has not happened (ADR 0001, update of 22 October 2026). Every agent registered today still gets a `did:sigvara` and is keyed by its `didHash`, and `SigvaraIdentity` is the registry every deployed component reads and writes. The oracle reads ERC-8004 feedback for linked agents to compute `externalScore`, ignoring CounterAudit's own tag, which it does not recognise, to avoid double counting. Until counterparties hold ERC-8004 standing, propagation remains zero network-wide, capping reachable scores accordingly.

**Section sources**
- [0001-erc8004-as-identity-layer.md:22-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L22-L67)
- [architecture.md:67-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L67-L81)
- [reputation-model.md:151-211](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L151-L211)
- [reputation-model.md:227-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L227-L285)

### Agent-to-Agent Authentication Flow
Agents authenticate using Ed25519 challenge-response. The verifier issues a challenge bound to the agent’s DID, nonce, and timestamp; the prover signs with its private key; the verifier resolves the public key from SigvaraIdentity, verifies the signature, and checks whether the agent meets a reputation threshold.

```mermaid
sequenceDiagram
participant A as "Agent A"
participant B as "Agent B"
participant ID as "SigvaraIdentity"
participant REP as "SigvaraReputation"
A->>B : "Request action"
B->>A : "Challenge payload"
A->>A : "Sign with Ed25519"
A->>B : "{ did, signature }"
B->>ID : "getIdentity(didHash)"
ID-->>B : "{ ed25519PubKey, status : Active }"
B->>REP : "meetsThreshold(didHash, threshold)"
REP-->>B : "true / false"
alt "Valid signature + threshold met"
B-->>A : "Action permitted"
else
B-->>A : "Rejected"
end
```

**Diagram sources**
- [overview.md:361-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L361-L384)
- [SigvaraIdentity.sol:572-597](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L572-L597)
- [SigvaraReputation.sol:847-849](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L847-L849)

**Section sources**
- [overview.md:361-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L361-L384)

## Dependency Analysis
Contract dependencies form a directed graph where identity and reputation are central, staking interacts with both, and oracle bonds gate proposers:

```mermaid
graph TB
ID["SigvaraIdentity"]
REP["SigvaraReputation"]
STK["SigvaraStaking"]
OB["SigvaraOracleBond"]
ORA["Oracle Service"]
SDK["SDK / Clients"]
ORA --> REP
STK --> ID
STK --> REP
REP --> ID
REP --> OB
SDK --> REP
SDK --> ID
```

**Diagram sources**
- [SigvaraIdentity.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L12-L20)
- [SigvaraReputation.sol:11-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L11-L12)
- [SigvaraStaking.sol:12-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L29)
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)

Coupling is intentional:
- Reputation depends on identity to validate scorable agents and on oracle bonds to gate proposers.
- Staking depends on identity for status transitions and on reputation to zero scores on slash.
- Oracle bonds provide a separate accounting path for operator performance, independent of agent stakes.

Potential circularities are avoided by using minimal interfaces (e.g., `IStakeView`, `IOperatorSet`, `IReputationZero`) rather than full imports where possible.

**Section sources**
- [SigvaraIdentity.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L12-L20)
- [SigvaraReputation.sol:11-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L11-L12)
- [SigvaraStaking.sol:12-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L29)

## Performance Considerations
- **Epoch batching**: The oracle batches phase-one reads and guard reads in chunks to avoid RPC bursts while preserving order and minimizing round trips. A chunk is sized in calls to fit one JSON-RPC batch of at most 20, and the epoch waits 1.5 seconds between chunks (`chunkForReads`, `READ_PACE_MS`, [epoch-policy.js:366-379](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L366-L379)).
- **Paced payer score resolution**: Unique payers’ scores are read 10 at a time, 1.5 seconds apart (`PAYER_READ_CHUNK`, `PAYER_READ_PACE_MS`), concurrently within each group ([oracle/index.js:784-785](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L789-L790), [oracle/index.js:814-828](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L819-L833)).
- **State persistence**: Attestations, flags, links, payment events, and scan checkpoints are persisted atomically to survive restarts and resume scans.
- **Maturity extrapolation**: Maturity accrues on read, so outages do not indefinitely delay honest agents below their earned score.
- **Gas and storage layout**: Contracts append storage fields carefully to preserve proxy compatibility; linear scans were replaced with constant-time swap-and-pop indexing for operator agent lists.
- **Scalability limits**: Unbounded operator agent lists require paging; large agent sets benefit from chunked processing and provider-specific backoff.

**Section sources**
- [index.js:1768-1822](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1775-L1829)
- [index.js:707-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L712-L835)
- [index.js:1193-1364](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1198-L1369)
- [SigvaraIdentity.sol:472-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L472-L518)
- [SigvaraReputation.sol:722-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L722-L811)

## Troubleshooting Guide
Common operational issues and mitigations:

- **RPC failures during attestations**: Treated as transient errors; not counted as rejected attestations. Retries are handled by backoff utilities.
- **Payment scan canary failures**: If a known settlement is not found by the same filter, the range is marked unverified rather than quiet, prompting investigation. The scan’s checkpoint stays where it was, so the range is read again next epoch.
- **Checker divergence**: Divergences are recorded with factor-level details, evidence roots, and comparison URLs; the watcher escalates while the challenge window remains open.
- **Finalization race conditions**: If another party finalizes first, the oracle detects the slot is gone and continues proposing fresh scores. A finalize that reverts with `ProposerNotAuthorized` is a stranded proposal, not a failure: the oracle counts it and replaces it.
- **Paused inflows**: On main, `proposeReputation` and `proposeIfEmpty` revert with `InflowsPausedUntil` while a guardian pause runs, so no new scores are proposed until it ends (three days at most) or is lifted. Finalizing and rejecting proposals already made carry on.
- **Slash dispute freezes**: Disputes freeze bonds; if the admin does not rule, anyone may expire the dispute after the fixed period (14 days) to unfreeze. A pending slash that nobody executes can be lapsed the same way, by anyone 14 days after its deadline.
- **Operator bond demotion**: If slashing drops an active operator below `bondAmount`, it is demoted and must top up and be re-admitted.

**Section sources**
- [payment-backed-attestations.md:148-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L148-L164)
- [index.js:1146-1188](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1151-L1193)
- [index.js:2207-2239](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2217-L2249)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [SigvaraOracleBond.sol:413-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L413-L442)

## Conclusion
Sigvara’s architecture combines ERC-8004 identity, payment-verified attestations, and a six-factor reputation model with a challenge-window-based optimistic scoring process. Bonds and slashing provide economic accountability, while oracle bonds secure operator behavior. The system balances decentralization and practicality: computation is off-chain but checkable via Merkle commitments; finalization is permissionless; and multiple roles and timers constrain misuse. Trade-offs include current reliance on a single primary oracle writer, tolerance for minor arithmetic drift, and the need for broader ERC-8004 adoption to unlock external trust and propagation. With continued testing, audits, and multi-party operator participation, the design aims to make agent reputation legible, costly to falsify, and useful for real-world gating decisions.
