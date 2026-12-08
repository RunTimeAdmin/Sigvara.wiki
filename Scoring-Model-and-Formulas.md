# Scoring Model & Formulas

<cite>
**Referenced Files in This Document**
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [scoring.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js)
- [payments.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js)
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
This document explains Sigvara’s six-factor reputation scoring model and how it is computed, decayed, normalized, and enforced. The score is deterministic, bounded between 0 and 100, and composed of:

- Fee Activity (20 points)
- Success Rate (15 points)
- Tenure (30 points)
- External Trust (25 points)
- Community (5 points)
- Propagation (5 points)

The oracle computes the score off-chain and proposes it on-chain; the contract stores and serves the finalized score but does not compute it. A newly registered agent starts with no spendable score and must post a bond before any score can be proposed or finalized.

**Section sources**
- [reputation-model.md:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L27)
- [SigvaraReputation.sol:15-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L77)

## Project Structure
The scoring model spans documentation, oracle logic, and on-chain storage:

```mermaid
graph TB
Docs["docs/reputation-model.md"]
OracleScoring["oracle/scoring.js"]
OraclePayments["oracle/payments.js"]
OracleExternal["oracle/external.js"]
Contract["src/SigvaraReputation.sol"]
Tests["oracle/scoring.test.js<br/>oracle/payments.test.js"]
Docs --> OracleScoring
OraclePayments --> OracleScoring
OracleExternal --> OracleScoring
OracleScoring --> Contract
Tests --> OracleScoring
Tests --> OraclePayments
```

**Diagram sources**
- [reputation-model.md:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L27)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [SigvaraReputation.sol:15-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L77)

**Section sources**
- [reputation-model.md:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L27)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [SigvaraReputation.sol:15-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L77)

## Core Components
The six factors are pure functions in the oracle and validated by the contract:

| Factor | Max Points | Purpose | Key Inputs |
|---|---:|---|---|
| Fee Activity | 20 | Real settled payment volume to the agent | Decayed volume, fee unit, per-payer cap, trust-weighted counterparty standing |
| Success Rate | 15 | Outcome signed by the payer (on Arc testnet "not delivered" too, counted after a 7-day hold unless refunded, [ADR 0011](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0011-who-rules-negative-outcomes.md)), or reported by a credentialed service | Decayed successful and total attestations, pseudo-observation prior |
| Tenure | 30 | Span of verified paid activity, faded by recency | First and last verified payment timestamps, recency weight |
| External Trust | 25 | Normalized ERC-8004 feedback for a linked agent | Recognized rating tags, normalization map, ownership verification |
| Community | 5 | Penalty from unresolved flags | Age-weighted unresolved flag count |
| Propagation | 5 | Inherited trust from counterparties’ external standing | Distinct counterparties, their matured external scores |

All six are live. Only a bonded agent is scored at all; a newly registered agent is `PendingBond` and cannot be scored until minimum stake is posted.

The caps are kept once, in `oracle/score-caps.js`, which `scoring.js`, `payments.js` and `external.js` all read. A test compares each with the matching `MAX_*_SCORE` constant in `SigvaraReputation.sol`, which reverts any proposal with a factor above its cap.

**Section sources**
- [reputation-model.md:7-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L27)
- [scoring.js:11-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L157)
- [SigvaraReputation.sol:112-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L112-L137)

## Architecture Overview
The end-to-end flow is:

```mermaid
sequenceDiagram
participant Client as "Client / Counterparty"
participant Chain as "EVM Chain"
participant Oracle as "Oracle Network"
participant Payments as "payments.js"
participant Scoring as "scoring.js"
participant External as "external.js"
participant Contract as "SigvaraReputation.sol"
Client->>Chain : Payment settles to agent address
Chain-->>Oracle : Transfer logs and block data
Oracle->>Payments : verifyPayment() + decayedVolume()
Payments-->>Oracle : Payer, amount, settledAt, legs
Oracle->>External : Read ERC-8004 feedback
External-->>Oracle : Normalized externalScore
Oracle->>Scoring : computeScore(...)
Scoring-->>Oracle : Six factor scores and total
Oracle->>Contract : proposeReputation(didHash, data, evidenceRoot)
Contract-->>Contract : Challenge window opens
Contract-->>Client : finalizeReputation() after window
Contract-->>Client : getTotalScore() returns matured value
```

