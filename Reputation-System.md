# Reputation System

<cite>
**Referenced Files in This Document**   
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [merkle.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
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
This document explains Sigvara’s reputation system: how six factors are measured, normalized, and committed on-chain; how evidence is verified through a Merkle tree; how disputes are challenged; and how maturity, decay, and anti-sybil controls prevent farm-and-cash-out attacks. It is intended for both implementers and consumers who need to understand what a score means, how it is computed, and how to validate or gate on it.

The system separates computation from storage: the oracle network computes scores off-chain and proposes them to `SigvaraReputation`, which stores finalized scores, pending proposals, evidence roots, and maturity state. Consumers read spendable scores via `getTotalScore` or threshold checks via `meetsThreshold`.

**Section sources**
- [reputation-model.md:1-4](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L4)
- [architecture.md:3-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L3-L8)

## Project Structure
At a high level, the reputation system spans documentation, Solidity contracts, an Oracle service, and an SDK used by consumers:

- Documentation defines the model, architecture, and payment-backed attestation rules.
- The Solidity contract stores scores, pending proposals, evidence roots, and maturity.
- The Oracle service reads chain data, normalizes external feedback, computes scores, builds Merkle proofs, and proposes results.
- The SDK provides challenge-response utilities for authentication flows that may gate access based on reputation.

```mermaid
graph TB
subgraph "Documentation"
RM["Reputation Model"]
ARCH["Architecture"]
PAYDOC["Payment-Backed Attestations"]
end
subgraph "On-chain"
REP["SigvaraReputation.sol"]
end
subgraph "Oracle Service"
IDX["index.js"]
SCOR["scoring.js"]
PMT["payments.js"]
EXT["external.js"]
MRK["merkle.js"]
end
subgraph "SDK"
CHAL["challenge.ts"]
end
RM --> REP
ARCH --> REP
PAYDOC --> PMT
ARCH --> IDX
IDX --> SCOR
IDX --> PMT
IDX --> EXT
IDX --> MRK
REP --> CHAL
```

**Diagram sources**
- [reputation-model.md:1-4](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L4)
- [architecture.md:10-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L10-L42)
- [payment-backed-attestations.md:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L1-L20)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
- [index.js:1-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L49)
- [scoring.js:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L1-L8)
- [merkle.js:1-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L17)
- [challenge.ts:1-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L16)

**Section sources**
- [reputation-model.md:1-4](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L4)
- [architecture.md:10-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L10-L42)
- [payment-backed-attestations.md:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L1-L20)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
- [index.js:1-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L49)

## Core Components
Sigvara’s reputation is a deterministic 0–100 score composed of six factors:

| Factor | Max Points | Purpose | Key Inputs | Anti-abuse Controls |
|---|---:|---|---|---|
| Fee Activity | 20 | Measures real economic activity settled to the agent | Decayed volume of accepted payments | Decay half-life, per-payer cap, self-payment refusal |
| Success Rate | 15 | Outcome signed by the payer (on Arc testnet "not delivered" too, counted after a 7-day hold unless refunded, [ADR 0011](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0011-who-rules-negative-outcomes.md)), or reported by a credentialed service | Age-weighted successful vs total attestations | Pseudo-observations (`+5`) prevent stale perfect ratios; a stranger's attestation records no outcome |
| Tenure | 30 | Span of verified paid activity faded by recency | First and last verified payment timestamps | Starts at first activity, not registration; recency fades abandoned history |
| External Trust | 25 | Normalized ERC-8004 feedback for a linked agent | Recognized rating tags from ERC-8004 registry, from reviewers that paid the agent and are bonded Sigvara agents | Ownership verification; only recognized tags; reviewer filter and clustering (`reviewers.js`); CounterAudit uses its own tag, so it is not counted |
| Community Standing | 5 | Deducted for unresolved flags | Flag count | Linear penalty capped at zero |
| Propagation | 5 | Inherited trust from counterparties’ external standing | Distinct counterparties with non-zero external score | Uses matured external score; damps reflexivity |

A newly registered agent starts with no score and cannot be scored until bonded. Only bonded agents are scorable; un-bonded agents remain `PendingBond` and are rejected by proposal logic.

**Section sources**
- [reputation-model.md:7-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L27)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)

