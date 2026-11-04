# Scoring Engine

<cite>
**Referenced Files in This Document**
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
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
This document explains Sigvara’s multi-factor reputation scoring engine. The system computes a deterministic score from 0 to 100 using six factors: fee activity, success rate, tenure, external trust, community signals, and propagation metrics. The oracle network performs the computation off-chain; the on-chain contract stores and serves finalized scores.

The design emphasizes anti-sybil resilience, decayed historical data, gradual maturity, and clear configuration trade-offs. It is intended for both technical readers who need implementation details and non-technical readers who need conceptual clarity.

## Project Structure
The scoring engine spans documentation, an off-chain oracle, and an on-chain reputation store:

- Documentation defines the model, weights, and security rationale.
- The oracle reads chain events, verifies payments, normalizes external feedback, aggregates attestations, and proposes scores.
- The on-chain contract validates factor caps, enforces bonding, manages proposals, finalization, maturity, and consumption APIs.

```mermaid
graph TB
Docs["docs/reputation-model.md"]
OracleIndex["oracle/index.js"]
Payments["oracle/payments.js"]
Scoring["oracle/scoring.js"]
External["oracle/external.js"]
Contract["src/SigvaraReputation.sol"]
Docs --> OracleIndex
OracleIndex --> Payments
OracleIndex --> Scoring
OracleIndex --> External
OracleIndex --> Contract
```

**Diagram sources**
- [reputation-model.md:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L20)
- [index.js:1-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L149)
- [payments.js:42-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L42-L104)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [external.js:1-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L23)
- [SigvaraReputation.sol:14-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L75)

**Section sources**
- [reputation-model.md:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L20)
- [index.js:1-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L149)

## Core Components
The scoring engine consists of:

- Six-factor model with explicit maximums summing to 100.
- Decay mechanisms that age volume, attestations, flags, and recency.
- Anti-sybil controls including per-payer diversity caps, self-payment detection, and counterparty standing evaluation.
- Maturity that gradually releases earned scores over time.
- Oracle epoching that scans chain state, computes scores, and proposes them through a challenge window.
- On-chain storage that enforces bonding, caps, proposal lifecycle, and maturity.

Key responsibilities:

- `oracle/scoring.js`: Pure functions for each factor and total score composition.
- `oracle/score-caps.js`: The six factor caps in one frozen table, read by `scoring.js`, `payments.js` and `external.js`. A test compares each with the matching `MAX_*_SCORE` constant in `SigvaraReputation.sol`, so a reweight is one edit plus a failing test if the contract was not changed with it.
- `oracle/payments.js`: Payment verification, decay, diversification, and propagation helpers.
- `oracle/external.js`: ERC-8004 feedback normalization and ownership checks.
- `oracle/index.js`: Epoch orchestration, environment configuration, and evidence handling.
- `src/SigvaraReputation.sol`: Score storage, proposal/finalization, maturity, and threshold queries.

**Section sources**
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [payments.js:42-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L42-L104)
- [external.js:1-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L23)
- [index.js:94-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L94-L149)
- [SigvaraReputation.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L110-L135)

## Architecture Overview
The end-to-end flow is:

1. The oracle scans registered agents and payment events.
2. It verifies settlement transactions and extracts payers.
3. It decays historical data by half-life.
4. It applies diversity caps and self-payment detection.
5. It computes the six factors.
6. It proposes a score on-chain during the oracle epoch.
7. After the challenge window, anyone can finalize the score; on main the contract refuses a proposal whose proposer has since lost its authority.
8. Consumers read the matured score for gating decisions.