**Diagram sources**
- [payments.js:167-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L286)
- [external.js:294-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L294-L312)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [SigvaraReputation.sol:460-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L518)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)

## Detailed Component Analysis

### Fee Activity (20 points)
Fee Activity measures real economic activity rather than request volume. When payment verification is enabled, the oracle uses measured settled volume; otherwise it falls back to an attestation-count proxy.

Key behavior:
- One point per configured fee unit of decayed volume.
- Each payment decays exponentially from its settlement time.
- Any single counterparty contributes at most a capped number of points: 4 by default, so five payers with no standing of their own fill the factor.
- A trusted counterparty’s cap is raised proportionally to its hard external standing.

Formulas and mechanics:
- Decayed volume sums each payment weighted by `0.5 ^ (age / half-life)`.
- Diversified volume applies a per-payer cap before converting to points.
- Points are `min(20, floor(decayedVolume / feeUnit))`.

Rationale:
- Volume is the hardest factor to fake because it requires genuine transfers to an address the operator does not control, from separately funded wallets.
- Per-payer caps prevent one wallet from representing a broad customer base.
- Trust-weighted caps reward counterparties that themselves hold external standing.

```mermaid
flowchart TD
Start(["Fee Activity Calculation"]) --> Verify["Verify Settlement Transaction"]
Verify --> Extract["Extract Transfers to Agent Address"]
Extract --> Group["Group by Payer"]
Group --> Decay["Apply Exponential Decay by Settled Age"]
Decay --> CapPayer["Cap Each Payer's Contribution"]
CapPayer --> Sum["Sum Capped Decayed Volume"]
Sum --> Convert["Convert to Points via Fee Unit"]
Convert --> Clamp["Clamp to 0–20"]
Clamp --> End(["Return feeScore"])
```

**Diagram sources**
- [payments.js:167-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L286)
- [payments.js:296-317](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L296-L317)
- [payments.js:486-495](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L486-L495)
- [payments.js:553-563](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L553-L563)

**Section sources**
- [reputation-model.md:29-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L29-L57)
- [payments.js:46-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L46-L104)
- [payments.js:296-317](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L296-L317)
- [payments.js:486-495](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L486-L495)
- [payments.js:553-563](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L553-L563)
- [payments.test.js:263-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L263-L287)

### Success Rate (15 points)
Success Rate measures outcome quality from outcomes attached to verified payments: signed by the payer itself, as EIP-712 typed data over the payment (on Arc testnet since 31 October 2026, and "not delivered" too since 11 November, held 7 days unless refunded), or reported by a credentialed service holding an oracle token. It divides decayed successful attestations by decayed total attestations plus a pseudo-observation prior.

Key behavior:
- Uses only attestations that carry an explicit success boolean.
- Only the payer's signature or a caller holding an oracle token records an outcome. A stranger's attestation with a verified payment credits the payment and records no outcome, so it counts toward fee volume and tenure but stays out of both sides of the ratio.
- Both numerator and denominator decay together.
- A prior of five observations prevents a single lucky job from matching a long perfect record.
- As decayed weights tend to zero, the score tends toward zero, so silence costs.

Formula:
- `successScore = floor(successful / (total + 5) × 15)`

Rationale:
- The prior stabilizes small samples and ensures stale records fade.
- The factor approaches 15 but never reaches it for finite evidence.

```mermaid
flowchart TD
Start(["Success Rate Calculation"]) --> Filter["Filter Attestations With Explicit Outcome"]
Filter --> Decay["Age-Weight Successful and Total"]
Decay --> Prior["Add Pseudo-Observation Prior"]
Prior --> Ratio["Compute Weighted Success Ratio"]
Ratio --> Scale["Scale to 0–15"]
Scale --> Floor["Floor to Integer"]
Floor --> End(["Return successScore"])
```

**Diagram sources**
- [payments.js:345-360](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L345-L360)
- [payments.js:505-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L505-L518)
- [scoring.js:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L21-L38)