## Architecture Overview
Signals flow into the oracle from multiple sources and are normalized into a single score:

```mermaid
sequenceDiagram
participant Client as "Client / Platform"
participant Oracle as "Oracle index.js"
participant Payments as "payments.js"
participant External as "external.js"
participant Scoring as "scoring.js"
participant Merkle as "merkle.js"
participant Contract as "SigvaraReputation.sol"
Client->>Oracle : Submit attestation with payment txHash
Oracle->>Payments : verifyPayment(txHash, agentAddress)
Payments-->>Oracle : {payer, amount, settledAt}
Oracle->>External : Read ERC-8004 feedback (if linked)
External-->>Oracle : externalScore
Oracle->>Scoring : computeScore(measured inputs)
Scoring-->>Oracle : {feeScore, successScore, ageScore, externalScore, communityScore, propagationScore}
Oracle->>Merkle : buildTree(payment events)
Merkle-->>Oracle : {root, leaves}
Oracle->>Contract : proposeReputation(didHash, data, evidenceRoot)
Contract-->>Oracle : ScoreProposed event
Note over Contract : Challenge window opens
Contract-->>Client : meetsThreshold / getTotalScore
```

**Diagram sources**
- [index.js:477-507](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L482-L512)
- [payments.js:167-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L286)
- [external.js:295-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L295-L310)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [merkle.js:209-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L209-L228)
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)

**Section sources**
- [architecture.md:44-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L44-L100)
- [index.js:477-507](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L482-L512)

## Detailed Component Analysis

### Six-Factor Scoring Model

#### Fee Activity
Fee activity measures settled volume rather than request counts. When payment verification is required, the oracle verifies each settlement transaction against the chain, extracts the payer from transfer logs, and accumulates age-weighted volume. Volume decays using a half-life; the default is one point per `PAYMENT_FEE_UNIT` of volume (100 USDC), capped at 20 points. A per-payer cap prevents a small ring of wallets from substituting for a diverse customer base. Self-payments are refused to raise the cost of fake activity.

Key behaviors:
- Decayed volume uses `0.5^(age/half-life)` weighting.
- Per-payer cap limits contribution regardless of total amount sent: 4 points by default, so five payers with no standing of their own fill the 20-point factor.
- Trust multiplier can raise caps for counterparties with external standing.
- If verification is off, fee activity falls back to an attestation-count proxy, which is intentionally weaker.

```mermaid
flowchart TD
Start(["Start fee activity"]) --> Verify["Verify payment txHash on chain"]
Verify --> Valid{"Valid transfer<br/>to agent?"}
Valid --> |No| Reject["Reject attestation"]
Valid --> |Yes| Extract["Extract payer, amount, settledAt"]
Extract --> SelfCheck{"Self-payment?"}
SelfCheck --> |Yes| Reject
SelfCheck --> |No| Group["Group by payer with decay weights"]
Group --> Cap["Apply per-payer cap<br/>and trust multiplier"]
Cap --> Sum["Sum capped volumes"]
Sum --> Points["Convert volume to points<br/>capped at 20"]
Points --> End(["Return feeScore"])
```

**Diagram sources**
- [payments.js:167-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L286)
- [payments.js:384-403](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L384-L403)
- [payments.js:467-495](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L467-L495)
- [payments.js:559-563](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L559-L563)

**Section sources**
- [reputation-model.md:29-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L29-L57)
- [payment-backed-attestations.md:24-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L90)
- [payment-backed-attestations.md:165-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L201)
- [payment-backed-attestations.md:203-240](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L203-L240)
- [payments.js:167-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L286)
- [payments.js:384-403](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L384-L403)
- [payments.js:467-495](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L467-L495)
- [payments.js:559-563](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L559-L563)