```mermaid
sequenceDiagram
participant Chain as "Blockchain"
participant Oracle as "Oracle index.js"
participant Payments as "payments.js"
participant Scoring as "scoring.js"
participant External as "external.js"
participant Contract as "SigvaraReputation.sol"
Chain-->>Oracle : "Agent list + events"
Oracle->>Payments : "verifyPayment / scan transfers"
Payments-->>Oracle : "Payers, amounts, settledAt"
Oracle->>Payments : "decayWeight / diversifiedVolume / activityWindow"
Oracle->>External : "readFeedbackRows + verifyOwnership"
External-->>Oracle : "externalScore"
Oracle->>Scoring : "computeScore(...)"
Scoring-->>Oracle : "fee, success, age, external, community, propagation, total"
Oracle->>Contract : "proposeReputation(data, evidenceRoot)"
Note over Contract : "Challenge window opens"
Oracle->>Contract : "finalizeReputation(didHash)"
Contract-->>Consumers : "getTotalScore / meetsThreshold"
```

**Diagram sources**
- [index.js:383-413](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L383-L413)
- [index.js:1349-1383](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1349-L1383)
- [payments.js:167-272](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L272)
- [payments.js:282-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L282-L303)
- [payments.js:472-481](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L472-L481)
- [external.js:193-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L193-L253)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [SigvaraReputation.sol:378-448](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L448)
- [SigvaraReputation.sol:454-504](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L454-L504)
- [SigvaraReputation.sol:696-752](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)

## Detailed Component Analysis

### Six-Factor Model and Formulas
The score is composed of six capped factors totaling 100:

| Factor | Maximum Points | Source | Formula Summary |
|---|---:|---|---|
| Fee Activity | 20 | Settled payments verified on-chain | `min(20, decayedVolume / PAYMENT_FEE_UNIT)`, capped per payer |
| Success Rate | 15 | Outcome signed by the payer (positive only for now), or reported by a credentialed service | `floor(successful / (total + 5) × 15)` on decayed weights |
| Tenure | 30 | Span between first and last verified payment, faded by recency | `min(30, floor(log₂(spanDays+1) × 3)) × recency` |
| External Trust | 25 | Normalized ERC-8004 feedback for a linked agent | Recency-weighted mean of qualifying reviewers' ratings, scaled to 25, in full only with five independent reviewers that paid recently |
| Community Signals | 5 | Unresolved flags | `max(0, 5 − flags × 2)` |
| Propagation Metrics | 5 | Standing of counterparties that paid | One point per fully trusted counterparty, pro-rated by its external standing |

These formulas are implemented in the oracle and documented in the model specification.

```mermaid
flowchart TD
Start(["Compute Score"]) --> Fee["Fee Activity<br/>decayedVolume / feeUnit"]
Start --> Success["Success Rate<br/>successful / (total + prior) × 15"]
Start --> Tenure["Tenure<br/>log2(spanDays+1) × 3 × recency"]
Start --> External["External Trust<br/>qualifying reviewers' weighted mean × 25"]
Start --> Community["Community Signals<br/>max(0, 5 - flags × 2)"]
Start --> Propagation["Propagation Metrics<br/>sum of counterparty external standing"]
Fee --> Sum["Sum all six factors"]
Success --> Sum
Tenure --> Sum
External --> Sum
Community --> Sum
Propagation --> Sum
Sum --> Total["Total score ≤ 100"]
```

**Diagram sources**
- [reputation-model.md:7-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L16)
- [scoring.js:11-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:35-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:57-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L60)
- [scoring.js:90-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L90-L98)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [payments.js:545-549](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L545-L549)
- [payments.js:419-430](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L419-L430)

**Section sources**
- [reputation-model.md:7-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L16)
- [scoring.js:11-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:35-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:57-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L60)
- [scoring.js:90-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L90-L98)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [payments.js:545-549](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L545-L549)
- [payments.js:419-430](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L419-L430)

### Fee Activity
Fee activity measures real economic activity rather than request counts. When payment verification is enabled, the oracle uses measured settlement volume; otherwise it falls back to an attestation-count proxy.

Important mechanics:

