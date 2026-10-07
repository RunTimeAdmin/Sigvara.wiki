# Evidence Sources & Verification

<cite>
**Referenced Files in This Document**
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [0001-erc8004-as-identity-layer.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md)
- [0003-evidence-intake.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md)
- [merkle.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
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
This document explains how Sigvara’s reputation system collects, verifies, and commits evidence for agent reputation. It focuses on:
- Payment-backed attestations and settlement verification
- Payer identity extraction from transfer logs
- Anti-fraud controls such as self-payment detection and per-payer caps
- External trust integration through ERC-8004 feedback
- Community flag processing and governance
- The Merkle tree proof system for evidence commitment and verification
- Counterparty validation, diversity requirements, and manipulation prevention

The system separates computation from storage: the oracle computes scores off-chain, while the on-chain contract stores finalized scores, pending proposals, challenge windows, and Merkle roots over evidence.

## Project Structure
Evidence flows from on-chain payment logs and external registries into the oracle, which computes a six-factor score and proposes it to `SigvaraReputation`. Consumers read the matured score and can verify individual evidence leaves against the committed root.

```mermaid
graph TB
subgraph "On-chain signals"
CH["EVM chain<br/>Transfer logs"]
EREP["ERC-8004 Reputation Registry<br/>raw feedback"]
ID["SigvaraIdentity<br/>agent status + stake view"]
end
subgraph "Oracle"
PAY["payments.js<br/>settlement verification"]
MERKLE["merkle.js<br/>evidence leaves + Merkle root"]
SCORE["scoring.js<br/>six-factor scoring"]
end
subgraph "Contracts"
REP["SigvaraReputation.sol<br/>propose / finalize / verifyEvidence"]
STAKING["SigvaraStaking (external)<br/>slash → zero score"]
end
CH --> PAY
EREP --> SCORE
ID --> SCORE
PAY --> SCORE
SCORE --> REP
REP --> MERKLE
STAKING --> REP
```

**Diagram sources**
- [payments.js:142-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L142-L238)
- [merkle.js:78-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L136)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L128-L153)
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L326-L431)
- [SigvaraIdentity.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L517-L528)

**Section sources**
- [architecture.md:1-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L136)
- [reputation-model.md:1-410](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L410)

## Core Components
- **Payment verification**: Validates settlement transactions, extracts payer from transfer logs, enforces minimum amount and confirmations, and timestamps events by block time.
- **Anti-fraud controls**: Rejects self-payments, limits per-payer contribution, decays volume and success evidence, and uses maturity to prevent farm-and-cash-out.
- **External trust**: Normalizes ERC-8004 feedback into a capped external score and excludes CounterAudit feedback to avoid double counting.
- **Community flags**: Unresolved flags reduce the community factor; flags are submitted through governance rather than slashing.
- **Merkle evidence**: Each proposal carries a Merkle root over evidence leaves; verifiers rebuild leaves from chain data and check them against the contract-stored root.
- **Counterparty validation**: Per-payer caps scale with counterparty standing; propagation grants points only for counterparties with external trust, gated by maturity.

**Section sources**
- [payment-backed-attestations.md:24-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L71)
- [payment-backed-attestations.md:156-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L156-L174)
- [reputation-model.md:21-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L21-L49)
- [reputation-model.md:131-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L131-L148)
- [reputation-model.md:150-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L150-L170)
- [reputation-model.md:174-221](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L174-L221)
- [merkle.js:78-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L136)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L636-L644)