#### Success Rate
Success rate is derived from outcomes attached to verified payments: signed by the payer itself (on Arc testnet since 31 October 2026, and "not delivered" too since 11 November, held 7 days unless refunded), or reported by a credentialed service holding an oracle token. It divides successful weight by total weight plus pseudo-observations to avoid a single lucky job outscoring a long record and to ensure stale records fade. Both numerator and denominator decay together so a ratio alone does not preserve old success forever.

Key behaviors:
- Pseudo-observations stabilize low-volume ratios.
- Decayed weights pull the score toward zero as evidence ages.
- Only the payer's own signature or a caller holding an oracle token records an outcome. A stranger's attestation with a verified payment credits the payment as fee volume and tenure and records no outcome, because a settlement hash is public and says nothing about how the work went. Either can add the outcome later, once; a recorded outcome is final, except that the payer's signed outcome can replace a token holder's within 14 days of the payment, when the payer's is the transaction's only paying leg.
- Without a token, anything other than `success: true` or a payer-signed outcome is refused, so a negative outcome needs a credential or the payer's own signature. Since 11 November 2026 the testnet operators take a payer's signed "not delivered"; under [ADR 0011](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0011-who-rules-negative-outcomes.md) each is held for 7 days and counts only if the agent has not refunded the payer in full.

```mermaid
flowchart TD
S(["Start success rate"]) --> Collect["Collect outcome-bearing attestations"]
Collect --> Weight["Apply decay weights"]
Weight --> Ratio["Compute successful / (total + prior)"]
Ratio --> Scale["Scale to 15-point max"]
Scale --> Clamp["Floor result"]
Clamp --> R(["Return successScore"])
```

**Diagram sources**
- [scoring.js:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L21-L38)
- [payment-backed-attestations.md:165-190](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L190)

**Section sources**
- [reputation-model.md:58-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L58-L100)
- [scoring.js:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L21-L38)
- [payment-backed-attestations.md:165-190](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L190)

#### Tenure
Tenure measures the span between an agent’s first and most recent verified payment, multiplied by recency. It deliberately does not measure time since registration because waiting is free and trading is not. With payment verification on, an agent with no verified payments scores zero tenure regardless of registration age; with verification off the factor falls back to the calendar curve over time since registration. Abandoned activity fades quickly.

Key behaviors:
- Logarithmic curve over span days.
- Recency factor scales down abandoned history.
- Activity window excludes self-payments.

```mermaid
flowchart TD
T(["Start tenure"]) --> Window["Compute activity window<br/>firstActivitySec, lastActivitySec, recency"]
Window --> HasData{"Has first and last activity?"}
HasData --> |No| Zero["Return 0"]
HasData --> |Yes| Span["spanDays = (last - first) / 86400"]
Span --> Curve["ageCurve(spanDays)"]
Curve --> Apply["floor(curve × recency)"]
Apply --> Cap["Cap at 30"]
Cap --> TEnd(["Return ageScore"])
```

**Diagram sources**
- [scoring.js:40-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L40-L98)
- [payments.js:534-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L534-L546)

**Section sources**
- [reputation-model.md:101-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L101-L150)
- [scoring.js:40-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L40-L98)
- [payments.js:534-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L534-L546)

