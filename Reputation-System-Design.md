# Reputation System Design

<cite>
**Referenced Files in This Document**   
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md)
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/external.js)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol)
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
This document explains Sigvara’s multi-factor reputation scoring system: how the six factors are defined, weighted, and combined into a 0–100 score; what evidence backs each factor; how anti-sybil mechanisms prevent farm-and-cash-out and self-payment manipulation; how maturity prevents instant spendability; and how the oracle proposes, challenges, and finalizes scores on-chain.

The design separates computation from storage: the off-chain oracle computes the score and evidence root, while the on-chain contract stores finalized scores, enforces challenge windows, and exposes matured scores to consumers.

## Project Structure
The reputation system spans documentation, an off-chain oracle implementation, and an on-chain reputation store:

- Documentation defines the model, architecture, and payment-backed attestation rules.
- The oracle implements scoring functions, payment verification, external trust normalization, and Merkle evidence construction.
- The on-chain contract stores scores, manages proposals, handles slashing resets, and applies maturity.

```mermaid
graph TB
subgraph "Documentation"
RM["Reputation Model"]
ARCH["Architecture"]
PAYDOC["Payment-Backed Attestations"]
end
subgraph "Oracle (off-chain)"
SCORING["scoring.js"]
PAYMENTS["payments.js"]
EXTERNAL["external.js"]
end
subgraph "On-chain"
REP["SigvaraReputation.sol"]
end
RM --> SCORING
ARCH --> SCORING
PAYDOC --> PAYMENTS
EXTERNAL --> SCORING
SCORING --> REP
PAYMENTS --> SCORING
```