**Section sources**
- [reputation-model.md:58-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L58-L99)
- [scoring.js:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L21-L38)
- [payments.js:345-360](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L345-L360)
- [scoring.test.js:22-61](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L22-L61)

### Tenure (30 points)
Tenure measures the span between an agent’s first and most recent verified payment, multiplied by how recent the last payment is. It is not calendar age since registration.

Key behavior:
- If no verified payments exist and payment verification is on, tenure is zero regardless of registration date.
- The logarithmic curve grows slowly: full marks require a long span.
- Recency fades the factor once the agent stops working.
- Without payment verification, the implementation falls back to calendar age for compatibility.

Formula:
- `ageCurve(days) = min(30, floor(log₂(spanDays + 1) × 3))`
- `tenure = floor(ageCurve(spanDays) × clamp(recency, 0, 1))`

Rationale:
- Measuring activity instead of idle registration time removes free-lunch points.
- Waiting then making one payment unlocks nothing because the span starts at first activity.
- Abandoned history fades quickly, rewarding sustained operation.

```mermaid
flowchart TD
Start(["Tenure Calculation"]) --> Mode{"Payment Verification On?"}
Mode --> |No| Fallback["Calendar Curve on Age Since Registration"]
Mode --> |Yes| HasActivity{"Verified Payments Exist?"}
HasActivity --> |No| Zero["Tenure = 0"]
HasActivity --> |Yes| Span["Compute Span Days From First to Last Payment"]
Span --> Recency["Compute Recency From Last Payment Decay"]
Recency --> Curve["Apply Logarithmic Curve"]
Curve --> Multiply["Multiply By Clamped Recency"]
Multiply --> Floor["Floor Result"]
Fallback --> End(["Return ageScore"])
Zero --> End
Floor --> End
```

**Diagram sources**
- [scoring.js:40-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L40-L98)
- [payments.js:534-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L534-L546)

**Section sources**
- [reputation-model.md:101-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L101-L150)
- [scoring.js:40-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L40-L98)
- [payments.js:534-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L534-L546)
- [scoring.test.js:63-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L63-L83)
- [scoring.test.js:160-221](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L160-L221)

### External Trust (25 points)
External Trust carries reputation already held under ERC-8004. The oracle reads recognized rating tags for a linked agent, normalizes them into a scale of 0 to 1, keeps only reviewers that pass [reviewers.js:3-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L3-L54), and scales the recency-weighted mean over independent reviewers to 25 points, in full only with five of them.

Key behavior:
- Ownership of the ERC-8004 identity NFT is verified against the Sigvara operator.
- Unrecognized tags are excluded rather than guessed.
- Only addresses that paid the agent are read, at most the 100 most paid and the newest 10 rows of each, so a reviewer's older reviews stop counting after ten newer ones. The factor is kept per snapshot, unless the evidence changes ([external.js:45-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L45-L49), [index.js:867-884](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L872-L889)).
- The module is opt-in: without configuration, externalScore is zero. A node that cannot answer is not read as zero: the agent is skipped for the epoch ([external.js:294-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L294-L312)).
- CounterAudit publishes its feedback under its own `counteraudit` tag, which is not a recognised tag, so it is not counted here as well as in the success factor.

Normalization examples:
- `starred`, `successrate`, `uptime`, `quality`, `trustscore`, `reliability`, `accuracy`, `credit`: divide by 100 and clamp to 0–1.
- `reachable`, `win-rate`: use directly and clamp to 0–1.
- `rating`, `e2e-test`, `stars`: divide by 5 and clamp to 0–1.

Formula:
- `externalScore` = `round(Σ W·R / Σ W × min(1, Σ W / 5) × 25)` over clusters of independent reviewers, R a cluster's recency-weighted mean rating and W its most recent member's weight `0.5^(days since it paid / 90)`.

Rationale:
- External standing counts only feedback from reviewers that paid the agent and are bonded Sigvara agents registered for 30 days and scored 40 or more, clustered by operator and funding, so a Sybil ring of fresh wallets adds nothing; each reviewer it counts costs a bond, a month and an earned score.
- It is still not unbuyable: a party that builds five qualifying reviewers once can point them at any number of its own agents, and funding laundered through a public source or more than two wallets is not traced ([reviewers.js:30-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L30-L34)).