#### External Trust
External trust carries ERC-8004 cross-protocol feedback normalized into a 0–25 score. The oracle verifies that the ERC-8004 identity NFT is owned by the same wallet as the Sigvara operator, then reads recognized rating tags, only from addresses that paid the agent, at most the 100 most paid and the newest 10 rows of each ([external.js:45-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L45-L49)), and counts them only from reviewers that pass [reviewers.js:3-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L3-L54): one rating per reviewer, one vote per cluster of reviewers sharing an operator or a funder, weighted by how recently each paid, and scaled to 25 points only with five independent reviewers. The factor is kept per snapshot, unless the evidence changes ([index.js:867-884](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L872-L889)), and a reviewer's older reviews stop counting after ten newer ones. Only the thirteen recognised tags are read ([external.js:51-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L77)). CounterAudit publishes under its own `counteraudit` tag and Sigvara's publisher under `sigvara`, so neither is counted. The link to the ERC-8004 identity is made on chain with its `sigvara` metadata key, or with `POST /link` ([reputation-model.md:506-523](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L506-L523)).

Key behaviors:
- Ownership verification ties external reputation to the operator.
- Only recognized tags are normalized; bespoke scales are ignored.
- Fail-safe returns zero if configuration is missing or ownership fails.

```mermaid
flowchart TD
E(["Start external trust"]) --> Enabled{"External feed configured?"}
Enabled --> |No| ZeroE["Return 0"]
Enabled --> |Yes| VerifyOwner["Verify ERC-8004 NFT owner == operator"]
VerifyOwner --> OwnerOK{"Owner matches?"}
OwnerOK --> |No| ZeroE
OwnerOK --> |Yes| ReadFeedback["Read clients and feedback rows"]
ReadFeedback --> Normalize["Normalize recognized tags to 0..1"]
Normalize --> Mean["Qualifying reviewers only, recency-weighted mean over clusters"]
Mean --> ScaleE["Scale to 25, in full with five independent reviewers"]
ScaleE --> EEnd(["Return externalScore"])
```

**Diagram sources**
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)

**Section sources**
- [reputation-model.md:151-211](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L151-L211)
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)

#### Community Standing
Community standing starts at the maximum and deducts points for unresolved flags. Flags are reputational, distinct from slashing. The formula floors the resulting score, which rounds the penalty up, so fractional flag weights do not prematurely forgive bad behavior.

Key behaviors:
- Linear deduction: `max(0, 5 − flags × 2)`.
- Floor applied to handle fractional decayed flags.

**Section sources**
- [reputation-model.md:212-225](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L212-L225)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)

#### Propagation
Propagation awards up to 5 points based on the breadth of counterparties that have external standing. Each counterparty counts once regardless of payment size. The factor uses matured external scores to damp reflexivity and prevent bootstrapping from fresh identities.

Key behaviors:
- One point per fully trusted counterparty, pro-rated by external score.
- Uses matured external score to lag recent gains.
- Unknown counterparties read as zero.
- A counterparty the node cannot get an answer for (throttled, timed out or dropped) is retried. If the read still fails, the agent is skipped for that epoch rather than scored on a missing standing.

```mermaid
flowchart TD
P(["Start propagation"]) --> Seen["Iterate distinct counterparties"]
Seen --> AddTrust["Add externalScore / MAX_EXTERNAL_SCORE"]
AddTrust --> CapP["Cap at 5"]
CapP --> PEnd(["Return propagationScore"])
```

**Diagram sources**
- [payments.js:422-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L422-L444)

**Section sources**
- [reputation-model.md:227-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L227-L286)
- [payments.js:422-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L422-L444)

### Evidence Processing and Normalization
Evidence enters through two paths:

1. **Pushed attestations**: Clients submit a settlement transaction hash; the oracle verifies the transfer and takes the payer from the chain log. Without an oracle token or the payer's signed outcome the payment is credited and no outcome is recorded.
2. **Pulled payments**: Operators scan chain Transfer logs for credited payments; these carry no outcome and are excluded from the success ratio.

Outcomes the payer signed also pass between operators: each imports the others' from `GET /outcomes` at the start of an epoch and checks them as if they had been posted to it.

Normalization steps include:
- Verifying minimum amount and confirmations.
- Refusing self-payments.
- Recording settlement timestamp from block data.
- Applying decay weights.
- Capping per-payer contributions.
- Building Merkle roots over evidence leaves.

