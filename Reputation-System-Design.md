# Reputation System Design

<cite>
**Referenced Files in This Document**   
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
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
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)

**Section sources**
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)

## Core Components
Sigvara’s reputation is a deterministic 0–100 score composed of six live factors:

| Factor | Max Points | Source | Formula Summary |
|---|---:|---|---|
| Fee Activity | 20 | Settled payments to the agent’s own address | `min(20, decayedVolume / PAYMENT_FEE_UNIT)`, capped per payer |
| Success Rate | 15 | Outcome signed by the payer (on Arc testnet "not delivered" too, counted after a 7-day hold unless refunded, [ADR 0011](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0011-who-rules-negative-outcomes.md)), or reported by a credentialed service | `floor(successful / (total + 5) × 15)` on decayed weights |
| Tenure | 30 | Span of verified trading faded by recency | `min(30, floor(log₂(spanDays+1) × 3)) × recency` |
| External Trust | 25 | Normalized ERC-8004 feedback for a linked agent, from reviewers that paid it and are bonded Sigvara agents | Recency-weighted mean of qualifying reviewers' ratings × 25, in full only with five independent reviewers |
| Community | 5 | Unresolved flags | `max(0, 5 − flags × 2)` |
| Propagation | 5 | Standing of counterparties that paid | 1 point per fully-trusted counterparty, pro-rated by its external standing |

Only bonded agents are scored. A newly registered agent starts as PendingBond and cannot be proposed until it posts minimum stake.

Key mathematical properties:
- Decay makes volume and success ratios time-sensitive so idle history does not persist indefinitely.
- Per-payer caps prevent small rings from masquerading as diverse customer bases.
- Tenure measures activity span, not calendar age since registration.
- External trust comes from an independent registry and counts only reviewers that paid the agent and are bonded Sigvara agents registered for 30 days, so the agent cannot fill it from fresh wallets.
- Propagation uses only the external part of a counterparty’s score to avoid laundering farmed totals.

**Section sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [SigvaraReputation.sol:22-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L22-L30)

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
- [architecture.md:44-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L44-L100)
- [payment-backed-attestations.md:73-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L73-L90)
- [SigvaraReputation.sol:375-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L454)

## Detailed Component Analysis

### Six-Factor Breakdown and Formulas

#### Fee Activity (20 points)
Fee Activity measures real economic activity rather than request volume. When payment verification is enabled, the oracle reads settled transfers to the agent’s own address and converts accumulated volume into points using `PAYMENT_FEE_UNIT`. Each payment is decayed by age using `0.5^(age/half-life)`, and any single payer’s contribution is capped at `PAYMENT_MAX_PER_PAYER` points.

Mathematical summary:
- Decayed volume = sum of `(amount × decayWeight)` across events.
- Fee points = `min(20, floor(decayedVolume / PAYMENT_FEE_UNIT))`.
- Per-payer cap ensures diversity: `PAYMENT_MAX_PER_PAYER` defaults to 4 points, so reaching 20 requires five distinct payers with no standing of their own, fewer if the payers are themselves trusted.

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
- [reputation-model.md:29-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L29-L57)
- [payment-backed-attestations.md:165-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L239)
- [payments.js:288-317](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L288-L317)
- [payments.js:486-495](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L486-L495)
- [payments.js:553-563](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L553-L563)

#### Success Rate (15 points)
Success Rate reflects outcomes attached to verified payments: signed by the payer itself (on Arc testnet since 31 October 2026, and "not delivered" too since 11 November, held 7 days unless refunded), or reported by a credentialed service holding an oracle token. It divides successful weight by total weight plus a pseudo-observation prior of 5. This prior prevents one lucky job from matching a long record and ensures decayed records shrink toward zero when activity stops.

Mathematical summary:
- Success points = `floor(successful / (total + 5) × 15)`.
- Both numerator and denominator use decayed weights.
- As decayed weight tends to zero, the ratio pulls the score down.

Rationale:
- Combines rate and volume: both high success and sufficient observations are needed.
- Prior stabilizes small samples and prevents stale perfect ratios from holding forever.
- Negative outcomes require stronger provenance because they directly lower the score.

Evidence sources:
- Outcomes come from the payer, who signs one as EIP-712 typed data over the payment and needs no token, or from a caller holding an oracle token. CounterAudit carries payer-signed outcomes to the operators; its relay of an org's own reported outcome has been off in production since 30 October 2026. Each outcome is attached to a verified payment receipt.
- A stranger's attestation with a verified payment credits the payment and records no outcome, the same as a payment found by the chain scan.

