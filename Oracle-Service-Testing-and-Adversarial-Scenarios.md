# Oracle Service Testing & Adversarial Scenarios

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [adversarial.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js)
- [scoring.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js)
- [payments.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js)
- [metrics.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js)
- [epoch-policy.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.test.js)
- [payment-scan.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js)
- [config.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/config.test.js)
- [secrets.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/secrets.test.js)
- [store.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.test.js)
- [state-serialize.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/state-serialize.test.js)
- [chain-safety.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain-safety.test.js)
- [attest.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/attest.test.js)
- [http.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http.test.js)
- [robustness.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/robustness.test.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [payment-scan.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js)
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
This document explains how the Sigvara oracle tests validate reputation scoring, payment verification, metrics collection, epoch scheduling, and chain-scanning behavior. It focuses on adversarial scenarios that simulate malicious actors, sybil rings, wash trading, manipulation attempts against community and propagation factors, and operator disagreement. It also provides guidance for performance testing epoch processing, score computation, API response times, load handling, monitoring coverage, environment setup, and validation of decentralization properties.

The repository includes:
- Contract-level tests under `test/` and Foundry configuration: 654 tests as of 22 October 2026, including 11 invariants. Without a fork URL 647 run and 7 skip.
- Oracle Node.js tests under `oracle/`: 751 tests, no network access required.
- SDK tests under `packages/sdk/test/`: 168 tests, 8 of which skip without a live deployment.
- Documentation describing protocol architecture, reputation model, and deployment status.

**Section sources**
- [README.md:21-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L21-L63)
- [README.md:509-517](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L563-L573)

## Project Structure
The oracle test suite is organized by feature:
- Adversarial scoring tests assert economic resistance to wash rings and sybil bootstrap attacks.
- Scoring tests validate each factor and determinism across operators.
- Payment tests verify settlement integrity, decay, diversity, self-payment detection, and outcome semantics.
- Metrics tests ensure every counter/gauge is declared, exposed, and structurally valid.
- Epoch policy tests enforce proposal/finalize timing, checker divergence rules, and safe concurrency.
- Payment scan tests implement ADR 0003 pull scanning with pacing, batching, canary checks, and checkpoint safety.
- Startup and state tests (`config.test.js`, `secrets.test.js`, `store.test.js`, `state-serialize.test.js`) cover the refusal of unusable settings and malformed keys, state loading with `.bak` recovery, and the state file written in pieces.
- Chain safety tests (`chain-safety.test.js`) cover a transaction that never lands, an absurd fee, an RPC on the wrong chain and a proposal the contract would refuse, using real ethers objects against a fake JSON-RPC endpoint.
- End-to-end tests (`attest.test.js`, `http.test.js`, `robustness.test.js`, `payer-reads.test.js`, `scan-checkpoint.test.js`) run the real `index.js` and `watcher.js` as child processes against a stubbed chain from `test-support/`, so startup refusals, exit codes, request handling and the order in which an epoch charges and proposes are tested as they happen.

```mermaid
graph TB
subgraph "Oracle Test Suite"
ADV["Adversarial Tests"]
SCORING["Scoring Tests"]
PAYMENTS["Payment Verification Tests"]
METRICS["Metrics Tests"]
EPOCH["Epoch Policy Tests"]
SCAN["Payment Scan Tests"]
end
ADV --> SCORING
ADV --> PAYMENTS
SCORING --> PAYMENTS
METRICS --> EPOCH
SCAN --> PAYMENTS
```

**Diagram sources**
- [adversarial.test.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L29)
- [scoring.test.js:1-6](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L1-L6)
- [payments.test.js:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L1-L24)
- [metrics.test.js:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L1-L8)
- [epoch-policy.test.js:1-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.test.js#L1-L9)
- [payment-scan.test.js:1-7](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L1-L7)

**Section sources**
- [README.md:509-517](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L563-L573)

## Core Components
This section maps the core components exercised by the tests and their responsibilities.

- Scoring pipeline: pure functions compute fee activity, success rate, tenure, external trust, community flags, and propagation. The total is capped at 100. Deterministic time input prevents operator drift.
- Payment verification: validates ERC-20 Transfer logs, enforces minimum amount, confirmations, asset matching, payer provenance, self-payment refusal, and outcome semantics.
- Metrics registry: in-memory counters and gauges exported as Prometheus text; tests assert completeness, family grouping, TYPE declarations, and evidence cache exposure.
- Epoch policy: decides propose/skip/finalize actions, validates timer intervals, tolerance bounds, divergence comparison, and chunked mapping concurrency, and holds the clock-skew check and the stale-scoring rule that `/health` uses.
- Payment scan (ADR 0003): pulls Transfer logs, plans credits, batches recipients, paces RPC calls, verifies query mechanism via canary, and advances checkpoints safely.

**Section sources**
- [scoring.js:9-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L157)
- [payments.js:44-532](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L46-L574)
- [metrics.js:8-331](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [epoch-policy.js:16-192](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L232)
- [payment-scan.js:83-392](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L83-L422)

## Architecture Overview
The oracle computes a normalized reputation score from payment-backed attestations and external signals, proposes it on-chain, and exposes it through APIs. A second bonded operator runs in checker mode to detect divergence.

```mermaid
sequenceDiagram
participant Client as "Client / Counterparty"
participant Oracle as "Sigvara Oracle"
participant Chain as "Arc Testnet"
participant Reputation as "SigvaraReputation"
participant Checker as "Checker Operator"
Client->>Oracle : Attestation + settlement txHash
Oracle->>Chain : Verify transfer logs and timestamps
Chain-->>Oracle : Receipt, block timestamp
Oracle->>Oracle : Compute six-factor score
Oracle->>Reputation : proposeReputation(didHash, data, root)
Reputation-->>Oracle : ScoreProposed(proposedAt)
Note over Reputation : Challenge window open
alt Committee rejects
Committee->>Reputation : rejectReputation(didHash)
else Window elapses unchallenged
Client->>Reputation : finalizeReputation(didHash)
Reputation-->>Client : ReputationUpdated(totalScore)
end
Checker->>Oracle : Re-score pending proposal
Checker->>Reputation : finalize only if agreed
```

**Diagram sources**
- [README.md:329-354](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L380-L405)
- [epoch-policy.js:121-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L121-L158)

**Section sources**
- [README.md:70-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L104-L138)
- [README.md:329-354](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L380-L405)

## Detailed Component Analysis

### Adversarial Scoring Tests
These tests feed attacker-crafted payment sets into the real scoring pipeline without stubs, ensuring changes cannot weaken caps silently. Key scenarios:
- Single-payer cap: one wallet cannot buy more than `maxPerPayer` points regardless of volume or frequency.
- Wash ring ceiling: multiple wallets controlled by an attacker reach a bounded total; the design intentionally reduces fee/success weight and increases tenure/external trust to make rings expensive.
- Sybil bootstrap: zero-scored counterparties raise no caps and grant no propagation; farmed standing does not launder into targets.
- Time and decay: tenure rewards elapsed paid activity; abandoned farms decay rather than holding scores.
- Failure reporting: hiding failures is bounded by prior; a handful of perfect outcomes cannot outrank sustained evidence.
- Flags: community damage is bounded; five flags cost exactly the community factor.

```mermaid
flowchart TD
Start(["Adversarial Scenario"]) --> BuildEvents["Build wash ring events<br/>by wallet count and span"]
BuildEvents --> ScorePipeline["Run payments.byPayer / diversifiedVolume / diversifiedAttestations / propagationScore / activityWindow"]
ScorePipeline --> ComputeScore["computeScore with registeredAt, flags, externalScore"]
ComputeScore --> AssertBounds{"Total and factors within expected bounds?"}
AssertBounds --> |Yes| Pass["Test passes"]
AssertBounds --> |No| Fail["Test fails — caps weakened"]
```

**Diagram sources**
- [adversarial.test.js:59-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L59-L79)
- [adversarial.test.js:96-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L150)
- [adversarial.test.js:156-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L157-L194)
- [adversarial.test.js:199-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L200-L219)
- [adversarial.test.js:224-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L225-L255)

**Section sources**
- [adversarial.test.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L29)
- [adversarial.test.js:96-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L150)
- [adversarial.test.js:156-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L157-L194)
- [adversarial.test.js:199-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L200-L219)
- [adversarial.test.js:224-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L225-L255)

### Scoring Algorithm Tests
Unit tests cover each factor and the composite score:
- Fee score: proxy when payment verification is off; measured volume when required.
- Success score: Bayesian prior prevents single observations from maxing out; decaying records fade toward zero.
- Age/tenure: logarithmic curve over paid activity span; recency weights recent activity; calendar fallback preserved when verification is off.
- Community score: flags reduce points; floor at zero.
- External and propagation: clamped to contract caps; propagation uses HARD standing only.
- Determinism: same inputs and chain clock produce identical scores across hosts.

```mermaid
classDiagram
class Scoring {
+feeScore(attestationTotal)
+successScore(successful, total, prior)
+ageCurve(days)
+ageScore(registeredAtSeconds, activity, nowMs)
+communityScore(unresolvedFlags)
+computeScore(opts)
}
class Payments {
+decayedVolume(events, halfLifeMs, now)
+decayedAttestations(events, halfLifeMs, now)
+activityWindow(events, halfLifeMs, now)
+propagationScore(events, payerScores)
}
Scoring --> Payments : "uses measured factors"
```

**Diagram sources**
- [scoring.js:9-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L157)
- [payments.js:240-496](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L274-L537)

**Section sources**
- [scoring.test.js:7-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L7-L20)
- [scoring.test.js:22-61](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L22-L61)
- [scoring.test.js:63-102](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L63-L102)
- [scoring.test.js:104-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L104-L158)
- [scoring.test.js:160-236](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L160-L236)
- [scoring.test.js:238-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L238-L313)

### Payment Verification and Integrity Tests
Tests validate:
- Config parsing and defaults.
- Log matching and multi-leg transactions.
- Settlement verification: payer provenance, reverted/unmined transactions, minimum amount, confirmations, RPC errors, malformed hashes, timestamp attribution.
- Decay and attestations: age-weighted volume and success ratios; pulled payments carry `success: null`, excluded from both sides of the ratio.
- Self-payment detection and case-insensitive address matching.
- Payer diversity: per-payer caps preserve ratios and distinct counts.
- Web of trust: HARD standing scaling and propagation scoring; ring bootstrap blocked.
- Clock determinism: recency and decay depend on explicit `now`; two operators agree when given the same chain clock.
- Intake path consistency: attested and scanned paths attribute split payments identically.

```mermaid
flowchart TD
Input(["verifyPayment(txHash, payTo)"]) --> ValidateTx["Validate txHash format"]
ValidateTx --> FetchReceipt["Fetch receipt"]
FetchReceipt --> CheckStatus{"status == 1?"}
CheckStatus --> |No| ErrorReverted["Throw 'reverted'"]
CheckStatus --> |Yes| Confirmations["Check confirmations >= minConfirmations"]
Confirmations --> MatchTransfer["Match Transfer logs to asset/payTo"]
MatchTransfer --> SumLegs["Sum legs by sender"]
SumLegs --> MinAmount{"amount >= minAmount?"}
MinAmount --> |No| ErrorBelowMin["Throw 'below_minimum'"]
MinAmount --> |Yes| BlockTimestamp["Read block timestamp"]
BlockTimestamp --> TimestampValid{"timestamp finite?"}
TimestampValid --> |No| ErrorRpcTs["Throw 'rpc_error' timestamp unavailable"]
TimestampValid --> |Yes| ReturnVerified["Return verified payment with settledAt, legs, payer"]
```

**Diagram sources**
- [payments.js:142-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L271)

**Section sources**
- [payments.test.js:64-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L64-L92)
- [payments.test.js:89-118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L96-L125)
- [payments.test.js:113-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L120-L191)
- [payments.test.js:186-210](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L193-L217)
- [payments.test.js:218-295](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L225-L302)
- [payments.test.js:299-322](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L331-L354)
- [payments.test.js:324-396](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L356-L428)
- [payments.test.js:400-476](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L432-L508)
- [payments.test.js:478-517](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L510-L549)
- [payments.test.js:529-581](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L561-L613)
- [payments.test.js:583-609](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L615-L641)
- [payments.test.js:611-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L643-L699)

### Metrics Collection Tests
Tests ensure:
- Counters increment by default or specified amount; unknown names are ignored.
- Gauges set values; unknown names are ignored.
- Prometheus exposition includes HELP/TYPE comments, metric families grouped, and all declared metrics rendered.
- Evidence cache stats are conditionally included.
- Every metric name used in source files is declared and exported; no silent no-ops.

```mermaid
flowchart TD
Inc["metrics.inc(name, amount)"] --> Registry["In-memory counters/gauges"]
Set["metrics.set(name, value)"] --> Registry
ToProm["metrics.toPrometheusText(extra)"] --> Render["Render HELP/TYPE families"]
Registry --> Render
Extra["extra.evidenceCache"] --> Render
Render --> Output["Prometheus text output"]
```

**Diagram sources**
- [metrics.js:83-114](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L98-L129)
- [metrics.js:110-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L125-L347)

**Section sources**
- [metrics.test.js:9-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L9-L30)
- [metrics.test.js:32-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L32-L54)
- [metrics.test.js:56-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L56-L72)
- [metrics.test.js:74-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L74-L111)
- [metrics.test.js:113-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L113-L147)
- [metrics.test.js:149-207](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L149-L207)
- [metrics.test.js:209-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L209-L241)
- [metrics.test.js:243-256](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L243-L256)
- [metrics.test.js:258-301](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L258-L301)

### Epoch Policy and Concurrency Tests
Tests validate:
- Proposal lifecycle: propose, skip during challenge window, finalize-then-propose after window.
- Timer interval validation: rejects NaN, Infinity, too short, too long, and below minimum.
- Checker mode: never finalize or overwrite a disputed score; small skew tolerated; offsetting factor errors still diverge.
- Divergence comparison: reports differing factors and totals; incomparable factors fail closed.
- Chunked mapping: preserves order, respects concurrency limits, handles empty lists, rejects invalid sizes, propagates mapper errors.
- Clock skew: a chain clock far ahead of or behind the host's is refused and the reason says which; a timestamp that is not a number is refused rather than compared.
- Stale scoring: after a success the limit is two epoch intervals from it, and a process that has never finished an epoch is given two intervals from its start.

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Propose : "no pending"
Propose --> Pending : "proposal created"
Pending --> Skip : "challenge window open"
Skip --> Skip : "still within window"
Skip --> FinalizeThenPropose : "window elapsed"
FinalizeThenPropose --> Pending : "new proposal"
Pending --> Finalize : "checker agrees and window elapsed"
Pending --> Diverged : "checker disagrees"
Diverged --> Pending : "committee action"
```

**Diagram sources**
- [epoch-policy.js:16-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L21)
- [epoch-policy.js:140-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L140-L158)

**Section sources**
- [epoch-policy.test.js:12-73](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.test.js#L12-L73)
- [epoch-policy.test.js:75-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.test.js#L75-L130)
- [epoch-policy.test.js:139-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.test.js#L139-L243)
- [epoch-policy.test.js:259-316](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.test.js#L259-L316)

### Payment Scan (ADR 0003) Tests
Tests validate:
- Decoding Transfer logs and ignoring non-Transfers.
- Crediting payments to registered agents with `success: null`.
- Grouping multi-leg transactions per sender and summing amounts.
- Refusals: self-payment, operator self-payment, below minimum, already credited; all reasons named.
- Safe head and checkpoint logic: avoids reorg stranding, never commits past unresolved blocks, and holds the checkpoint after a failed canary so the range is scanned again.
- Canary verification: proves query mechanism works even when scans return nothing.
- Pacing: waits between calls except first/last; scales across recipient batches; default pace derived from measured limiter behavior.

```mermaid
flowchart TD
Logs["Batch getLogs(recipients, blocks)"] --> Decode["decodeTransfer()"]
Decode --> Plan["planCredits(decoded, opts)"]
Plan --> Credits["credits[]"]
Plan --> Skipped["skipped[] with reason"]
Credits --> Store["Store credits"]
Skipped --> Audit["Audit skipped reasons"]
Store --> Checkpoint["checkpointAfter(unresolved, from, to)"]
Checkpoint --> NextRange["Advance range safely"]
```

**Diagram sources**
- [payment-scan.js:141-233](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L152-L255)
- [payment-scan.js:317-341](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L339-L371)
- [payment-scan.js:354-374](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L384-L404)

**Section sources**
- [payment-scan.test.js:39-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L39-L57)
- [payment-scan.test.js:63-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L88-L148)
- [payment-scan.test.js:129-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L154-L193)
- [payment-scan.test.js:174-211](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L199-L236)
- [payment-scan.test.js:217-252](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L242-L285)
- [payment-scan.test.js:258-278](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L291-L327)
- [payment-scan.test.js:284-361](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L333-L410)
- [payment-scan.test.js:377-421](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L426-L470)

## Dependency Analysis
The oracle modules have clear dependencies:
- Adversarial tests depend on payments and scoring to run the production pipeline.
- Scoring depends on payments for measured factors and propagation.
- Payment scan shares Transfer topic constants and decoding patterns with payments.
- Metrics is independent but consumed by other modules; tests statically scan usage.
- Epoch policy is pure and tested independently; mapChunked supports epoch concurrency.

```mermaid
graph LR
ADV["adversarial.test.js"] --> PAY["payments.js"]
ADV --> SCR["scoring.js"]
SCR --> PAY
PS["payment-scan.js"] --> PAY
MET["metrics.js"] --> |exposed| ALL["All modules"]
EP["epoch-policy.js"] --> |pure| EPTEST["epoch-policy.test.js"]
```

**Diagram sources**
- [adversarial.test.js:31-35](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L31-L35)
- [scoring.js:128-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L157)
- [payments.js:510-532](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L551-L574)
- [payment-scan.js:376-392](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L406-L422)
- [metrics.js:321-331](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [epoch-policy.js:188-192](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L228-L232)

**Section sources**
- [adversarial.test.js:31-35](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L31-L35)
- [scoring.js:128-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L157)
- [payments.js:510-532](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L551-L574)
- [payment-scan.js:376-392](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L406-L422)
- [metrics.js:321-331](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [epoch-policy.js:188-192](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L228-L232)

## Performance Considerations
Recommended strategies aligned with the test suite:

- Epoch processing:
  - Use `mapChunked` to bound concurrency and preserve order; test peak in-flight operations and rejection of invalid chunk sizes.
  - Validate epoch intervals with `epochIntervalError` to avoid continuous loops due to misconfigured timers.
  - Measure propose/finalize attempt rates and throttling via metrics counters.

- Score computation:
  - Ensure deterministic scoring by passing chain-derived `now`; tests assert identical outputs across hosts.
  - Validate decay curves and recency sensitivity; measure impact of half-life settings on score stability.

- API response times:
  - Track HTTP requests and badge cache hit ratios; monitor evidence cache hits/misses/evictions/bytes.
  - Separate upstream RPC errors from internal errors using dedicated counters.

- Load testing:
  - Simulate wash rings and high-frequency attestations; assert caps hold under volume.
  - Stress payment scan with large recipient sets and block ranges; verify pacing and batch sizing.
  - Exercise checker mode with many agents; ensure divergence detection remains fast and accurate.

- Monitoring coverage:
  - Run static scans to ensure every `metrics.inc`/`metrics.set` name is declared and exposed.
  - Validate Prometheus exposition structure: HELP/TYPE present, families contiguous, samples typed.
## Troubleshooting Guide
Common issues and diagnostics:

- Payment verification failures:
  - Malformed tx hash: rejected before RPC calls.
  - Not found/reverted: transaction not mined or failed.
  - Unconfirmed: below minimum confirmations.
  - Below minimum: amount less than configured threshold.
  - RPC errors: provider down or unreadable block timestamp; never fall back to current time.

- Score divergence:
  - Incomparable factors or NaN tolerance cause “diverged” verdict; fail closed to prevent silent agreement.
  - Offset factor errors still trigger divergence even if totals match.

- Metrics silence:
  - Unknown metric names are ignored; static tests catch undeclared names and missing exposition.
  - Families must be contiguous; TYPE declarations must precede samples.

- Epoch loop runaway:
  - Invalid EPOCH_HOURS parses to NaN or exceeds timer limit; validator rejects these cases explicitly.

- A test that fails only under load:
  - "a rate-limited receipt lookup does not undo a transaction that was mined" in `chain-safety.test.js` failed in 15 to 20 percent of runs when eight copies of the suite ran at once, and passes alone every time. If it is the only red test, run it again before looking for a cause.

- Payment scan empty results:
  - Canary verifies query mechanism; if canary fails, report “failed” instead of “passed”.
  - Checkpoints do not advance past unresolved blocks; next scan retries safely.

**Section sources**
- [payments.test.js:113-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L120-L191)
- [payments.test.js:583-609](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L615-L641)
- [epoch-policy.test.js:176-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.test.js#L176-L243)
- [metrics.test.js:149-207](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L149-L207)
- [payment-scan.test.js:323-361](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L372-L410)

## Conclusion
The oracle test suite rigorously validates scoring economics, payment integrity, metrics observability, epoch scheduling, and decentralized operation. Adversarial tests pin economic ceilings against wash rings and sybil bootstrap. Payment tests ensure provenance, decay, diversity, and outcome semantics. Metrics tests guarantee complete and parseable exposition. Epoch policy tests protect against timer traps and unsafe finalization. Payment scan tests provide robust, paced, and verifiable chain indexing. Together, they support production-grade reliability, decentralization, and security.
## Appendices

### Example Test Scenarios and Edge Cases
- Scoring edge cases:
  - New agent with no activity receives only community points.
  - Total never exceeds 100; external score clamped to 0–25.
  - Slashed-like scenario with high flags yields zero community contribution.
  - Tenure requires active span; idle old agents score zero.

- Payment validation failures:
  - Split payments summed per sender; largest contributor names attester identity.
  - Timestamps come from block timestamps; NaN timestamps refused.
  - Pull scanner credits with `success: null`; outcomes remain push-only.

- Data integrity checks:
  - Both intake paths attribute multi-sender payments identically.
  - Distinct payers counted correctly; case-insensitive matching.
  - Propagation uses HARD standing only; farmed counterparties grant nothing.

**Section sources**
- [scoring.test.js:104-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L104-L158)
- [scoring.test.js:160-236](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.test.js#L160-L236)
- [payments.test.js:186-210](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L193-L217)
- [payments.test.js:529-581](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L561-L613)
- [payments.test.js:611-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L643-L699)

### Environment Setup and Production Mimicry
- Use Arc testnet deployment addresses and USDC gas for realistic conditions.
- Enable payment verification and scanning in test environments to mirror production scoring behavior.
- Configure epoch intervals and divergence tolerances within validated ranges.
- Run full suites offline where possible; use mock providers for RPC-dependent tests.
- Validate decentralization by running primary and checker modes with separate hosts and RPC providers.

**Section sources**
- [README.md:41-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L66-L100)
- [README.md:509-517](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L563-L573)
- [epoch-policy.test.js:75-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.test.js#L75-L130)
- [payment-scan.test.js:217-252](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.test.js#L242-L285)