```mermaid
flowchart TD
In(["Evidence intake"]) --> Path{"Path type"}
Path --> |Attestation| Push["verifyPayment(txHash)"]
Path --> |Scan| Pull["Scan Transfer logs"]
Push --> Normalize["Normalize: payer, amount, settledAt"]
Pull --> Normalize
Normalize --> Decay["Apply decay weights"]
Decay --> Cap["Per-payer caps"]
Cap --> Merkle["Build Merkle root"]
Merkle --> Commit["Commit root on-chain"]
```

**Diagram sources**
- [payment-backed-attestations.md:24-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L90)
- [payment-backed-attestations.md:165-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L201)
- [merkle.js:78-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L111)
- [merkle.js:209-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L209-L228)

**Section sources**
- [payment-backed-attestations.md:24-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L90)
- [payment-backed-attestations.md:165-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L201)
- [merkle.js:78-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L111)
- [merkle.js:209-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L209-L228)

### Merkle Tree Proof System
Each proposal commits a Merkle root over the evidence set. Leaves encode:
- Transaction hash
- Payer address
- Amount
- Settlement time in seconds
- Outcome code: failed, succeeded, or not reported
- For a payment that settled on a payment chain only, and first: the chain id ([merkle.js:102-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L102-L109))

The tree uses sorted-pair hashing compatible with OpenZeppelin’s `MerkleProof`. Odd nodes are promoted rather than duplicated to prevent malleability. Verifiers rebuild leaves from the payment fields on the chain plus the outcome the oracle reports, and check membership against the on-chain root.

```mermaid
classDiagram
class MerkleModule {
+leafFor(event) bytes32
+buildTree(events) Object
+rootFor(events) bytes32
+proofFor(tree, index) bytes32[]
+verifyProof(leaf, proof, root) bool
+hashPair(a, b) bytes32
+settledSeconds(event) number
+outcomeCode(success) uint8
}
class LeafEncoding {
+txHash : bytes32
+payer : address
+amount : uint256
+settledAt : uint256
+outcome : uint8
}
MerkleModule --> LeafEncoding : "encodes"
```

**Diagram sources**
- [merkle.js:78-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L111)
- [merkle.js:178-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L178-L228)
- [merkle.js:282-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L282-L300)

**Section sources**
- [payment-backed-attestations.md:248-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L318)
- [merkle.js:78-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L111)
- [merkle.js:178-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L178-L228)
- [merkle.js:282-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L282-L300)

### Challenge-Response Mechanism for Score Disputes
The challenge mechanism has two layers:

1. **On-chain proposal and rejection**: Oracles propose scores; a slashing committee can reject proposals during the challenge window. Finalization is permissionless after the window closes. A proposal remembers its proposer and the end of its window is fixed when it is proposed, so finalization refuses a proposal whose proposer has since lost its authority (operator removed, signer cleared or `ORACLE_ROLE` revoked) and a later change to the window moves no proposal already pending. This has been live on the Arc testnet proxies since 26 October 2026; a proposal made before then records neither.
2. **Operator divergence**: A checker recomputes scores independently and records disagreements without overwriting live proposals. A watcher escalates divergences before the challenge window expires.

Additionally, the SDK provides challenge-response authentication for consumers gating access based on reputation. Challenges bind a DID, audience, nonce, and timestamp; responses are Ed25519 signatures over the payload.

```mermaid
sequenceDiagram
participant Primary as "Primary Oracle"
participant Checker as "Checker Operator"
participant Watcher as "Watcher"
participant Committee as "Slashing Committee"
participant Contract as "SigvaraReputation.sol"
participant Consumer as "Consumer App"
Primary->>Contract : proposeReputation(didHash, data, evidenceRoot)
Contract-->>Primary : ScoreProposed event
Note over Contract : Challenge window open
Checker->>Contract : getPendingScore(didHash)
Contract-->>Checker : Pending score, proposedAt and finalizableAt
Note over Checker : A disagreement is recorded off chain, never overwritten
Watcher->>Contract : Check proposal still live
Contract-->>Watcher : Pending score status
Watcher->>Committee : Alert before the window closes
Committee->>Contract : rejectReputation(didHash)
Contract-->>Committee : ScoreRejected event
Consumer->>Contract : meetsThreshold(didHash, threshold)
Contract-->>Consumer : boolean
```