- Volume is age-weighted using a configurable half-life.
- Each counterparty contributes at most `PAYMENT_MAX_PER_PAYER` points of fee score.
- A trusted counterparty’s cap can be raised proportionally to its external standing.
- Self-payments are refused at intake and never enter the payment log.

```mermaid
flowchart TD
Events["Payment Events"] --> Verify["Verify Settlement Transaction"]
Verify --> Payers["Extract Payers and Amounts"]
Payers --> Decay["Apply Half-Life Decay"]
Decay --> Cap["Cap Per-Payer Contribution"]
Cap --> Volume["Compute Decayed Volume"]
Volume --> FeePoints["feeUnit → Points"]
FeePoints --> FeeScore["Clamp to MAX_FEE_SCORE"]
```

**Diagram sources**
- [payments.js:167-272](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L272)
- [payments.js:282-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L282-L303)
- [payments.js:472-481](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L472-L481)
- [payments.js:545-549](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L545-L549)
- [scoring.js:11-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)

**Section sources**
- [payments.js:42-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L42-L104)
- [payments.js:167-272](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L272)
- [payments.js:282-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L282-L303)
- [payments.js:472-481](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L472-L481)
- [payments.js:545-549](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L545-L549)
- [scoring.js:11-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)

### Success Rate
Success rate measures outcome quality while penalizing small samples and stale records.

Key properties:

- Uses a Bayesian-style prior of five pseudo-observations.
- Divides successful outcomes by `total + prior`.
- Both numerator and denominator are age-weighted so old success streaks cannot mask recent failures.
- The full 15 points is approached but not reached due to the prior.
- Only outcomes the payer signed, or that a caller holding an oracle token recorded, count. A stranger's attestation, like a payment found by the chain scan, credits the payment with no outcome and stays out of both sides of the ratio.

```mermaid
flowchart TD
Attestations["Outcome-Bearing Attestations"] --> Weight["Age-Weight Successful and Total"]
Weight --> Prior["Add SUCCESS_PRIOR = 5 to Denominator"]
Prior --> Ratio["Ratio = successful / (total + prior)"]
Ratio --> Scale["Scale by MAX_SUCCESS_SCORE = 15"]
Scale --> Floor["Floor to Integer"]
```

**Diagram sources**
- [scoring.js:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L21-L38)
- [payments.js:331-346](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L331-L346)

**Section sources**
- [scoring.js:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L21-L38)
- [payments.js:331-346](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L331-L346)

### Tenure
Tenure measures sustained paid activity rather than calendar age since registration.

Key properties:

- Uses the span between first and last verified payment.
- Applies a logarithmic curve: `floor(log₂(spanDays+1) × 3)`.
- Multiplies by recency based on how recently the last payment occurred.
- If payment verification is disabled, it falls back to calendar age since registration. With verification on, an agent with no verified payments scores 0.

```mermaid
flowchart TD
Activity["First and Last Verified Payment"] --> Span["Span Days = last - first"]
Span --> Curve["Logarithmic Curve: min(30, floor(log₂(spanDays+1) × 3))"]
Activity --> Recency["Recency from Most Recent Payment"]
Curve --> Tenure["Tenure = Curve × Recency"]
```

**Diagram sources**
- [scoring.js:40-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L40-L60)
- [scoring.js:90-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L90-L98)
- [payments.js:520-532](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L520-L532)

**Section sources**
- [scoring.js:40-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L40-L60)
- [scoring.js:90-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L90-L98)
- [payments.js:520-532](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L520-L532)

### External Trust
External trust imports cross-protocol reputation from ERC-8004.

Key properties:

- Only active when external RPC, identity, and reputation addresses are configured.
- Verifies that the ERC-8004 NFT owner matches the Sigvara operator.
- Normalizes recognized tags into a rating from 0 to 1, counts only reviewers that pass `reviewers.js`, and scales the weighted mean to 25 points, in full only with five independent reviewers.
- Reads only the thirteen recognised tags ([external.js:41-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L41-L67)); CounterAudit and Sigvara's own publisher post under tags of their own (`counteraudit`, `sigvara`), so neither is counted.