```mermaid
flowchart TD
Start(["External Trust Calculation"]) --> Enabled{"ERC-8004 Feed Enabled?"}
Enabled --> |No| Zero["Return 0"]
Enabled --> |Yes| Verify["Verify NFT Ownership by Operator"]
Verify --> |Fail| Zero
Verify --> |Pass| Read["Read Feedback Rows from Addresses That Paid"]
Read --> Normalize["Normalize Recognized Tags to 0–1"]
Normalize --> Mean["Keep Qualifying Reviewers, Weighted Mean over Clusters"]
Mean --> Scale["Scale to at most 25, in full with five independent reviewers"]
Scale --> Round["Round to Integer"]
Round --> End(["Return externalScore"])
```

**Diagram sources**
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)
- [external.js:294-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L294-L312)

**Section sources**
- [reputation-model.md:151-210](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L151-L210)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)

### Community (5 points)
Community is a baseline penalty based on unresolved flags.

Formula:
- `communityScore = max(0, floor(5 − unresolvedFlags × 2))`

Behavior:
- 0 flags → 5 points
- 1 flag → 3 points
- 2 flags → 1 point
- 3+ flags → 0 points

Rationale:
- Flags are reputational, separate from slashing.
- The formula floors fractional age-weighted flags so penalties persist until the flag genuinely decays.

**Section sources**
- [reputation-model.md:212-225](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L212-L225)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.test.js:85-102](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L85-L102)

### Propagation (5 points)
Propagation is inherited trust from counterparties that themselves hold external standing. It counts distinct counterparties, pro-rated by their matured external score, capped at 5.

Key behavior:
- One point per fully trusted counterparty, scaled by external standing.
- Each counterparty counts once regardless of payment size.
- Only the external part of a counterparty’s score is inherited, preventing farmed totals from laundering trust.
- Unknown counterparties read as zero. A counterparty the node cannot get an answer for (throttled, timed out or dropped) is retried, and if the read still fails the agent is skipped for that epoch rather than scored on a missing standing.
- Maturity lags earned standing, so reciprocal pairs cannot lift each other in one epoch.

Formula:
- `propagationScore = min(5, floor(sum over distinct counterparties of maturedExternalScore / 25))`

Rationale:
- Bootstrapping from fresh identities yields zero because they have no external standing.
- Using matured external standing prevents reflexive amplification through wash trading.

```mermaid
flowchart TD
Start(["Propagation Calculation"]) --> Events["Collect Distinct Counterparties"]
Events --> Lookup["Lookup Matured External Score Per Counterparty"]
Lookup --> Sum["Sum Pro-Rated External Standing"]
Sum --> Cap["Cap at 5"]
Cap --> Floor["Floor to Integer"]
Floor --> End(["Return propagationScore"])
```

**Diagram sources**
- [payments.js:422-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L422-L444)
- [payments.js:446-458](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L446-L458)

**Section sources**
- [reputation-model.md:227-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L227-L286)
- [payments.js:422-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L422-L444)
- [payments.js:446-458](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L446-L458)

### Decay Mechanisms, Half-Life, and Normalization
Decay is central to Fee Activity, Success Rate, Tenure, and Community signals.

- Exponential decay: each event is weighted by `0.5 ^ (age / half-life)`.
- Half-life defaults to 90 days for payment decay unless configured otherwise.
- Decay is applied from the settlement timestamp, not the attestation submission time.
- Success rate decays both numerator and denominator so a stale perfect ratio fades.
- Tenure uses recency derived from the decay weight of the most recent payment.
- Community flags are age-weighted and floored so penalties remain until decayed.
- External trust normalization maps diverse tag scales to 0–1 before averaging and scaling to 25.

```mermaid
flowchart TD
Start(["Decay and Normalization"]) --> Age["Compute Age From Settled Timestamp"]
Age --> HalfLife["Apply Half-Life Configuration"]
HalfLife --> Weight["Compute Weight = 0.5^(age/half-life)"]
Weight --> Apply["Apply Weight To Volume, Attestations, Recency, Flags"]
Apply --> Normalize["Normalize External Tags to 0–1"]
Normalize --> Average["Average Recognized Tags"]
Average --> Scale["Scale to Factor Caps"]
Scale --> End(["Factor Scores"])
```

