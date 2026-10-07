# SigvaraReputation Contract

<cite>
**Referenced Files in This Document**
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md)
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js)
- [merkle.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/merkle.js)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js)
- [SigvaraReputation.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SigvaraReputation.t.sol)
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
9. [Security Analysis](#security-analysis)
10. [Conclusion](#conclusion)

## Introduction
This document explains the `SigvaraReputation` contract, which stores and serves a deterministic six-factor reputation score for registered agents. The oracle computes scores off-chain; the contract validates proposals, enforces governance and slashing integration, exposes evidence verification through Merkle proofs, and applies a maturity mechanism that gradually reveals spendable reputation over time. Consumers read matured scores to gate trust decisions.

The documentation covers:
- The `ReputationData` struct and its six factor scores.
- The mathematical relationships between factors and their caps.
- The proposal, challenge window, and finalization workflow.
- Evidence verification using Merkle proofs.
- Maturity mechanics and operator transfer effects.
- Anti-sybil design choices.
- Integration with external trust sources and community flags.
- Performance considerations and storage layout.
- Security analysis and attack vectors.

## Project Structure
The relevant codebase is organized into:
- Solidity contracts under `src/`.
- Documentation under `docs/`.
- Oracle implementation under `oracle/`.
- Tests under `test/`.

```mermaid
graph TB
SRC["src/"]
DOCS["docs/"]
ORACLE["oracle/"]
TESTS["test/"]
SRC --> REP["SigvaraReputation.sol"]
SRC --> ID["SigvaraIdentity.sol"]
DOCS --> RM["reputation-model.md"]
DOCS --> ARCH["architecture.md"]
DOCS --> PAY["payment-backed-attestations.md"]
ORACLE --> SC["scoring.js"]
ORACLE --> MK["merkle.js"]
ORACLE --> IDX["index.js"]
TESTS --> TST["SigvaraReputation.t.sol"]
REP --> ID
RM --> REP
ARCH --> REP
PAY --> REP
SC --> REP
MK --> REP
IDX --> REP
TST --> REP
```

**Diagram sources**
- [SigvaraReputation.sol:1-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L1-L79)
- [reputation-model.md:1-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L1-L17)
- [architecture.md:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L1-L40)
- [payment-backed-attestations.md:199-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L199-L213)
- [scoring.js:1-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js#L1-L156)
- [merkle.js:78-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/merkle.js#L78-L119)
- [index.js:995-1014](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L995-L1014)
- [SigvaraReputation.t.sol:1-112](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SigvaraReputation.t.sol#L1-L112)

**Section sources**
- [SigvaraReputation.sol:1-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L1-L79)
- [reputation-model.md:1-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L1-L17)
- [architecture.md:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L1-L40)

## Core Components
The core on-chain component is `SigvaraReputation`, an upgradeable contract implementing:
- Role-based access control for oracles, staking core, committee, and upgrader.
- Score storage and pending proposal management.
- Challenge window enforcement and committee rejection.
- Maturity calculation and threshold checks.
- Evidence root commitment and Merkle proof verification.
- Integration with identity registry and optional bonded operator set.

Key responsibilities:
- Accept oracle proposals only from authorized callers.
- Validate each factor against its maximum cap.
- Prevent scoring unregistered, slashed, or unbonded agents.
- Provide permissionless finalization after the challenge window.
- Serve matured scores for consumers.
- Verify evidence leaves against stored roots.

**Section sources**
- [SigvaraReputation.sol:79-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L79-L176)
- [SigvaraReputation.sol:251-311](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L251-L311)
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L473)
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L511-L528)
- [SigvaraReputation.sol:583-663](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L583-L663)

## Architecture Overview
The reputation system separates computation and storage:
- The oracle network computes scores and submits them to the contract.
- The contract stores finalized scores and pending proposals.
- Consumers query matured scores to enforce thresholds.
- Slashing via staking zeroes scores.
- Evidence roots enable third-party verification of payments and outcomes.

```mermaid
sequenceDiagram
participant CA as "CounterAudit"
participant WD as "Watchdog"
participant EREP as "ERC-8004 Registry"
participant ORA as "Oracle"
participant REP as "SigvaraReputation"
participant STK as "SigvaraStaking"
participant CONS as "Consumers"
CA-->>ORA : "Attestations (success/fail)"
WD-->>ORA : "Flags"
EREP-->>ORA : "Feedback"
ORA->>ORA : "Compute 6-factor score"
ORA->>REP : "proposeReputation(didHash, data, evidenceRoot)"
Note over REP : "Challenge window opens"
STK->>REP : "zeroReputation(didHash) if slashed"
CONS->>REP : "getTotalScore(didHash)"
CONS->>REP : "meetsThreshold(didHash, threshold)"
CONS->>REP : "verifyEvidence(didHash, leaf, proof)"
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L12-L40)
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L473)
- [SigvaraReputation.sol:583-663](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L583-L663)

## Detailed Component Analysis

### Reputation Data and Factor Caps
The `ReputationData` struct contains six capped factor scores plus a timestamp:
- `feeScore`: max 20
- `successScore`: max 15
- `ageScore`: max 30
- `externalScore`: max 25
- `communityScore`: max 5
- `propagationScore`: max 5
- `lastUpdated`: block timestamp of last finalized write

These caps sum to 100 and are enforced at proposal time. The total score is the sum of all factors.

```mermaid
classDiagram
class ReputationData {
+uint8 feeScore
+uint8 successScore
+uint8 ageScore
+uint8 externalScore
+uint8 communityScore
+uint8 propagationScore
+uint256 lastUpdated
}
class PendingScore {
+ReputationData data
+uint256 proposedAt
+bool exists
+bytes32 evidenceRoot
}
class SigvaraReputation {
+MAX_FEE_SCORE() uint8
+MAX_SUCCESS_SCORE() uint8
+MAX_AGE_SCORE() uint8
+MAX_EXTERNAL_SCORE() uint8
+MAX_COMMUNITY_SCORE() uint8
+MAX_PROPAGATION_SCORE() uint8
+proposeReputation(didHash, data, evidenceRoot) void
+finalizeReputation(didHash) void
+rejectReputation(didHash) void
+zeroReputation(didHash) void
+getEarnedScore(didHash) uint8
+getTotalScore(didHash) uint8
+verifyEvidence(didHash, leaf, proof) bool
}
SigvaraReputation --> ReputationData : "stores"
SigvaraReputation --> PendingScore : "manages"
```

**Diagram sources**
- [SigvaraReputation.sol:118-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L118-L147)
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L473)
- [SigvaraReputation.sol:647-663](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L647-L663)

**Section sources**
- [SigvaraReputation.sol:118-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L118-L147)
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L7-L17)

### Mathematical Relationships Between Factors
Factors combine additively to produce a total score out of 100. Each factor has a distinct source and formula:

| Factor | Max Points | Source | Formula Summary |
|---|---:|---|---|
| Fee Activity | 20 | Settled payments verified on chain | Volume decayed by half-life, capped per payer |
| Success Rate | 15 | Attestation outcomes | Floor(successful / (total + 5) × 15) |
| Tenure | 30 | Span of verified paid activity | min(30, floor(log₂(spanDays+1) × 3)) × recency |
| External Trust | 25 | ERC-8004 feedback | Normalized mean of recognized tags scaled to 25 |
| Community | 5 | Unresolved flags | max(0, 5 − flags × 2) |
| Propagation | 5 | Counterparty standing | 1 point per trusted counterparty, pro-rated by external score |

The oracle implements these formulas in JavaScript, while the contract enforces caps and sums.

```mermaid
flowchart TD
Start(["Compute Score"]) --> Fee["Fee Activity<br/>decayed volume"]
Start --> Success["Success Rate<br/>successful/(total+5)*15"]
Start --> Tenure["Tenure<br/>log2(span+1)*3*recency"]
Start --> External["External Trust<br/>ERC-8004 normalized"]
Start --> Community["Community<br/>max(0,5-flags*2)"]
Start --> Propagation["Propagation<br/>trusted counterparties"]
Fee --> Sum["Sum Factors"]
Success --> Sum
Tenure --> Sum
External --> Sum
Community --> Sum
Propagation --> Sum
Sum --> Cap{"Total ≤ 100?"}
Cap --> |Yes| Return["Return Total"]
Cap --> |No| Revert["Revert OutOfRange"]
```

**Diagram sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L7-L17)
- [scoring.js:9-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js#L9-L156)
- [SigvaraReputation.sol:367-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L367-L386)

**Section sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L7-L17)
- [scoring.js:9-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js#L9-L156)

### Score Proposal Workflow
The workflow proceeds as follows:
1. Oracle calls `proposeReputation` with a `ReputationData` object and an evidence root.
2. The contract validates the agent’s registration, status, and bond requirement.
3. Each factor is checked against its maximum cap.
4. A pending proposal is created with the current timestamp and evidence root.
5. During the challenge window, the committee may reject the proposal.
6. After the window elapses, anyone can finalize the proposal.
7. Finalization writes the score, clears the pending entry, and sets maturity anchors.

```mermaid
sequenceDiagram
participant ORA as "Oracle"
participant REP as "SigvaraReputation"
participant ID as "SigvaraIdentity"
participant STV as "StakeView"
participant CMT as "Committee"
participant PUB as "Public Caller"
ORA->>REP : "proposeReputation(didHash, data, evidenceRoot)"
REP->>ID : "getIdentity(didHash)"
ID-->>REP : "AgentIdentity"
REP->>STV : "hasMinimumStake(didHash)"
STV-->>REP : "bonded"
REP->>REP : "validate factor caps"
REP->>REP : "create pendingScores[didHash]"
Note over REP : "Challenge window starts"
CMT->>REP : "rejectReputation(didHash)"
REP->>REP : "delete pendingScores[didHash]"
PUB->>REP : "finalizeReputation(didHash)"
REP->>REP : "write reputations[didHash]"
REP->>REP : "set maturity anchors"
```

**Diagram sources**
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L473)
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L511-L528)

**Section sources**
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L473)
- [SigvaraReputation.t.sol:114-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SigvaraReputation.t.sol#L114-L121)

### Evidence Verification System
The oracle commits a Merkle root over evidence leaves to the contract. Each leaf represents a payment event encoded deterministically. Verifiers can rebuild leaves from chain data and verify membership using the stored root.

Leaf encoding includes:
- Transaction hash
- Payer address
- Amount
- Settlement timestamp in seconds
- Outcome code: failed, succeeded, or not reported

```mermaid
flowchart TD
Events["Payment Events"] --> Encode["Encode Leaf Fields"]
Encode --> Hash["Double keccak256"]
Hash --> Leaves["Leaves Array"]
Leaves --> Tree["Build Merkle Tree"]
Tree --> Root["Merkle Root"]
Root --> Store["Store Root on Chain"]
Leaves --> Proof["Generate Merkle Proof"]
Proof --> Verify["Verify Proof Against Root"]
```

**Diagram sources**
- [payment-backed-attestations.md:199-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L199-L213)
- [merkle.js:78-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/merkle.js#L78-L119)
- [index.js:995-1014](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L995-L1014)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L636-L644)

**Section sources**
- [payment-backed-attestations.md:199-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L199-L213)
- [merkle.js:78-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/merkle.js#L78-L119)
- [index.js:995-1014](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L995-L1014)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L636-L644)

### Maturity Mechanism
Maturity controls how quickly earned reputation becomes spendable:
- Earned score is available immediately upon finalization.
- Spendable score climbs toward earned score at a configured rate per day.
- Falls apply immediately to protect consumers.
- Operator transfers restart maturity for the new operator.
- Slash events reset both score and maturity anchor.

```mermaid
flowchart TD
Start(["Finalize Score"]) --> Earned["Set Earned Score"]
Earned --> Anchor["Set Matured Anchor"]
Anchor --> Read["Read getTotalScore"]
Read --> Compare{"Earned ≤ Anchor?"}
Compare --> |Yes| ReturnEarned["Return Earned"]
Compare --> |No| Accrue["Accrue Points Per Day"]
Accrue --> Release["Release From Anchor"]
Release --> Cap{"Released ≥ Earned?"}
Cap --> |Yes| ReturnEarned
Cap --> |No| ReturnReleased["Return Released"]
```

**Diagram sources**
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L583-L627)
- [reputation-model.md:222-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L257)

**Section sources**
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L583-L627)
- [reputation-model.md:222-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L257)

### Examples of Queries and Operations
Examples include:
- Querying earned and matured scores.
- Checking whether an agent meets a threshold.
- Verifying evidence leaves against stored roots.
- Proposing and finalizing scores.
- Rejecting proposals during the challenge window.

These operations are exercised in tests and documented in the model and architecture files.

**Section sources**
- [SigvaraReputation.sol:565-663](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L565-L663)
- [SigvaraReputation.t.sol:127-138](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SigvaraReputation.t.sol#L127-L138)
- [SigvaraReputation.t.sol:449-486](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SigvaraReputation.t.sol#L449-L486)
- [SigvaraReputation.t.sol:857-880](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SigvaraReputation.t.sol#L857-L880)

## Dependency Analysis
The contract depends on:
- OpenZeppelin upgradeable primitives for access control and proxy upgrades.
- OpenZeppelin MerkleProof for on-chain verification.
- `SigvaraIdentity` for agent state and stake view.
- Optional `IOperatorSet` for bonded oracle validation.

```mermaid
graph TB
OZAC["OpenZeppelin AccessControlUpgradeable"]
OZUUPS["OpenZeppelin UUPSUpgradeable"]
OZINIT["OpenZeppelin Initializable"]
OZMK["OpenZeppelin MerkleProof"]
ID["SigvaraIdentity"]
OPS["IOperatorSet"]
REP["SigvaraReputation"]
OZAC --> REP
OZUUPS --> REP
OZINIT --> REP
OZMK --> REP
ID --> REP
OPS --> REP
```

**Diagram sources**
- [SigvaraReputation.sol:4-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L4-L10)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L18-L20)

**Section sources**
- [SigvaraReputation.sol:4-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L4-L10)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L18-L20)

## Performance Considerations
- Score computation occurs off-chain in the oracle; the contract performs lightweight validation and storage writes.
- Factor caps prevent overflow and keep totals bounded.
- Maturity accrual is computed on read, avoiding frequent state updates.
- Storage layout is pinned to ensure upgrade safety and efficient access.
- Merkle verification uses OpenZeppelin’s optimized proof checker.

Recommendations:
- Keep oracle computation deterministic to minimize divergence.
- Use fixed-point arithmetic where possible to avoid float drift.
- Monitor evidence tree size to manage proof generation costs.
- Tune maturity rate to balance farm-and-cash-out resistance with usability.
## Troubleshooting Guide
Common issues and resolutions:
- **Proposal reverts due to factor caps**: Ensure each factor does not exceed its maximum.
- **Unregistered or slashed agent**: Confirm the agent exists and is active in the identity registry.
- **Unbonded agent**: Ensure the agent meets minimum stake requirements.
- **Challenge window active**: Wait until the window elapses before finalizing.
- **Evidence verification fails**: Check leaf encoding matches the documented format and proof corresponds to the stored root.
- **Maturity not increasing**: Verify maturity rate is set and wall-clock time advances.

**Section sources**
- [SigvaraReputation.sol:367-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L367-L386)
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L511-L528)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L583-L627)
- [payment-backed-attestations.md:199-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L199-L213)

## Security Analysis
Anti-sybil measures:
- Bond requirement prevents bulk registration without collateral.
- Only bonded agents can be scored.
- Tenure measures verified paid activity, not idle time.
- External trust requires standing in an independent registry.
- Propagation relies on counterparties’ external score, preventing bootstrapping.
- Maturity prevents immediate spending of newly earned reputation.
- Slash resets score and maturity anchor.

Potential attack vectors:
- Wash trading to inflate fee activity and success rate.
- Collusion among counterparties to inflate propagation.
- Farm-and-cash-out before maturity completes.
- Operator transfer to reset maturity unfairly.
- Float drift causing oracle divergence.

Mitigations:
- Per-payer caps and decaying volume.
- Prior in success rate denominator.
- External-only propagation.
- Maturity anchoring on matured value.
- Deterministic epoch timestamps.
- Committee rejection and evidence verification.

**Section sources**
- [reputation-model.md:17-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L17-L213)
- [reputation-model.md:222-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L315)
- [SigvaraReputation.sol:118-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L118-L147)
- [SigvaraReputation.sol:367-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L367-L473)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L583-L627)

## Conclusion
The `SigvaraReputation` contract provides a robust, verifiable reputation layer that combines multiple signals into a capped, additive score. It enforces governance, slashing, and anti-sybil protections while exposing evidence for third-party verification. Maturity ensures trust cannot be instantly spent, reducing farm-and-cash-out risks. The separation of computation and storage allows flexible evolution of scoring logic without costly migrations. Consumers should rely on matured scores and threshold checks when integrating with the system.