```mermaid
flowchart TD
Link["Linked ERC-8004 Identity"] --> Ownership["Verify Owner Matches Operator"]
Ownership --> Feedback["Read Feedback Rows"]
Feedback --> Normalize["Normalize Recognized Tags to 0–1"]
Normalize --> Mean["Keep Qualifying Reviewers, Weighted Mean over Clusters"]
Mean --> Scale["Scale by min(1, weight / 5) to MAX_EXTERNAL_SCORE = 25"]
```

**Diagram sources**
- [external.js:1-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L23)
- [external.js:41-89](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L41-L89)
- [external.js:193-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L193-L253)

**Section sources**
- [external.js:1-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L23)
- [external.js:41-89](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L41-L89)
- [external.js:193-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L193-L253)

### Community Signals
Community signals penalize unresolved flags.

Key properties:

- Starts at 5 points for unflagged agents.
- Deducts two points per flag, floored at zero.
- Flags are age-weighted so they decay rather than permanently punishing an agent.

```mermaid
flowchart TD
Flags["Unresolved Flags"] --> Weight["Age-Weighted Flag Count"]
Weight --> Penalty["Penalty = flags × 2"]
Penalty --> Clamp["Clamp to Zero Minimum"]
Clamp --> Community["Community Score = max(0, floor(5 - penalty))"]
```

**Diagram sources**
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)

**Section sources**
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)

### Propagation Metrics
Propagation metrics measure the breadth of trusted counterparties.

Key properties:

- One point per counterparty that has external standing, pro-rated by that counterparty’s external score.
- Each counterparty counts once regardless of payment size.
- Uses matured external standing to prevent reflexivity and bootstrapping.
- Unknown counterparties read as zero. A counterparty the node cannot get an answer for (throttled, timed out or dropped) is retried, and if the read still fails the agent is skipped for that epoch.

```mermaid
flowchart TD
Payers["Distinct Payers"] --> Standing["Counterparty External Standing"]
Standing --> ProRate["Pro-Rate by External Score"]
ProRate --> Sum["Sum Across Distinct Payers"]
Sum --> Cap["Cap at MAX_PROPAGATION_SCORE = 5"]
```

**Diagram sources**
- [payments.js:408-430](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L408-L430)
- [payments.js:432-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L432-L444)

**Section sources**
- [payments.js:408-430](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L408-L430)
- [payments.js:432-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L432-L444)

### Decay Mechanisms
Decay prevents farm-and-cash-out behavior by aging historical data.

Mechanics:

- Half-life decay uses `0.5 ^ (ageMs / halfLifeMs)`.
- Volume, attestations, flags, and recency are all age-weighted.
- A half-life of zero disables decay.
- Negative ages from clock skew are treated as current weight.

```mermaid
flowchart TD
Age["Age in Milliseconds"] --> HalfLife["Half-Life Configuration"]
HalfLife --> Weight["Weight = 0.5 ^ (ageMs / halfLifeMs)"]
Weight --> Scale["Scaled by WEIGHT_SCALE"]
Scale --> Apply["Apply to Volume, Attestations, Flags, Recency"]
```

**Diagram sources**
- [payments.js:274-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L274-L287)
- [payments.js:297-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L297-L303)
- [payments.js:331-346](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L331-L346)

**Section sources**
- [payments.js:274-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L274-L287)
- [payments.js:297-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L297-L303)
- [payments.js:331-346](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L331-L346)

### Maturity System
Maturity gradually makes earned scores spendable.

Key properties:

- Earned score is computed immediately.
- Matured score climbs toward earned score at a configurable points-per-day rate.
- Falls are immediate; rises are delayed.
- Operator transfer restarts maturity for the buyer.