Anti-sybil measures:
- Payer identity is taken from chain logs.
- Per-payer caps apply to success weight similarly to volume.
- Without an oracle token or the payer's signature no outcome is recorded, and a negative needs a token or the payer's own signature (since 11 November 2026 the testnet operators take a payer's signed "not delivered", held for 7 days and cancelled by a full refund from the agent, per ADR 0011), which prevents cheap downgrade attacks.

**Section sources**
- [reputation-model.md:58-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L58-L100)
- [scoring.js:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L21-L38)
- [payment-backed-attestations.md:46-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L46-L71)
- [payments.js:345-360](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L345-L360)

#### Tenure (30 points)
Tenure measures the span between an agent’s first and most recent verified payment, multiplied by recency. It no longer measures time since registration because waiting was free and did not prove ongoing work.

Mathematical summary:
- Age curve = `min(30, floor(log₂(spanDays+1) × 3))`.
- Tenure = `ageCurve(spanDays) × recency`.
- Recency is the decay weight of the last verified payment.

Rationale:
- With payment verification on, an agent that never worked scores zero regardless of registration age.
- A single payment after a long wait does not unlock tenure because the span starts at first activity.
- Abandoned activity fades quickly; two years of trading abandoned a year ago is worth about one point.

Evidence sources:
- Verified payments provide first and last activity timestamps.
- If payment verification is off, the system falls back to the older calendar curve for compatibility.

Anti-sybil measures:
- Payments from the agent’s own operator do not enter the span.
- The span must be built from arm’s-length trade.

**Section sources**
- [reputation-model.md:101-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L101-L150)
- [scoring.js:40-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L40-L98)
- [payments.js:520-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L520-L546)

#### External Trust (25 points)
External Trust carries reputation already established under ERC-8004. The oracle reads feedback for an agent linked to an ERC-8004 identity owned by the same operator wallet, only from addresses that paid the agent (at most the 100 most paid, and the newest 10 rows of each), normalizes recognized rating dimensions, counts only reviewers that pass `reviewers.js`, and scales the recency-weighted mean over independent reviewers to 25 points. The factor is kept per snapshot, unless the evidence changes ([external.js:45-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L45-L49), [index.js:874-891](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L874-L891)).

Mathematical summary:
- Recognized tags are normalized to 0–1 values.
- External score = `round(Σ W·R / Σ W × min(1, Σ W / 5) × 25)` over clusters of independent reviewers, R a cluster's recency-weighted mean rating and W its most recent member's weight `0.5^(days since it paid / 90)`.
- CounterAudit publishes under its own `counteraudit` tag, which is not one of the recognised tags, so its feedback is not counted a second time.

Rationale:
- External standing counts only feedback from bonded Sigvara agents registered for 30 days that paid the agent, clustered by operator and funding, so the agent cannot fill it from its own fresh wallets ([reputation-model.md:163-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L163-L205)).
- Ownership verification ensures the linked ERC-8004 identity belongs to the operator.
- An unconfigured external feed returns zero. A node that cannot answer for the feed skips the agent for the epoch rather than reading as zero ([external.js:294-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L294-L312)), and with `EXTERNAL_LINK_FROM_BLOCK` set an ERC-8004 registry whose chain cannot be read stops all scoring, so the two operators cannot score from different links ([index.js:1742-1754](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1742-L1754)).

Evidence sources:
- ERC-8004 Reputation Registry feedback rows.
- Operator ownership check against the ERC-8004 identity NFT.

Anti-sybil measures:
- Only recognized tag schemas are normalized; bespoke scales are ignored.
- Revoked feedback is skipped.
- Ownership mismatch yields zero.

**Section sources**
- [reputation-model.md:151-211](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L151-L211)
- [external.js:1-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L99)
- [external.js:247-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L312)

#### Community (5 points)
Community score starts at the full 5 points and is reduced by unresolved flags. Flags are raised by credentialed services through `POST /flag`, separate from slashing.

Mathematical summary:
- Community points = `max(0, 5 − flags × 2)`.
- Flags are age-weighted and floored so penalties remain until they genuinely decay.

Rationale:
- Flags are reputational, not economic; slashing remains the economic penalty path.
- Flooring avoids early forgiveness of fractional flag weight.

Evidence sources:
- Watchdog scanners report misbehaving agents.
- Token holders raise flags with `POST /flag` and clear their own with `POST /flag/resolve`, where `admin` clears any; a flag decays on a 30-day half-life by default.

**Section sources**
- [reputation-model.md:212-225](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L212-L225)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [architecture.md:67-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L67-L68)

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
- A counterparty the node cannot get an answer for (throttled, timed out or dropped) is retried; if the read still fails the agent is skipped for that epoch, because a failed read says nothing about the counterparty.

**Section sources**
- [reputation-model.md:227-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L227-L286)
- [payments.js:422-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L422-L444)
- [payments.js:446-458](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L446-L458)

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
- [reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)
- [SigvaraReputation.sol:722-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L722-L811)

#### Self-Payment Detection
Self-payments are refused when the payer equals the agent’s address, or its operator at the payment’s own block. This raises the cost of fake activity from gas-only to deliberate funding of separate wallets.

**Section sources**
- [payment-backed-attestations.md:203-217](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L203-L217)
- [payments.js:362-375](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L362-L375)

#### Diversity Caps
Per-payer caps limit how much any single counterparty can contribute to fee activity and success evidence. This forces diversity: reaching maximum fee points requires multiple separately funded payers, five at the default of 4 points per payer when the payers have no standing of their own, and as few as three when each is fully trusted.

**Section sources**
- [reputation-model.md:50-53](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L50-L53)
- [payment-backed-attestations.md:231-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L231-L239)
- [payments.js:80-103](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L80-L103)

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
- [payment-backed-attestations.md:165-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L201)
- [payments.js:288-317](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L288-L317)

#### Maturity Curve
Maturity controls spendability:
- `getTotalScore` returns matured value.
- `getEarnedScore` returns raw computed total.
- Threshold checks use matured value.
- Transfers restart maturity to prevent buying aged scored identities.

**Section sources**
- [reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)
- [SigvaraReputation.sol:722-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L722-L811)

### Oracle Role, Challenge Windows, and Finalization

#### Oracle Epochs
The oracle recomputes every factor each epoch, scans the identity registry for agents that have bonded, and proposes a score plus a Merkle root over evidence. Two bonded operators run: one proposes, another checks independently without overwriting live proposals.

**Section sources**
- [reputation-model.md:424-445](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L424-L445)
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)