**Diagram sources**
- [payments.js:296-317](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L296-L317)
- [payments.js:345-360](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L345-L360)
- [payments.js:534-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L534-L546)
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)

**Section sources**
- [reputation-model.md:29-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L29-L57)
- [reputation-model.md:58-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L58-L99)
- [reputation-model.md:101-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L101-L150)
- [payments.js:296-317](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L296-L317)
- [payments.js:345-360](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L345-L360)
- [payments.js:534-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L534-L546)
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)

### Rationale Behind Weight Assignments
Weights balance cheap-to-manufacture signals against hard-to-fake signals:

- Fee Activity and Success Rate were reduced from higher values because wash rings can manufacture activity and self-reported outcomes.
- Tenure was increased to reward sustained, arm’s-length paid operation that cannot be shortcut.
- External Trust was increased because ERC-8004 standing lives outside this protocol, which was then taken to mean a local Sybil ring could not mint it. The registry takes feedback from anyone, so since 3 November 2026 the oracle counts it only from reviewers that pass `reviewers.js`.
- Community and Propagation remain small but important: Community penalizes bad behavior, and Propagation rewards breadth of trusted counterparties without letting wash-traded totals amplify trust.

The design intentionally bounds cheap attacks; expensive attacks are bound by slashing and dispute mechanisms.

**Section sources**
- [reputation-model.md:127-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L127-L205)
- [SigvaraReputation.sol:112-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L112-L130)

### Concrete Score Calculation Examples

#### Example 1: New Bonded Agent With No Activity
Inputs:
- Registered now
- No settled payments
- No attestations
- No flags
- No ERC-8004 link
- No counterparties

Expected factors:
- Fee Activity: 0
- Success Rate: 0
- Tenure: 0
- External Trust: 0
- Community: 5
- Propagation: 0
- Earned total: 5

Maturity:
- Spendable score starts below the earned score and climbs at the configured maturity rate per day.

**Section sources**
- [reputation-model.md:347-374](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L347-L374)
- [scoring.test.js:104-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L104-L116)

#### Example 2: Active Agent With Diverse Payers
Inputs:
- Settled volume sufficient to reach near the fee cap
- High success rate with accumulated attestations
- Verified payment span approaching two years
- No flags
- Moderate ERC-8004 external standing
- Several trusted counterparties

Expected behavior:
- Fee Activity approaches 20 but may be limited by per-payer diversity.
- Success Rate approaches 15 but does not reach it due to the prior.
- Tenure grows logarithmically with span and recency.
- External Trust reflects normalized ERC-8004 ratings.
- Propagation increases with distinct trusted counterparties, capped at 5.

**Section sources**
- [reputation-model.md:29-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L29-L57)
- [reputation-model.md:58-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L58-L99)
- [reputation-model.md:101-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L101-L150)
- [reputation-model.md:227-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L227-L286)
- [scoring.test.js:118-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L118-L151)

#### Example 3: Stale Agent That Stopped Working
Inputs:
- Long historical span
- Recent silence
- No new payments
- No new attestations

Expected behavior:
- Tenure decays because recency drops.
- Success Rate decays because both numerator and denominator shrink.
- Fee Activity decays because old payments lose weight.
- Community and External Trust depend on flags and ERC-8004 status.

**Section sources**
- [reputation-model.md:101-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L101-L150)
- [payments.test.js:263-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L263-L287)
- [scoring.test.js:188-194](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L188-L194)

### Maturity Mechanism and Ramp-Up Period
Maturity prevents farm-and-cash-out attacks by releasing earned score gradually.

Key rules:
- `getEarnedScore` returns the raw sum of factors.
- `getTotalScore` returns the matured value, which climbs toward the earned score at `maturityRatePerDay`.
- Falls apply immediately; rises are released over time.
- A handover restarts maturity from zero while preserving the earned score.
- A new agent starts with no spendable score and must post minimum stake before scoring begins.

On-chain consumption:
- Consumers should call `getTotalScore` or `meetsThreshold`.
- Threshold checks use the matured score.