```mermaid
stateDiagram-v2
[*] --> Earned
Earned --> Matured : "Time passes at maturityRatePerDay"
Matured --> Earned : "Earned score falls"
Matured --> Matured : "Earned score rises slowly"
Earned --> Restart : "Operator transfer"
Matured --> Restart : "Operator transfer"
Restart --> Earned : "Anchor resets"
```

**Diagram sources**
- [SigvaraReputation.sol:566-577](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L566-L577)
- [SigvaraReputation.sol:696-752](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)

**Section sources**
- [SigvaraReputation.sol:566-577](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L566-L577)
- [SigvaraReputation.sol:696-752](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)

### Anti-Sybil Measures
Anti-sybil protections include diversity caps, self-payment detection, and counterparty standing evaluation.

Key controls:

- **Diversity caps:** `PAYMENT_MAX_PER_PAYER` limits how much one counterparty can contribute to fee activity and success evidence.
- **Self-payment detection:** Payments from the operator or agent address are rejected.
- **Counterparty standing evaluation:** Trusted counterparties receive higher caps proportional to their external standing; unknown wallets get no boost.
- **Bond requirement:** Only bonded agents are scored.
- **Slash reset:** Slashing zeroes all factors and marks the agent terminal.

```mermaid
flowchart TD
Payer["Counterparty"] --> SelfCheck{"Is Self-Payment?"}
SelfCheck --> |Yes| Reject["Reject Payment Evidence"]
SelfCheck --> |No| Diversity["Apply Per-Payer Diversity Cap"]
Diversity --> Standing["Adjust Cap by External Standing"]
Standing --> BondCheck{"Agent Bonded?"}
BondCheck --> |No| Skip["Skip Scoring"]
BondCheck --> |Yes| Score["Include in Score Factors"]
```

**Diagram sources**
- [payments.js:348-361](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L348-L361)
- [payments.js:402-406](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L402-L406)
- [payments.js:472-481](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L472-L481)
- [SigvaraReputation.sol:620-631](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)
- [SigvaraReputation.sol:541-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L541-L557)

**Section sources**
- [payments.js:348-361](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L348-L361)
- [payments.js:402-406](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L402-L406)
- [payments.js:472-481](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L472-L481)
- [SigvaraReputation.sol:620-631](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)
- [SigvaraReputation.sol:541-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L541-L557)

### Concrete Score Calculation Examples
Below are representative scenarios. These illustrate how the model behaves; they are not test fixtures.

#### Scenario A: New Agent With No History
- Fee Activity: 0 because no settled payments exist.
- Success Rate: 0 because there are no attestations.
- Tenure: 0 because there is no span of verified payments.
- External Trust: 0, linked or not, because feedback counts only from reviewers that paid the agent, and nobody has ([reviewers.js:145-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L145-L157)).
- Community Signals: 5 because there are no unresolved flags.
- Propagation Metrics: 0 because there are no counterparties.
- Total: 5 points, which is also the starting community baseline.

This scenario reflects the new-agent ramp-up described in the model documentation.

**Section sources**
- [reputation-model.md:329-357](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L329-L357)

#### Scenario B: Established Agent With Diverse Payers
- Fee Activity: Approaches 20 as decayed volume reaches multiple `PAYMENT_FEE_UNIT` thresholds across distinct payers.
- Success Rate: Approaches 15 as successful outcomes accumulate against the prior.
- Tenure: Approaches 30 as the span between first and last payment grows and recency remains high.
- External Trust: Depends on normalized ERC-8004 feedback.
- Community Signals: Remains near 5 if flags are low.
- Propagation Metrics: Increases as counterparties have external standing.
- Total: Can approach 100 only with sustained, diverse, and externally trusted activity.

**Section sources**
- [reputation-model.md:21-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L21-L49)
- [reputation-model.md:50-91](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L50-L91)
- [reputation-model.md:93-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L93-L141)
- [reputation-model.md:143-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L143-L193)
- [reputation-model.md:210-268](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L210-L268)