#### Proposal and Challenge Window
Proposals open a challenge window during which:
- Anyone can finalize after the window expires.
- The slashing committee can reject a bad proposal outright.
- A fresh proposal replaces a still-pending one and restarts the window.

Finalization:
- Permissionless execution. It refuses a proposal whose proposer has since lost its authority (operator removed, signer cleared or `ORACLE_ROLE` revoked), and its successor replaces that proposal. The Arc testnet proxies have had this check since 26 October 2026, and it covers proposals made after that date.
- On main, the end of the window is fixed when the score is proposed, and the window itself is held between 1 hour and 7 days.
- Re-checks agent scorable status.
- Stores finalized score and evidence root.
- Sets maturity anchor from matured score before update, and keeps the time built up toward the next point, so how often an agent is finalized does not change how fast it matures.

**Section sources**
- [SigvaraReputation.sol:375-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L538)

#### Evidence Verification
Each proposal includes a Merkle root over evidence leaves. Verifiers can rebuild leaves from the on-chain transaction plus the outcome the oracle reports, and verify them against the stored root without trusting the oracle’s state file.

Leaf encoding:
- Double-hashed leaf prevents internal node collision.
- Odd nodes promoted to keep tree valid.
- Sorted pairing matches OpenZeppelin’s Merkle proof.

**Section sources**
- [payment-backed-attestations.md:248-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L318)
- [SigvaraReputation.sol:814-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L830)

### Concrete Score Calculation Examples

#### Example 1: New Bonded Agent
A brand-new bonded agent has:
- Fee Activity: 0
- Success Rate: 0
- Tenure: 0
- External Trust: 0, even with linked ERC-8004 feedback, since feedback counts only from reviewers that paid the agent
- Community: 5
- Propagation: 0

Starting earned score: 5. Matured score climbs toward 5 at the configured maturity rate.

**Section sources**
- [reputation-model.md:347-375](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L347-L375)