**Diagram sources**
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [SigvaraReputation.sol:460-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L538)
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)
- [challenge.ts:49-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L96)

**Section sources**
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [SigvaraReputation.sol:460-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L538)
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)
- [challenge.ts:49-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L96)

### Maturity Calculations and Decay
Maturity prevents farm-and-cash-out by releasing earned scores gradually. The contract stores an anchor matured score and a timestamp; reads extrapolate growth at a configurable rate per day. A finalize keeps the time built up toward the next point, so how often an agent is finalized does not change how fast it matures ([SigvaraReputation.sol:737-744](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L737-L744)). Falls apply immediately; rises are bounded. Operator transfers restart maturity to prevent buying aged identities. On main the handover is checked before the earned score is compared with the anchor, so a score that had fully matured, one just finalized again and one that had fallen below its anchor all restart the buyer at zero, and a transfer accepted in the same second as a finalize counts as after it.

Decay applies to:
- Payment volume for fee activity.
- Attestation weights for success rate.
- Tenure recency.

```mermaid
flowchart TD
M(["Start maturity calculation"]) --> Earned["Get earned score"]
Earned --> ZeroCheck{"Earned == 0?"}
ZeroCheck --> |Yes| ReturnEarned["Return earned"]
ZeroCheck --> |No| Anchor["Get matured anchor and timestamp"]
Anchor --> Handover{"Operator handover since the anchor?"}
Handover --> |Yes| Restart["Anchor = 0, clock restarts at the handover"]
Handover --> |No| Compare{"Earned <= Anchor?"}
Restart --> Compare
Compare --> |Yes| ReturnEarned["Return earned"]
Compare --> |No| TimeSince["Calculate time since anchor"]
TimeSince --> Release["released = anchor + (time × ratePerDay / 1 day)"]
Release --> CapM["Cap at earned"]
CapM --> ReturnM["Return released"]
```

**Diagram sources**
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)
- [reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)

**Section sources**
- [reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)

### Anti-Sybil Measures
Anti-sybil controls target farm-and-cash-out and wash-trading:

- **Bond requirement**: Only bonded agents are scorable; registration alone does not activate scoring.
- **Per-payer caps**: Prevent a small ring from substituting for diverse counterparties.
- **Self-payment refusal**: Raises the floor for fake activity.
- **Decay**: Makes farmed volume perishable unless renewed.
- **Maturity**: Limits how fast trust can be acquired and spent.
- **Propagation damping**: Uses matured external score to prevent reflexivity and bootstrapping.
- **Slash resets**: Slashing zeroes all factors and sets terminal status.

```mermaid
flowchart TD
A(["Attack vector"]) --> Control{"Control"}
A --> |Farm volume| Decay["Decay half-life"]
A --> |Wash trade| PerPayer["Per-payer cap"]
A --> |Self-pay| SelfRefuse["Self-payment refusal"]
A --> |Quick cashout| Maturity["Maturity release rate"]
A --> |Sybil ring| PropagationDamp["Propagation uses external score"]
A --> |Buy aged ID| TransferRestart["Transfer restarts maturity"]
Decay --> Safe["Reduced exploitability"]
PerPayer --> Safe
SelfRefuse --> Safe
Maturity --> Safe
PropagationDamp --> Safe
TransferRestart --> Safe
```

**Diagram sources**
- [payment-backed-attestations.md:203-240](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L203-L240)
- [reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)
- [reputation-model.md:330-389](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L330-L389)
- [payments.js:416-420](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L416-L420)