#### Scenario C: Wash-Tried Ring Attempt
- Diversity caps limit each ring member’s contribution.
- Self-payment detection rejects operator-to-agent flows.
- Propagation uses external standing, not total score, so a farmed total cannot inflate inherited trust.
- Decay ensures farmed volume must be renewed.
- Bond requirement prevents scoring unbonded identities.
- Slash reset destroys reputation after malicious behavior.

This scenario illustrates why wash trading alone cannot reliably reach high scores.

**Section sources**
- [payments.js:348-361](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L348-L361)
- [payments.js:402-406](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L402-L406)
- [payments.js:432-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L432-L444)
- [payments.js:472-481](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L472-L481)
- [SigvaraReputation.sol:620-631](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)
- [SigvaraReputation.sol:541-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L541-L557)

## Dependency Analysis
The scoring engine depends on several modules and contracts:

- `oracle/index.js` orchestrates epochs, reads configuration, and coordinates scoring.
- `oracle/payments.js` provides payment verification, decay, diversification, and propagation.
- `oracle/scoring.js` implements pure factor functions and total composition.
- `oracle/external.js` integrates ERC-8004 feedback.
- `src/SigvaraReputation.sol` stores scores, enforces proposal lifecycle, and exposes maturity-aware reads.

```mermaid
graph LR
Index["index.js"] --> Payments["payments.js"]
Index --> Scoring["scoring.js"]
Index --> External["external.js"]
Index --> Contract["SigvaraReputation.sol"]
Payments --> Scoring
External --> Scoring
```

**Diagram sources**
- [index.js:1-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L42)
- [index.js:383-413](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L383-L413)
- [payments.js:551-574](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L551-L574)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [external.js:255-259](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L255-L259)

**Section sources**
- [index.js:1-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L42)
- [index.js:383-413](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L383-L413)
- [payments.js:551-574](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L551-L574)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [external.js:255-259](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L255-L259)

## Performance Considerations
The oracle is designed for bounded concurrency and RPC efficiency:

- Epoch reads are chunked to avoid overwhelming public RPC endpoints.
- Batched JSON-RPC calls reduce round trips.
- Payer standing is cached per epoch.
- Decayed arithmetic uses integer scaling to preserve precision.
- The checker mode recomputes independently and compares without overwriting primary proposals.

Trade-offs:

- Chunk size balances throughput against provider rate limits.
- Concurrency reduces latency but increases burst pressure.
- Float drift tolerance allows minor differences between operators while preserving auditability.

**Section sources**
- [index.js:1191-1224](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1191-L1224)
- [index.js:1247-1298](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1247-L1298)
- [index.js:1385-1535](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1385-L1535)
- [payments.js:274-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L274-L287)

## Troubleshooting Guide
Common issues and diagnostics:

- **Missing configuration:** Required environment variables such as RPC URL, private key, identity address, and reputation address must be set.
- **Payment verification disabled:** With `PAYMENT_VERIFICATION` off (the default), fee activity falls back to an attestation-count proxy, tenure to the calendar curve, and propagation is 0. Setting it to `required` without `PAYMENT_ASSET`, or with `PAYMENT_MIN_AMOUNT` at 0, stops the process at startup.
- **RPC throttling:** Epoch operations may be rate-limited; the oracle retries and logs failures without killing the process.
- **Divergence between operators:** Checker mode records divergence details, including evidence roots and factor differences.
- **Unbonded agent:** Scoring skips agents below minimum stake.
- **Slashed agent:** All factors are zeroed and the agent becomes terminal.

Recommended steps:

1. Validate environment variables and endpoint connectivity.
2. Confirm payment verification settings match the intended asset and units.
3. Check whether the agent is bonded and not slashed.
4. Review oracle logs for epoch failures, payment scan errors, and divergence records.
5. Use on-chain view functions to inspect earned and matured scores.