**Diagram sources**
- [reputation-model.md:1-410](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L1-L410)
- [architecture.md:1-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L1-L136)
- [payment-backed-attestations.md:1-259](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L1-L259)
- [scoring.js:1-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js#L1-L156)
- [payments.js:1-533](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L1-L533)
- [external.js:1-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/external.js#L1-L176)
- [SigvaraReputation.sol:1-671](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L1-L671)

**Section sources**
- [reputation-model.md:1-410](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L1-L410)
- [architecture.md:1-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L1-L136)

## Core Components
Sigvara’s reputation is a deterministic 0–100 score composed of six live factors:

| Factor | Max Points | Source | Formula Summary |
|---|---:|---|---|
| Fee Activity | 20 | Settled payments to the agent’s own address | `min(20, decayedVolume / PAYMENT_FEE_UNIT)`, capped per payer |
| Success Rate | 15 | Outcome reported by the party that paid | `floor(successful / (total + 5) × 15)` on decayed weights |
| Tenure | 30 | Span of verified trading faded by recency | `min(30, floor(log₂(spanDays+1) × 3)) × recency` |
| External Trust | 25 | Normalized ERC-8004 feedback for a linked agent | Mean of recognized rating tags × 25 |
| Community | 5 | Unresolved flags | `max(0, 5 − flags × 2)` |
| Propagation | 5 | Standing of counterparties that paid | 1 point per fully-trusted counterparty, pro-rated by its score |

Only bonded agents are scored. A newly registered agent starts as PendingBond and cannot be proposed until it posts minimum stake.

Key mathematical properties:
- Decay makes volume and success ratios time-sensitive so idle history does not persist indefinitely.
- Per-payer caps prevent small rings from masquerading as diverse customer bases.
- Tenure measures activity span, not calendar age since registration.
- External trust comes from an independent registry and cannot be minted by the agent itself.
- Propagation uses only the external part of a counterparty’s score to avoid laundering farmed totals.

**Section sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L7-L17)
- [SigvaraReputation.sol:30-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L30-L38)

## Architecture Overview
The reputation pipeline integrates multiple signal sources and produces a single on-chain score with a challenge window and maturity curve.

```mermaid
sequenceDiagram
participant Client as "Client Platform"
participant Oracle as "Oracle"
participant Chain as "EVM Chain"
participant Rep as "SigvaraReputation"
participant Consumer as "Consumer Contract"
Client->>Chain : Payment settles to agent address
Client->>Oracle : Attestation with settlement txHash
Oracle->>Chain : Verify Transfer logs and payer
Oracle->>Oracle : Compute six factors<br/>and Merkle evidence root
Oracle->>Rep : proposeReputation(didHash, data, evidenceRoot)
Note over Rep : Challenge window opens
Rep-->>Consumer : getTotalScore / meetsThreshold
Consumer->>Rep : Query matured score
```

**Diagram sources**
- [architecture.md:42-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L42-L90)
- [payment-backed-attestations.md:55-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L55-L71)
- [SigvaraReputation.sol:317-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L386)

## Detailed Component Analysis

### Six-Factor Breakdown and Formulas

#### Fee Activity (20 points)
Fee Activity measures real economic activity rather than request volume. When payment verification is enabled, the oracle reads settled transfers to the agent’s own address and converts accumulated volume into points using `PAYMENT_FEE_UNIT`. Each payment is decayed by age using `0.5^(age/half-life)`, and any single payer’s contribution is capped at `PAYMENT_MAX_PER_PAYER`.

Mathematical summary:
- Decayed volume = sum of `(amount × decayWeight)` across events.
- Fee points = `min(20, floor(decayedVolume / PAYMENT_FEE_UNIT))`.
- Per-payer cap ensures diversity: at default settings, reaching 20 requires multiple distinct payers.

Rationale:
- Volume decays so recent activity matters more than old bursts.
- Per-payer caps prevent one wallet from representing many customers.
- Self-payments are refused to raise the cost of fake activity.

Evidence sources:
- On-chain `Transfer` logs for accepted asset.
- Settlement transaction hash provided by the attester.
- Payer identity derived from transfer logs, not caller claims.

Anti-sybil measures:
- Self-payment detection rejects operator or agent address as payer.
- Per-payer caps limit influence of a single counterparty.
- Minimum amount and confirmation thresholds reduce spam and reorg risk.

**Section sources**
- [reputation-model.md:21-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L21-L49)
- [payment-backed-attestations.md:118-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L118-L174)
- [payments.js:240-269](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L240-L269)
- [payments.js:438-447](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L438-L447)
- [payments.js:498-508](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L498-L508)

#### Success Rate (15 points)
Success Rate reflects outcomes reported by the parties that paid. It divides successful weight by total weight plus a pseudo-observation prior of 5. This prior prevents one lucky job from matching a long record and ensures decayed records shrink toward zero when activity stops.

Mathematical summary:
- Success points = `floor(successful / (total + 5) × 15)`.
- Both numerator and denominator use decayed weights.
- As decayed weight tends to zero, the ratio pulls the score down.

Rationale:
- Combines rate and volume: both high success and sufficient observations are needed.
- Prior stabilizes small samples and prevents stale perfect ratios from holding forever.
- Negative outcomes require stronger provenance because they directly lower the score.

Evidence sources:
- Positive outcomes can be submitted with verified payment receipts.
- Negative outcomes come from CounterAudit, which seals identity and outcome.

Anti-sybil measures:
- Payer identity is taken from chain logs.
- Per-payer caps apply to success weight similarly to volume.
- Negative attestations require admin token to prevent cheap downgrade attacks.

**Section sources**
- [reputation-model.md:50-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L50-L80)
- [scoring.js:19-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js#L19-L36)
- [payment-backed-attestations.md:46-53](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L46-L53)
- [payments.js:297-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L297-L312)

#### Tenure (30 points)
Tenure measures the span between an agent’s first and most recent verified payment, multiplied by recency. It no longer measures time since registration because waiting was free and did not prove ongoing work.

Mathematical summary:
- Age curve = `min(30, floor(log₂(spanDays+1) × 3))`.
- Tenure = `ageCurve(spanDays) × recency`.
- Recency is the decay weight of the last verified payment.

Rationale:
- An agent that never worked scores zero regardless of registration age.
- A single payment after a long wait does not unlock tenure because the span starts at first activity.
- Abandoned activity fades quickly; two years of trading abandoned a year ago is worth about one point.

Evidence sources:
- Verified payments provide first and last activity timestamps.
- If payment verification is off, the system falls back to the older calendar curve for compatibility.

Anti-sybil measures:
- Payments from the agent’s own operator do not enter the span.
- The span must be built from arm’s-length trade.

**Section sources**
- [reputation-model.md:81-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L81-L130)
- [scoring.js:38-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js#L38-L96)
- [payments.js:472-491](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L472-L491)

#### External Trust (25 points)
External Trust carries reputation already established under ERC-8004. The oracle reads feedback for an agent linked to an ERC-8004 identity owned by the same operator wallet, normalizes recognized rating dimensions, and scales the mean to 25 points.

Mathematical summary:
- Recognized tags are normalized to 0–1 values.
- External score = `round(mean(recognized ratings) × 25)`.
- CounterAudit feedback is excluded from this factor to avoid double-counting.

Rationale:
- External standing lives in a registry Sigvara does not control, so it cannot be minted by the agent itself.
- Ownership verification ensures the linked ERC-8004 identity belongs to the operator.
- Unknown or unreachable external feeds return zero rather than blocking the epoch.

Evidence sources:
- ERC-8004 Reputation Registry feedback rows.
- Operator ownership check against the ERC-8004 identity NFT.

Anti-sybil measures:
- Only recognized tag schemas are normalized; bespoke scales are ignored.
- Revoked feedback is skipped.
- Ownership mismatch yields zero.

**Section sources**
- [reputation-model.md:131-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L131-L149)
- [external.js:1-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/external.js#L1-L57)
- [external.js:150-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/external.js#L150-L169)

#### Community (5 points)
Community score starts at the full 5 points and is reduced by unresolved flags. Flags are submitted through governance separate from slashing.

Mathematical summary:
- Community points = `max(0, 5 − flags × 2)`.
- Flags are age-weighted and floored so penalties remain until they genuinely decay.

Rationale:
- Flags are reputational, not economic; slashing remains the economic penalty path.
- Flooring avoids early forgiveness of fractional flag weight.

Evidence sources:
- Watchdog scanners report misbehaving agents.
- Governance mechanism processes flags.

**Section sources**
- [reputation-model.md:150-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L150-L161)
- [scoring.js:98-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js#L98-L108)
- [architecture.md:60-61](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L60-L61)

#### Propagation (5 points)
Propagation gives inherited trust from counterparties that paid the agent. It counts breadth of who vouches, not size of cheques. Each counterparty contributes at most once, and the value is pro-rated by the counterparty’s external standing.

Mathematical summary:
- For each unique counterparty, add `externalStanding / MAX_EXTERNAL_SCORE`.
- Propagation = `min(5, floor(sum))`.
- Counterparty standing uses `externalScore`, capped by matured total.

Rationale:
- A ring of fresh identities scores zero and grants nothing, preventing bootstrapping.
- Only the external part of a counterparty’s score propagates, preventing laundering of farmed totals.
- Maturity lag prevents reciprocal pairs from lifting each other in one epoch.

Evidence sources:
- Identified counterparties from verified payments.
- Counterparty external scores from the oracle’s agent score view.

Anti-sybil measures:
- Uses hard standing, not total score.
- Matured total caps inherited value.
- Unknown counterparties read as zero.

**Section sources**
- [reputation-model.md:163-221](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L163-L221)
- [payments.js:374-396](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L374-L396)
- [payments.js:398-410](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L398-L410)

### Anti-Sybil Measures

#### Farm-and-Cash-Out Prevention
Farm-and-cash-out is prevented by three layers:
- Decay makes manufactured volume perishable unless renewed.
- Maturity delays spendability of newly earned points.
- Bond requirement ensures only slashable agents are scored.

Maturity mechanics:
- Earned score becomes spendable gradually at a configured points-per-day rate.
- Rises are released from the matured anchor, not the earned peak.
- Falls apply immediately.
- Agent transfers restart maturity for the buyer.

**Section sources**
- [reputation-model.md:222-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L257)
- [SigvaraReputation.sol:573-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L573-L627)

#### Self-Payment Detection
Self-payments are refused when the payer equals the agent’s operator or agent address. This raises the cost of fake activity from gas-only to deliberate funding of separate wallets.

**Section sources**
- [payment-backed-attestations.md:156-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L156-L164)
- [payments.js:314-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L314-L327)

#### Diversity Caps
Per-payer caps limit how much any single counterparty can contribute to fee activity and success evidence. This forces diversity: reaching maximum fee points requires multiple separately funded payers.

**Section sources**
- [reputation-model.md:42-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L42-L45)
- [payment-backed-attestations.md:166-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L166-L174)
- [payments.js:75-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L75-L98)

### Maturity Mechanism and Decay Algorithms

#### Decay Algorithm
Decay uses exponential half-life weighting:
- Weight = `0.5^(age/half-life)`.
- Scaled integer arithmetic preserves precision for 18-decimal tokens.
- Events below a threshold weight are pruned to prevent unbounded state growth.

Applied to:
- Fee volume.
- Success ratio numerators and denominators.
- Tenure recency.

**Section sources**
- [payment-backed-attestations.md:118-154](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L118-L154)
- [payments.js:240-269](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L240-L269)

#### Maturity Curve
Maturity controls spendability:
- `getTotalScore` returns matured value.
- `getEarnedScore` returns raw computed total.
- Threshold checks use matured value.
- Transfers restart maturity to prevent buying aged scored identities.

**Section sources**
- [reputation-model.md:222-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L257)
- [SigvaraReputation.sol:573-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L573-L627)

### Oracle Role, Challenge Windows, and Finalization

#### Oracle Epochs
The oracle recomputes every factor each epoch, scans agent registrations, and proposes a score plus a Merkle root over evidence. Two bonded operators run: one proposes, another checks independently without overwriting live proposals.

**Section sources**
- [reputation-model.md:343-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L343-L364)
- [architecture.md:92-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L92-L125)

#### Proposal and Challenge Window
Proposals open a challenge window during which:
- Anyone can finalize after the window expires.
- The slashing committee can reject a bad proposal outright.
- A fresh proposal replaces a still-pending one and restarts the window.

Finalization:
- Permissionless execution.
- Re-checks agent scorable status.
- Stores finalized score and evidence root.
- Sets maturity anchor from matured score before update.

**Section sources**
- [SigvaraReputation.sol:317-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L450)

#### Evidence Verification
Each proposal includes a Merkle root over evidence leaves. Verifiers can rebuild leaves from on-chain transactions and verify them against the stored root without trusting the oracle’s state file.

Leaf encoding:
- Double-hashed leaf prevents internal node collision.
- Odd nodes promoted to keep tree valid.
- Sorted pairing matches OpenZeppelin’s Merkle proof.

**Section sources**
- [payment-backed-attestations.md:183-234](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L183-L234)
- [SigvaraReputation.sol:630-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L630-L644)

### Concrete Score Calculation Examples

#### Example 1: New Bonded Agent
A brand-new bonded agent has:
- Fee Activity: 0
- Success Rate: 0
- Tenure: 0
- External Trust: 0 unless linked ERC-8004 feedback exists
- Community: 5
- Propagation: 0

Starting earned score: 5. Matured score climbs toward 5 at the configured maturity rate.

**Section sources**
- [reputation-model.md:275-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L275-L303)

#### Example 2: Diverse Active Agent
An agent with:
- 2,000 USDC settled volume → 20 fee points
- 100 successes out of 105 observations → near 15 success points
- 2-year span with recent activity → near 30 tenure points
- Linked ERC-8004 feedback averaging 80% → 20 external points
- No flags → 5 community points
- Five counterparties with strong external standing → 5 propagation points

Earned score approaches 100. Consumers should gate on matured score, not just earned score.

**Section sources**
- [reputation-model.md:21-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L21-L170)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/scoring.js#L128-L153)

#### Example 3: Threshold Validation
A consumer contract gates access using:
- `meetsThreshold(didHash, threshold)`
- Reads matured score via `getTotalScore`

This ensures thresholds reflect spendable reputation, not instantly claimable peaks.

**Section sources**
- [reputation-model.md:319-340](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L319-L340)
- [SigvaraReputation.sol:661-663](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L661-L663)

## Dependency Analysis
The reputation system depends on several components working together:

```mermaid
graph LR
EID["ERC-8004 Identity"] --> OR["Oracle"]
EREP["ERC-8004 Feedback"] --> OR
CA["CounterAudit"] --> OR
WD["Watchdog Flags"] --> OR
CHAIN["Chain Logs"] --> OR
OR --> REP["SigvaraReputation"]
STAKING["SigvaraStaking"] --> REP
CONSUMERS["Consumers"] --> REP
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L12-L40)
- [SigvaraReputation.sol:10-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L10-L11)

Key dependencies:
- ERC-8004 provides canonical identity and raw feedback.
- CounterAudit provides audited outcomes.
- Watchdog scanners provide flags.
- Chain logs provide payment evidence.
- SigvaraStaking slashes agents and triggers reputation reset.
- Consumers read matured scores for gating.

**Section sources**
- [architecture.md:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L1-L40)
- [SigvaraReputation.sol:129-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L129-L137)

## Performance Considerations
- Decayed weights use scaled integers to preserve precision for 18-decimal tokens.
- Small-weight events are pruned to prevent unbounded state growth.
- Oracle epochs scan blocks in chunks with progress checkpointing to handle rate-limited RPCs.
- Float drift between operators is tolerated within a divergence tolerance until fixed-point arithmetic is adopted.
- Maturity accrues on read, so oracle outages cannot hold honest agents below their earned score indefinitely.
## Troubleshooting Guide

### Common Issues
- **Proposal rejected**: Check if the agent is registered, not slashed, and bonded.
- **Challenge window active**: Wait until the window expires before finalizing.
- **No score pending**: Ensure a proposal exists before finalizing.
- **Evidence verification fails**: Confirm leaf encoding, settledAt units, and Merkle proof structure.
- **External trust zero**: Verify ERC-8004 configuration, ownership, and feed reachability.
- **Propagation zero**: Ensure counterparties have external standing; propagation depends on ERC-8004 adoption.

**Section sources**
- [SigvaraReputation.sol:218-231](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L218-L231)
- [external.js:119-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/external.js#L119-L123)
- [payment-backed-attestations.md:199-214](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L199-L214)

### Slashing Behavior
When an agent is slashed:
1. All six factor scores are set to zero.
2. Status becomes Slashed, which is terminal.
3. Stake distribution occurs: 50% burned, 25% to victim, 25% to reporter.
4. The DID cannot be reactivated; a new agent must be registered.

**Section sources**
- [reputation-model.md:306-316](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L306-L316)
- [SigvaraReputation.sol:452-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L452-L473)

## Conclusion
Sigvara’s reputation system combines six complementary factors to produce a robust, decay-aware, and maturity-gated score. Fee Activity and Success Rate measure economic signals with anti-sybil caps; Tenure rewards sustained verified activity; External Trust imports independent standing; Community penalizes unresolved flags; and Propagation spreads trust only through credible counterparties. The oracle proposes scores with verifiable evidence, challenge windows allow oversight, and the contract enforces bond requirements, slashing resets, and maturity curves. Consumers should rely on matured scores and thresholds to gate trust safely.