**Section sources**
- [payment-backed-attestations.md:203-240](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L203-L240)
- [reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)
- [reputation-model.md:330-389](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L330-L389)
- [payments.js:416-420](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L416-L420)

### Concrete Examples of Score Computation and Threshold Validation

#### Example 1: Fee Activity
Assume:
- Accepted asset: USDC
- `PAYMENT_FEE_UNIT`: 100 USDC per point
- Default half-life: 90 days
- Per-payer cap: 4 points

Scenario:
- Five distinct payers each settle 500 USDC within the current epoch.
- Each payer is capped at 4 points, which is 400 USDC at 100 USDC per point, so the capped volume sums to 2,000 USDC.
- Points = min(20, 2000 / 100) = 20.

Four payers of the same size reach only 16 points (4 x 400 USDC), which is why five payers are needed to fill the factor.

If one payer sends 2,000 USDC alone:
- Capped contribution = 4 points.
- Total feeScore = 4.

**Section sources**
- [reputation-model.md:29-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L29-L57)
- [payment-backed-attestations.md:203-240](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L203-L240)
- [payments.js:467-495](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L467-L495)
- [payments.js:559-563](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L559-L563)

#### Example 2: Success Rate
Assume:
- Pseudo-observations: 5
- Decayed successful weight: 8
- Decayed total weight: 10

Computation:
- Ratio = 8 / (10 + 5) = 0.533...
- Score = floor(0.533... × 15) = 8.

As evidence ages, both numerator and denominator decay, pulling the score toward zero unless new evidence accumulates.

**Section sources**
- [reputation-model.md:58-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L58-L100)
- [scoring.js:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L21-L38)

#### Example 3: Tenure
Assume:
- First verified payment: 730 days ago
- Last verified payment: today
- Recency: 1.0

Computation:
- Span days = 730
- ageCurve(730) = floor(log₂(730 + 1) × 3) ≈ 28
- ageScore = floor(28 × 1.0) = 28.

If last payment was 365 days ago:
- Recency < 1.0
- Score drops proportionally.

**Section sources**
- [reputation-model.md:101-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L101-L150)
- [scoring.js:40-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L40-L98)

#### Example 4: External Trust
Assume:
- Five independent reviewers, each a bonded Sigvara agent that paid the agent today, each rating it quality=80/100, rating=4/5 and win-rate=0.8
- Normalized values: 0.8, 0.8, 0.8, so each reviewer's rating is 0.8
- Total weight = 5 (weight 1 each, paid today), so the scale is min(1, 5/5) = 1
- externalScore = round(0.8 × 1 × 25) = 20. With one such reviewer, round(0.8 × 1/5 × 25) = 4.

If no recognized tags exist, or no reviewer qualifies, externalScore = 0.

**Section sources**
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)
- [reputation-model.md:151-211](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L151-L211)

#### Example 5: Propagation
Assume:
- Five distinct counterparties with externalScore = 25 each.
- MAX_EXTERNAL_SCORE = 25.

Computation:
- Each contributes 25 / 25 = 1.0.
- Sum = 5.0.
- propagationScore = min(5, floor(5.0)) = 5.

If ten counterparties have externalScore = 12.5:
- Each contributes 12.5 / 25 = 0.5.
- Sum = 5.0.
- propagationScore = 5.

**Section sources**
- [reputation-model.md:227-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L227-L286)
- [payments.js:422-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L422-L444)

#### Example 6: Threshold Validation
On-chain consumer checks:
- Call `meetsThreshold(didHash, 50)`.
- Returns true if `getTotalScore(didHash) >= 50`.

Consumers should use `getTotalScore` for spendable thresholds, not `getEarnedScore`, because maturity gates when a score becomes usable.