## Architecture Overview
The reputation pipeline is designed so that anyone can independently verify the inputs used to compute a score without trusting the oracle’s internal state file.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Oracle as "Oracle"
participant Chain as "EVM Chain"
participant Contract as "SigvaraReputation"
Client->>Oracle : POST /attest with txHash
Oracle->>Chain : getTransactionReceipt(txHash)
Chain-->>Oracle : receipt + logs
Oracle->>Chain : getBlock(blockNumber)
Chain-->>Oracle : block timestamp
Oracle->>Oracle : extract payer from Transfer log
Oracle->>Oracle : apply decay, caps, self-payment checks
Oracle->>Contract : proposeReputation(didHash, data, evidenceRoot)
Contract-->>Client : ScoreProposed event
Note over Client,Contract : Challenge window opens
Client->>Contract : verifyEvidence(didHash, leaf, proof)
Contract-->>Client : bool
```

**Diagram sources**
- [payments.js:142-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L142-L238)
- [merkle.js:78-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L136)
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L326-L431)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L636-L644)

## Detailed Component Analysis

### Payment-backed Attestations and Settlement Verification
Attestations now require a real settlement transaction. The oracle:
- Reads the agent address from the identity registry
- Fetches the transaction receipt and scans for accepted asset transfers to the agent
- Enforces minimum amount and minimum confirmations
- Extracts the payer from the largest contributor in the transfer logs
- Records the settlement hash to prevent replay
- Stamps evidence with the block timestamp, not submission time
- Computes fee activity from accumulated, decayed volume

```mermaid
flowchart TD
Start(["Attestation request"]) --> ValidateTx["Validate txHash format"]
ValidateTx --> GetReceipt["Fetch receipt"]
GetReceipt --> ReceiptOk{"Receipt exists and succeeded?"}
ReceiptOk --> |No| RpcError["Return RPC error or rejection"]
ReceiptOk --> CheckConfirmations["Check confirmations"]
CheckConfirmations --> Confirmed{"Enough confirmations?"}
Confirmed --> |No| Unconfirmed["Reject unconfirmed"]
Confirmed --> ScanTransfers["Scan Transfer logs for asset credit to agent"]
ScanTransfers --> CreditsFound{"Any credits?"}
CreditsFound --> |No| NoTransfer["Reject no transfer"]
CreditsFound --> SumAmounts["Sum credits across logs"]
SumAmounts --> MinAmount{"Meets minimum amount?"}
MinAmount --> |No| BelowMin["Reject below minimum"]
MinAmount --> GroupBySender["Group by sender and pick largest contributor"]
GroupBySender --> BlockTime["Read block timestamp"]
BlockTime --> SelfCheck{"Self-payment?"}
SelfCheck --> |Yes| SelfPay["Reject self_payment"]
SelfCheck --> Dedupe["Deduplicate by (tx, agent, sender)"]
Dedupe --> StoreEvent["Store settledAt in seconds for leaf encoding"]
StoreEvent --> End(["Verified payment event"])
```

**Diagram sources**
- [payments.js:142-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L142-L238)
- [payments.js:322-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L322-L327)
- [0003-evidence-intake.md:156-180](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L156-L180)

**Section sources**
- [payment-backed-attestations.md:24-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L71)
- [payment-backed-attestations.md:87-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L87-L117)
- [payments.js:44-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L44-L99)
- [payments.js:142-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L142-L238)

### Payer Identity Extraction and Anti-Fraud Measures
- **Payer identity**: Taken from the largest contributor in the transfer logs, not from the caller-supplied attester field.
- **Self-payment detection**: Refuses payments where the payer equals the operator or agent address.
- **Per-payer cap**: Limits each counterparty’s contribution to feeScore and attestation weight; trusted counterparties receive a scaled multiplier based on their external standing.
- **Decay**: Volume and success evidence decay by half-life; stale evidence cannot maintain a score indefinitely.
- **Outcome handling**: Pulled payments carry no outcome and are excluded from both sides of the success ratio.

```mermaid
flowchart TD
A["Grouped evidence by payer"] --> B["Compute decayed volume and weight"]
B --> C["Apply per-payer cap"]
C --> D["Scale successes proportionally when capped"]
D --> E["Exclude pulled payments from success ratio"]
E --> F["Aggregate diversified volume and attestations"]
```

**Diagram sources**
- [payments.js:336-355](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L336-L355)
- [payments.js:419-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L419-L470)
- [payment-backed-attestations.md:156-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L156-L174)

**Section sources**
- [payment-backed-attestations.md:156-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L156-L174)
- [payments.js:322-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L322-L327)
- [payments.js:368-372](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L368-L372)
- [payments.js:438-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L438-L470)

### External Trust Integration via ERC-8004
- ERC-8004 provides canonical identity and raw signed feedback.
- The oracle reads linked agent feedback, normalizes recognized rating dimensions, and scales the mean to a capped external score.
- CounterAudit feedback is excluded from the normalizer to avoid double counting since outcomes already feed the success factor directly.
- Propagation grants up to 5 points based on counterparties’ external standing, pro-rated and capped, using matured totals to damp reflexivity.

```mermaid
graph LR
LINK["Operator links Sigvara agent to ERC-8004 identity"] --> READ["Oracle reads ERC-8004 feedback"]
READ --> NORMALIZE["Normalize recognized tags"]
NORMALIZE --> SCALE["Scale to externalScore cap"]
SCALE --> SCORE["Include in computeScore"]
CA["CounterAudit outcomes"] --> EXCLUDE["Excluded from normalizer"]
EXCLUDE --> SCORE
```

**Diagram sources**
- [0001-erc8004-as-identity-layer.md:22-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L22-L60)
- [reputation-model.md:131-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L131-L148)
- [architecture.md:127-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L127-L135)

**Section sources**
- [reputation-model.md:131-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L131-L148)
- [architecture.md:127-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L127-L135)
- [0001-erc8004-as-identity-layer.md:22-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L22-L60)

### Community Flag Processing and Governance
- Community factor starts at 5 points and decreases with unresolved flags.
- Flags are submitted through governance, separate from slashing.
- Decay makes flag penalties gradual; flooring ensures integer scores.

```mermaid
flowchart TD
Flags["Unresolved flags"] --> Penalty["Penalty = floor(flags × 2)"]
Penalty --> Cap["Cap penalty at 5"]
Cap --> Community["communityScore = max(0, 5 - penalty)"]
```

**Diagram sources**
- [scoring.js:98-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L98-L108)
- [reputation-model.md:150-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L150-L161)

**Section sources**
- [reputation-model.md:150-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L150-L161)
- [scoring.js:98-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L98-L108)

### Merkle Tree Proof System for Evidence Commitment
Each proposal includes a Merkle root over evidence leaves. Verifiers:
- Rebuild leaves from chain data: txHash, payer, amount, settledAt (seconds), outcome code
- Verify the leaf against the contract-stored root using OpenZeppelin’s MerkleProof
- Use sorted-pair hashing and promote odd nodes to prevent malleability

```mermaid
classDiagram
class Merkle {
+leafFor(event) bytes32
+buildTree(events) object
+rootFor(events) bytes32
+proofFor(tree, index) bytes32[]
+verifyProof(leaf, proof, root) bool
+hashPair(a, b) bytes32
+settledSeconds(event) number
+outcomeCode(success) uint8
}
class SigvaraReputation {
+evidenceRoots[didHash] bytes32
+verifyEvidence(didHash, leaf, proof) bool
}
Merkle --> SigvaraReputation : "verifies leaves against root"
```

**Diagram sources**
- [merkle.js:78-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L136)
- [merkle.js:152-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L152-L156)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L636-L644)

**Section sources**
- [payment-backed-attestations.md:183-234](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L183-L234)
- [merkle.js:78-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L136)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L636-L644)

### Counterparty Validation, Diversity Requirements, and Caps
- **Self-payment refusal**: Prevents trivial wash attempts using operator or agent addresses.
- **Per-payer cap**: Limits contribution to feeScore and attestation weight; trusted counterparties gain a multiplier based on external standing.
- **Diversity requirement**: Reaching the feeScore cap requires multiple distinct payers; the exact number depends on configuration and trusted scaling.
- **Propagation gating**: Only counterparties with external trust contribute to propagation; unknown or unreachable parties count as zero.

```mermaid
flowchart TD
P["Payer evidence"] --> S["Self-payment check"]
S --> |Pass| C["Apply per-payer cap"]
C --> T["Scale cap by trusted counterparty standing"]
T --> D["Count distinct counterparties"]
D --> G["Gate propagation on external trust"]
```

**Diagram sources**
- [payments.js:322-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L322-L327)
- [payments.js:419-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L419-L470)
- [payments.js:385-396](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L385-L396)

**Section sources**
- [payment-backed-attestations.md:156-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L156-L174)
- [reputation-model.md:174-221](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L174-L221)
- [payments.js:368-396](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L368-L396)

## Dependency Analysis
The oracle depends on chain data and external registries; the contract depends on identity and optional operator bonding.

```mermaid
graph TB
PAY["payments.js"] --> CH["EVM provider"]
PAY --> CFG["Environment config"]
MERKLE["merkle.js"] --> ETH["ethers"]
SCORE["scoring.js"] --> PAY
SCORE --> EXT["ERC-8004 feedback"]
REP["SigvaraReputation.sol"] --> ID["SigvaraIdentity.sol"]
REP --> OP["IOperatorSet (optional)"]
```

**Diagram sources**
- [payments.js:28-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L28-L99)
- [merkle.js:18-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L18-L18)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L128-L153)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L18-L20)
- [SigvaraReputation.sol:159-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L159-L176)

**Section sources**
- [payments.js:28-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L28-L99)
- [merkle.js:18-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L18-L18)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L128-L153)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L18-L20)
- [SigvaraReputation.sol:159-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L159-L176)

## Performance Considerations
- **Decay arithmetic**: Uses scaled integers to preserve precision with BigInt amounts and avoid float drift.
- **Event pruning**: Leaves with negligible weight are pruned once per epoch to prevent unbounded state growth.
- **Scanning cost**: Pulling payment evidence increases RPC load; backoff and chunking mitigate rate limits.
- **Maturity**: Read-time extrapolation avoids reliance on oracle liveness for score accrual.
## Troubleshooting Guide
Common issues and resolutions:
- **RPC failures**: Treat as transient errors; do not interpret as rejected attestations.
- **Unconfirmed transactions**: Require configured confirmation depth before acceptance.
- **Missing asset configuration**: In required mode, missing `PAYMENT_ASSET` stops startup.
- **Outcome mismatch**: Ensure settledAt is in seconds and outcome uses the three-state code to avoid root mismatches.
- **Duplicate settlement**: Deduplication key includes transaction, agent, and sender to handle batch transfers.

**Section sources**
- [payment-backed-attestations.md:105-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L105-L117)
- [payments.js:142-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L142-L238)
- [merkle.js:20-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L20-L40)
- [merkle.js:72-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L72-L76)
- [0003-evidence-intake.md:156-180](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L156-L180)

## Conclusion
Sigvara’s evidence system ties reputation to verifiable on-chain payments, external trust, and community governance. Payment verification anchors attestations to real economic activity, anti-fraud controls limit manipulation, and the Merkle proof system makes the oracle’s inputs auditable. External trust integration and propagation ensure that reputation reflects broader ecosystem standing while resisting reflexivity and Sybil amplification. Together, these mechanisms make reputation costly to fake, perishable over time, and transparently verifiable.