**Section sources**
- [index.js:165-250](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L165-L250)
- [index.js:652-665](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L652-L665)
- [index.js:1385-1535](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1385-L1535)
- [SigvaraReputation.sol:620-631](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)
- [SigvaraReputation.sol:541-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L541-L557)

## Conclusion
Sigvara’s scoring engine combines six complementary factors to produce a robust, decayed, and matured reputation score. Its security model emphasizes real economic activity, external trust, diversity caps, self-payment rejection, and gradual maturity. The oracle’s epoching and the contract’s proposal lifecycle provide auditable, slashable reputation with clear configuration trade-offs.

For consumers, the recommended read is the matured score via `getTotalScore`, and threshold checks should use `meetsThreshold`. For operators, the most important levers are payment verification configuration, diversity caps, external trust linkage, and maintaining bonded status.
## Appendices

### Configuration Parameters That Affect Scoring Behavior
The following parameters influence scoring behavior and security trade-offs:

| Parameter | Default Behavior | Effect | Trade-off |
|---|---|---|---|
| `PAYMENT_VERIFICATION` | Off or required | Enables on-chain payment verification | Required mode is more secure but needs a valid asset and RPC access |
| `PAYMENT_ASSET` | None unless required | Defines the accepted ERC-20 asset | Must match settlement tokens; a missing value with verification required stops the process at startup |
| `PAYMENT_MIN_AMOUNT` | Configurable minimum, applied to each sender; above 0 when verification is required | Filters out tiny payments; a zero-value transfer never counts | Too high excludes legitimate microtransactions |
| `PAYMENT_MIN_CONFIRMATIONS` | Configurable confirmation depth | Prevents scoring reorged transactions | Higher values increase latency |
| `PAYMENT_FEE_UNIT` | Scaled base units per point | Controls fee activity sensitivity | Lower unit saturates faster; higher unit requires more volume |
| `PAYMENT_HALF_LIFE_DAYS` | 90 days | Controls decay speed | Shorter half-life favors recent activity; longer half-life rewards history |
| `PAYMENT_MAX_PER_PAYER` | 4 points per payer, so five payers with no standing of their own fill the fee factor; 0 disables the cap | Limits Sybil concentration | Lower cap increases diversity requirements |
| `PAYMENT_TRUST_WEIGHT` | Configurable multiplier | Raises caps for trusted counterparties | Higher weight amplifies external standing but risks collusion if external trust is weak |
| `PAYMENT_CHAIN_IDS` | Unset, so only the scored chain's payments count | With a chain listed and switched `on`, its payments enter the score once older than its delay, converted into the scored chain's fee units under one per-payer cap ([payment-chains.js:323-337](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L323-L337), [index.js:390-392](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L390-L392)) | One more provider to keep up: a scan that falls behind holds the epoch. A chain's default mode, `shadow`, credits nothing ([payment-chains.js:150](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L150-L150), [payment-chains.js:489](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L498-L498)) |
| `EPOCH_HOURS` | 24 hours | Oracle epoch interval | Shorter intervals improve freshness but increase RPC load |
| `LOG_CHUNK_SIZE` | 2000 blocks | Event scan chunk size | Larger chunks improve throughput but risk RPC limits |
| `DIVERGENCE_TOLERANCE` | Configurable tolerance | Allows minor float drift between operators | Higher tolerance hides disagreements; lower tolerance demands fixed-point arithmetic |
| `maturityRatePerDay` | Configurable points per day, at most 100 on main | Controls maturity ramp | Higher rate reduces farm-and-cash-out window but may feel less responsive |
| `challengeWindow` | Configurable seconds, from 1 hour to 7 days on main | Time before proposal finalization | Longer window improves dispute opportunity but delays score updates |

**Section sources**
- [payments.js:42-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L42-L104)
- [index.js:94-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L94-L149)
- [SigvaraReputation.sol:566-577](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L566-L577)
- [SigvaraReputation.sol:667-672](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L667-L672)