`meetsThreshold` compares the spendable score and nothing else. It does not look at the agent's status or bond, so a suspended agent passes it, and at a threshold of 0 so does an address that was never registered. `SigvaraReader.isTrusted(agent, minScore)`, deployed on Arc testnet at `0x99B15D0a2cdaf8610D3fBa6C7c0ed2D48b34fa17`, adds the Active-status check and the current minimum stake, and `isTrusted(agent, minScore, minBond)` also asks for a bond of at least `minBond` ([SigvaraReader.sol:77-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol#L77-L85)).

**Section sources**
- [reputation-model.md:393-421](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L393-L421)
- [SigvaraReputation.sol:847-849](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L847-L849)

## Dependency Analysis
The reputation system depends on several modules and contracts:

```mermaid
graph TB
REP["SigvaraReputation.sol"]
ORACLE["oracle/index.js"]
SCORING["oracle/scoring.js"]
PAYMENTS["oracle/payments.js"]
EXTERNAL["oracle/external.js"]
MERKLE["oracle/merkle.js"]
CHALLENGE["packages/sdk/src/challenge.ts"]
ORACLE --> SCORING
ORACLE --> PAYMENTS
ORACLE --> EXTERNAL
ORACLE --> MERKLE
ORACLE --> REP
CHALLENGE --> REP
```

**Diagram sources**
- [index.js:1-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L49)
- [scoring.js:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L1-L8)
- [payments.js:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L1-L27)
- [external.js:1-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L25)
- [merkle.js:1-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L17)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
- [challenge.ts:1-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L16)

**Section sources**
- [index.js:1-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L49)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)

## Performance Considerations
- **Decay arithmetic**: Uses scaled integers to preserve precision for 18-decimal tokens.
- **Grouping by payer**: Reduces repeated traversal of payment events across factors.
- **Merkle tree construction**: O(E log E); cached per evidence set. Each leaf is built directly and cached against its frozen event, and each root against its frozen event array, so an epoch in which an agent's evidence has not changed reuses its root.
- **External feedback reads**: Per-client iteration with timeouts, over at most the 100 most paid clients and the newest 10 rows of each, kept per snapshot. A node that cannot answer is retried and then thrown, and the agent is skipped for the epoch rather than read as zero ([external.js:195-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L195-L245)).
- **Maturity reads**: Extrapolated on read to allow accrual even if oracle stops proposing.
## Troubleshooting Guide
Common issues and resolutions:

- **Attestation rejected due to RPC error**: Provider unavailable; retry later. Do not treat as negative outcome.
- **Attestation accepted but no outcome recorded**: The request carried neither an oracle token nor the payer's signed outcome, so only the payment was credited (`outcomeRecorded: false`). Outcomes come from the payer's signature, which anyone can carry in `payerOutcome`, or from a token holder.
- **Settlement hash not found or unconfirmed**: Ensure minimum confirmations met and transaction mined.
- **Self-payment detected**: Payer equals the agent address, or the operator at the payment's own block; use a distinct counterparty.
- **External trust zero despite ERC-8004 setup**: Verify environment configuration and NFT ownership, and that the reviewers paid the agent: no other address is read.
- **Merkle proof verification fails**: Check leaf encoding, settledAt units (seconds), and outcome codes.
- **Challenge response replayed**: Nonce reuse is rejected; generate a fresh challenge.

**Section sources**
- [payment-backed-attestations.md:148-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L148-L164)
- [payment-backed-attestations.md:248-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L318)
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)
- [challenge.ts:87-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L87-L96)

## Conclusion
Sigvara’s reputation system combines on-chain economic signals, external trust registries, and community feedback into a robust 0–100 score. Its design emphasizes verifiability through Merkle proofs, resistance to sybil and farm-and-cash-out attacks through decay, maturity, and bonding, and transparency through public evidence and challenge mechanisms. Consumers should gate on `getTotalScore` and `meetsThreshold`, while auditors can reconstruct evidence from chain data and compare against on-chain roots.