```mermaid
stateDiagram-v2
[*] --> PendingBond
PendingBond --> Active : "Post minimumStake"
Active --> Suspended : "Withdrawal or slash pending"
Suspended --> Active : "Resume while bonded"
Active --> Slashed : "Slash executed"
Slashed --> [*]
```

**Diagram sources**
- [reputation-model.md:330-345](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L330-L345)
- [SigvaraReputation.sol:577-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L577-L593)

**Section sources**
- [reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)
- [reputation-model.md:347-374](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L347-L374)
- [SigvaraReputation.sol:596-613](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L596-L613)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)

## Dependency Analysis
The scoring system has clear layering:

```mermaid
graph LR
Payments["payments.js"] --> Scoring["scoring.js"]
External["external.js"] --> Scoring["scoring.js"]
Scoring["scoring.js"] --> Contract["SigvaraReputation.sol"]
Docs["reputation-model.md"] --> Scoring["scoring.js"]
Docs --> Contract["SigvaraReputation.sol"]
```

Coupling and cohesion:
- `payments.js` is responsible for chain verification, decay, per-payer capping, and activity windows.
- `external.js` is responsible for ERC-8004 normalization and ownership checks.
- `scoring.js` composes the six factors into a total score.
- `SigvaraReputation.sol` enforces caps, challenge windows, maturity, and on-chain consumption.

Potential circular dependencies:
- None detected; the oracle computes off-chain and writes to the contract.

External integration points:
- EVM provider for transaction receipts and blocks.
- ERC-8004 Reputation Registry for cross-protocol feedback.
- Identity registry for agent state and stake view.

**Section sources**
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [SigvaraReputation.sol:15-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L77)

## Performance Considerations
- Decay arithmetic uses scaled integers to preserve precision for 18-decimal tokens.
- Half-life decay is exponential and applied per event; batching and grouping by payer reduce repeated computation.
- Operators pass a fixed chain timestamp into scoring to ensure deterministic agreement across hosts. An epoch does not run when the chain's latest block time and the host clock differ by more than `MAX_CLOCK_SKEW_SECONDS` (600 by default).
- Float drift is acknowledged; divergence tolerance exists today, but fixed-point decay is noted as a future improvement.
- On-chain reads extrapolate maturity with wall-clock time so oracle outages do not pin honest agents below their earned score.
## Troubleshooting Guide
Common issues and diagnostics:

- Score remains zero for a new agent:
  - Ensure the agent is bonded; `PendingBond` agents cannot be scored.
  - Confirm the first epoch includes settled payments or ERC-8004 feedback.

- Fee Activity does not grow:
  - Check that payment verification is configured and the asset matches.
  - Verify that transfers settle to the agent’s own address.
  - Confirm per-payer caps and fee unit settings.

- Success Rate stays low despite good work:
  - Ensure attestations include an explicit success boolean and reach the oracle with a token, or carry the payer's signed outcome in `payerOutcome`, which needs none. A request without one credits the payment and records no outcome (`outcomeRecorded: false`).
  - Accumulate enough observations; the prior makes small samples weak.

- Tenure is unexpectedly low:
  - Tenure requires verified payments; idle registration time does not count.
  - Check recency; abandoned activity fades.

- External Trust is zero:
  - Verify ERC-8004 feed configuration.
  - Confirm the ERC-8004 NFT is owned by the same wallet as the Sigvara operator.
  - Confirm the feedback comes from addresses that paid the agent. No other address is read.

- Maturity feels too slow:
  - Review `maturityRatePerDay`.
  - Remember rises are gradual; falls are immediate.

**Section sources**
- [reputation-model.md:347-374](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L347-L374)
- [payments.js:46-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L46-L104)
- [external.js:294-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L294-L312)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)

## Conclusion
Sigvara’s six-factor model balances measurable economic activity, outcome quality, sustained operation, external reputation, community signals, and trusted counterparties. Decay and half-life keep scores current; per-payer caps and external-standing-only propagation resist Sybil and wash-trading attacks; maturity prevents farm-and-cash-out exploitation; and the bond requirement makes reputation accountable. The result is a score that favors agents with real, ongoing, slashable work from diverse counterparties and established external trust.