#### Example 2: Diverse Active Agent
An agent with:
- 2,000 USDC settled volume → 20 fee points
- 100 successes out of 105 observations → 13 success points (the prior of 5 keeps it below 15)
- 2-year span with recent activity → 28 tenure points
- Linked ERC-8004 feedback averaging 80%, from five independent reviewers that qualify and each paid it in the last three days → 20 external points
- No flags → 5 community points
- Five counterparties with strong external standing → 5 propagation points

Earned score is 91 of 100. Consumers should gate on matured score, not just earned score.

**Section sources**
- [reputation-model.md:29-234](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L29-L234)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

#### Example 3: Threshold Validation
A consumer contract gates access using:
- `meetsThreshold(didHash, threshold)`
- Reads matured score via `getTotalScore`

This ensures thresholds reflect spendable reputation, not instantly claimable peaks. `meetsThreshold` does not check the agent's status or bond, so a suspended agent passes it; `SigvaraReader.isTrusted`, deployed on Arc testnet at `0x99B15D0a2cdaf8610D3fBa6C7c0ed2D48b34fa17`, adds both checks, and its form `isTrusted(agent, minScore, minBond)` also asks for a bond of at least `minBond` ([SigvaraReader.sol:77-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol#L77-L85)).

**Section sources**
- [reputation-model.md:393-421](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L393-L421)
- [SigvaraReputation.sol:847-849](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L847-L849)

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
- [architecture.md:12-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L42)
- [SigvaraReputation.sol:11-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L11-L12)

Key dependencies:
- ERC-8004 provides canonical identity and raw feedback.
- Payers provide signed outcomes, which CounterAudit can carry to the operators; a token holder can also report one.
- Watchdog scanners provide flags.
- Chain logs provide payment evidence.
- SigvaraStaking slashes agents and triggers reputation reset.
- Consumers read matured scores for gating.

**Section sources**
- [architecture.md:1-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L42)
- [SigvaraReputation.sol:143-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L143-L151)

## Performance Considerations
- Decayed weights use scaled integers to preserve precision for 18-decimal tokens.
- Small-weight events are pruned to prevent unbounded state growth.
- Oracle epochs scan blocks in chunks with progress checkpointing to handle rate-limited RPCs. A span a node refuses for its size is read in halves.
- Float drift between operators is tolerated within a divergence tolerance until fixed-point arithmetic is adopted.
- Maturity accrues on read, so oracle outages cannot hold honest agents below their earned score indefinitely.
## Troubleshooting Guide

### Common Issues
- **Proposal rejected**: Check if the agent is registered, not slashed, and bonded.
- **Challenge window active**: Wait until the window expires before finalizing.
- **Finalize reverts with `ProposerNotAuthorized`** (main): The proposer of the pending score no longer holds `ORACLE_ROLE` or is no longer an active operator. A fresh proposal replaces it.
- **No score pending**: Ensure a proposal exists before finalizing.
- **Evidence verification fails**: Confirm leaf encoding, settledAt units, and Merkle proof structure.
- **External trust zero**: Verify ERC-8004 configuration and ownership, and that the reviewers paid the agent: no other address is read. A feed the node cannot reach skips the agent rather than scoring it zero.
- **Propagation zero**: Ensure counterparties have external standing; propagation depends on ERC-8004 adoption.

**Section sources**
- [SigvaraReputation.sol:244-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L244-L261)
- [external.js:177-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L177-L181)
- [payment-backed-attestations.md:264-282](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L264-L282)

### Slashing Behavior
When an agent is slashed:
1. All six factor scores are set to zero.
2. Status becomes Slashed, which is terminal.
3. Stake distribution occurs: 75% burned, 25% to victim, nothing to the reporter.
4. The DID cannot be reactivated; a new agent must be registered.

**Section sources**
- [reputation-model.md:378-390](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L378-L390)
- [SigvaraReputation.sol:572-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L572-L593)

## Conclusion
Sigvara’s reputation system combines six complementary factors to produce a robust, decay-aware, and maturity-gated score. Fee Activity and Success Rate measure economic signals with anti-sybil caps; Tenure rewards sustained verified activity; External Trust imports independent standing; Community penalizes unresolved flags; and Propagation spreads trust only through credible counterparties. The oracle proposes scores with verifiable evidence, challenge windows allow oversight, and the contract enforces bond requirements, slashing resets, and maturity curves. Consumers should rely on matured scores and thresholds to gate trust safely.
