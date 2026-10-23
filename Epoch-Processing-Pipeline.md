# Epoch Processing Pipeline

<cite>
**Referenced Files in This Document**
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [chain.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [payment-scan.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
- [merkle.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [jobs.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js)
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

## Introduction
This document explains the oracle’s epoch processing pipeline that transforms raw payment-backed attestations into normalized reputation scores. It covers:
- Two-phase processing: stateless reads followed by sequential writes with nonce management.
- Payment scanning that backfills historical settlement data and maintains chain synchronization.
- Challenge window coordination between primary and checker operators.
- Divergence detection when operators compute different scores for the same agent.
- ERC-8183 job registry integration as a read-only evidence source.
- Performance optimizations including chunked processing, concurrent RPC calls, and caching.
- Error handling, retry logic, and recovery procedures for failed epochs.

## Project Structure
The oracle is implemented as a Node.js service with clear separation of concerns:
- Orchestrator and HTTP API: `index.js`
- Epoch decision logic: `epoch-policy.js`
- Chain interaction and retries: `chain.js`
- Scoring model: `scoring.js`
- Payment verification and decay math: `payments.js`
- Pull-based payment scanner: `payment-scan.js`
- Persistent state and divergence records: `store.js`
- Merkle evidence commitment: `merkle.js`
- External ERC-8004 feedback: `external.js`
- ERC-8183 job registry reader: `jobs.js`
- Response cache for expensive evidence responses: `response-cache.js`

```mermaid
graph TB
Index["index.js<br/>HTTP API + epoch orchestrator"] --> Policy["epoch-policy.js<br/>decideAction / decideCheckerAction"]
Index --> Chain["chain.js<br/>RPC wrapper, retries, proposals"]
Index --> Payments["payments.js<br/>verification, decay, web-of-trust"]
Index --> Scan["payment-scan.js<br/>pull Transfer logs"]
Index --> Store["store.js<br/>attestations, flags, events, divergences"]
Index --> Merkle["merkle.js<br/>evidence roots and proofs"]
Index --> External["external.js<br/>ERC-8004 feedback"]
Index --> Jobs["jobs.js<br/>ERC-8183 jobs (read-only)"]
Index --> Cache["response-cache.js<br/>LRU evidence cache"]
```

**Diagram sources**
- [index.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L60)
- [epoch-policy.js:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L1-L21)
- [chain.js:1-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1-L186)
- [scoring.js:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L1-L8)
- [payments.js:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L1-L27)
- [payment-scan.js:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L1-L40)
- [store.js:1-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1-L11)
- [merkle.js:1-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L16)
- [external.js:1-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L16)
- [jobs.js:1-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L1-L33)
- [response-cache.js:1-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L34)

**Section sources**
- [index.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L60)

## Core Components
- Epoch orchestrator (`index.js`)
  - Loads configuration, initializes chain and external modules, runs periodic epochs, exposes HTTP endpoints for attestations, evidence, divergence, jobs, badges, and scoring previews.
  - Coordinates payment scanning before scoring to ensure both operators converge on the same evidence set.
- Epoch policy (`epoch-policy.js`)
  - Pure functions for deciding whether to propose, finalize, skip, or flag divergence.
  - Validates epoch interval and divergence tolerance to prevent misconfiguration from silently breaking checks.
- Chain layer (`chain.js`)
  - Wraps RPC calls with exponential backoff and transient error detection.
  - Manages proposal finalization, pending score inspection, fee gating, and operator standing.
- Scoring model (`scoring.js`)
  - Computes six factors: fee, success, age, external, community, propagation.
  - Uses chain clock to ensure deterministic results across operators.
- Payment system (`payments.js`)
  - Verifies ERC-20 transfers, applies decay, diversification, self-payment checks, and web-of-trust multipliers.
  - Produces measured fee volume and activity windows used by scoring.
- Payment scanner (`payment-scan.js`)
  - Pulls Transfer logs over block ranges, plans credits, and persists checkpoints.
  - Includes canary validation to prove query correctness when no payments are found.
- State store (`store.js`)
  - Persists attestations, flags, links, payment events, used transactions, and divergence records.
  - Provides pruning and cooldown mechanisms.
- Evidence commitment (`merkle.js`)
  - Builds Merkle trees over payment events and generates proofs for auditors.
- External feedback (`external.js`)
  - Reads ERC-8004 feedback, normalizes recognized tags, and caps external score by matured total.
- Job registry (`jobs.js`)
  - Observes ERC-8183 escrow lifecycle events and converts them to evidence-compatible records without feeding scores directly.
- Response cache (`response-cache.js`)
  - Byte-bounded LRU cache keyed by revision token to avoid recomputing expensive evidence payloads.

**Section sources**
- [index.js:36-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L71-L190)
- [epoch-policy.js:16-51](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L51)
- [chain.js:49-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L165-L186)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [payments.js:44-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L46-L103)
- [payment-scan.js:83-114](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L83-L117)
- [store.js:20-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L22-L82)
- [merkle.js:18-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L18-L50)
- [external.js:18-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L18-L29)
- [jobs.js:53-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L53-L76)
- [response-cache.js:35-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L43)

## Architecture Overview
The epoch pipeline follows a two-phase design:
- Phase 1: Stateless reads
  - Fetch registered agents and their info concurrently in chunks.
  - Read pending scores and fee coverage.
  - Run payment scan to backfill historical settlements.
- Phase 2: Sequential writes
  - Guard reads per chunk to validate current status and bonding.
  - Decide action based on challenge window and mode (primary vs checker).
  - Charge epoch fees (primary only), compute scores, commit evidence root, and propose or finalize.

```mermaid
sequenceDiagram
participant Timer as "Epoch Timer"
participant Index as "index.js"
participant Chain as "chain.js"
participant Scan as "payment-scan.js"
participant Store as "store.js"
participant Policy as "epoch-policy.js"
participant Contract as "SigvaraReputation"
Timer->>Index : trigger runEpoch()
Index->>Chain : getRegisteredAgents()
Index->>Scan : runPaymentScan(agents)
Scan->>Chain : provider.getLogs(...)
Scan->>Store : creditPayment(...)
Index->>Chain : getChallengeWindow(), getLatestBlockTimestamp()
Index->>Policy : decideAction(pending, window, now)
alt Primary proposes
Index->>Contract : proposeReputation(scores, evidenceRoot)
else Checker agrees and window elapsed
Index->>Contract : finalizeReputation(didHash)
end
```

**Diagram sources**
- [index.js:244-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L389-L409)
- [index.js:452-509](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L598-L679)
- [index.js:536-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L703-L714)
- [index.js:582-648](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L749-L824)
- [index.js:842-874](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1033-L1092)
- [payment-scan.js:354-374](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L384-L404)
- [store.js:372-418](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L589-L641)
- [epoch-policy.js:16-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L21)
- [chain.js:411-424](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L702-L714)

**Section sources**
- [index.js:244-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L389-L409)
- [index.js:452-509](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L598-L679)
- [index.js:536-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L703-L714)
- [index.js:582-648](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L749-L824)
- [index.js:842-874](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1033-L1092)

## Detailed Component Analysis

### Two-Phase Epoch Processing and Nonce Management
- Concurrency control
  - Phase 1 uses chunked concurrency to avoid RPC bursts while preserving input order.
  - Phase 2 enforces sequential writes because all proposals share the oracle wallet nonce; concurrent submissions would collide.
- Guard reads
  - Before each write, fresh agent info and bonding status are batched per chunk to minimize stale-state risk.
- Fee gating
  - Optional per-epoch fee charging occurs before proposing; checker mode never charges to avoid double-debiting.
- Proposal strategy
  - Primary may overwrite its own stale proposal.
  - Checker uses compare-and-swap (`proposeIfEmpty`) to avoid overwriting another party’s proposal.

```mermaid
flowchart TD
Start(["Epoch start"]) --> Phase1["Phase 1: Concurrent reads<br/>getAgentInfo, getPendingScore, isCovered"]
Phase1 --> Scan["Run payment scan<br/>backfill settlements"]
Scan --> Phase2Start["Phase 2: Sequential writes"]
Phase2Start --> Guards["Guard reads per chunk<br/>getAgentInfo, isBonded"]
Guards --> Decision{"Primary or Checker?"}
Decision --> |Primary| Charge["Charge epoch fee (if configured)"]
Charge --> Compute["Compute score + evidence root"]
Compute --> Propose["proposeReputation"]
Decision --> |Checker| Audit["Audit against proposedAt clock"]
Audit --> Compare{"Agree within tolerance?"}
Compare --> |No| RecordDivergence["Record divergence"]
Compare --> |Yes| FinalizeCheck{"Window elapsed?"}
FinalizeCheck --> |Yes| Finalize["finalizeReputation"]
FinalizeCheck --> |No| Skip["Skip"]
Propose --> End(["Epoch done"])
Finalize --> End
RecordDivergence --> End
Skip --> End
```

**Diagram sources**
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L681-L714)
- [index.js:570-648](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L737-L824)
- [index.js:830-874](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1020-L1092)
- [epoch-policy.js:16-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L21)
- [chain.js:411-424](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L702-L714)

**Section sources**
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L681-L714)
- [index.js:570-648](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L737-L824)
- [index.js:830-874](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1020-L1092)

### Payment Scanning and Chain Synchronization
- Backfilling
  - Scans ERC-20 Transfer logs for agent addresses in configurable chunks and recipient batches.
  - Plans credits using pure logic, then persists via store with deduplication keyed by transaction, recipient, and payer.
- Safety and canary
  - Stays behind chain head by minimum confirmations to avoid reorg issues.
  - Runs a canary check when no payments are credited to verify the filter shape still finds a known settlement.
- Checkpointing
  - Advances only up to the earliest unresolved block timestamp to avoid losing future credits.

```mermaid
flowchart TD
A["Start scan range [from, to]"] --> B["Batch recipients (max per call)"]
B --> C["Chunk blocks (chunkSize)"]
C --> D["provider.getLogs(asset, topics, fromBlock, toBlock)"]
D --> E["Decode Transfer logs"]
E --> F["planCredits(grouped by tx+recipient+sender)"]
F --> G{"Is already credited?"}
G --> |Yes| H["Skip"]
G --> |No| I["Credit payment if valid"]
I --> J["Persist checkpoint after unresolved-safe boundary"]
H --> K["Next chunk"]
J --> K
K --> L["Canary check if credited == 0"]
L --> M["Report metrics and summary"]
```

**Diagram sources**
- [payment-scan.js:119-133](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L122-L136)
- [payment-scan.js:174-233](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L190-L255)
- [payment-scan.js:317-341](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L339-L371)
- [payment-scan.js:354-374](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L384-L404)
- [store.js:347-418](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L564-L641)

**Section sources**
- [payment-scan.js:119-133](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L122-L136)
- [payment-scan.js:174-233](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L190-L255)
- [payment-scan.js:317-341](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L339-L371)
- [payment-scan.js:354-374](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L384-L404)
- [store.js:347-418](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L564-L641)

### Challenge Window Coordination Between Primary and Checker
- Primary behavior
  - If a proposal exists and the challenge window has elapsed, it finalizes the existing proposal and proposes a new one.
  - Otherwise, it skips until the window closes.
- Checker behavior
  - Re-reads the pending slot immediately before writing to avoid races.
  - Recomputes the expected score at the proposal’s `proposedAt` time to compare apples-to-apples.
  - Only proposes into an empty slot and finalizes when it agrees and the window has elapsed.
  - Records divergence details including factor deltas and evidence roots for auditability.

```mermaid
sequenceDiagram
participant Checker as "Checker Operator"
participant Chain as "chain.js"
participant Policy as "epoch-policy.js"
participant Contract as "SigvaraReputation"
Checker->>Chain : getPendingScore(didHash)
Chain-->>Checker : {exists, proposedAt, data, evidenceRoot}
Checker->>Policy : decideCheckerAction(pending, own, window, now, tolerance)
alt Agrees and window open
Policy-->>Checker : skip
else Agrees and window elapsed
Policy-->>Checker : finalize
Checker->>Contract : finalizeReputation(didHash)
else Disagrees beyond tolerance
Policy-->>Checker : diverged
Checker->>Chain : recordDivergence(...)
end
```

**Diagram sources**
- [index.js:688-767](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L855-L942)
- [epoch-policy.js:140-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L140-L158)
- [chain.js:469-500](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L816-L847)

**Section sources**
- [index.js:688-767](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L855-L942)
- [epoch-policy.js:140-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L140-L158)
- [chain.js:469-500](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L816-L847)

### Divergence Detection Mechanism
- Factor-level comparison
  - Compares each of the six stored factors and reports deltas where they differ.
  - Uses both total difference and maximum single-factor difference against a bounded tolerance.
- Evidence diagnostics
  - Stores each side’s Merkle evidence root and event counts so auditors can diff evidence sets.
  - Provides a named endpoint for fetching the other side’s evidence.
- Persistence and pruning
  - Divergences are persisted per agent with bounded history and age-based pruning.

```mermaid
classDiagram
class DivergenceRecord {
+number at
+number proposedAt
+number pendingTotal
+number ownTotal
+object factors
+string? ownEvidenceRoot
+string? proposedEvidenceRoot
+number? ownPaymentEvents
+number? ownDistinctPayers
+string? compareWith
}
class Store {
+recordDivergence(didHash, divergence, proposedAt, now, evidence)
+getDivergences(didHash)
+pruneDivergences(maxAgeMs, now)
}
Store --> DivergenceRecord : "persists"
```

**Diagram sources**
- [index.js:741-767](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L916-L942)
- [epoch-policy.js:74-93](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L74-L93)
- [store.js:467-499](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L722-L754)

**Section sources**
- [index.js:741-767](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L916-L942)
- [epoch-policy.js:74-93](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L74-L93)
- [store.js:467-499](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L722-L754)

### ERC-8183 Job Registry Integration
- Read-only observation
  - Decodes standardized job lifecycle events and assembles per-job records.
  - Converts terminal jobs into evidence-compatible records without feeding scores directly.
- Safety and rejection rules
  - Refuses self-paid and self-evaluated jobs; expired/refunded jobs produce no evidence.
- Configuration and visibility
  - Disabled unless a registry address is provided; health endpoint reports feed status and chain id.
  - Exposes `/jobs/<address>` for diagnostic queries with bounded scan windows.

```mermaid
flowchart TD
A["GET /jobs/<provider>"] --> B["Enabled?"]
B --> |No| C["Return 501 disabled"]
B --> |Yes| D["scanLogs(registry, topics, chunked)"]
D --> E["decodeLog -> assembleJobs"]
E --> F["toEvidence(providerAddress)"]
F --> G["Return counts, dropped reasons, evidence"]
```

**Diagram sources**
- [jobs.js:121-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L121-L137)
- [jobs.js:155-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L155-L170)
- [jobs.js:182-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L182-L253)
- [jobs.js:288-316](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L288-L316)
- [jobs.js:328-343](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L328-L343)
- [index.js:1468-1523](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1823-L1875)

**Section sources**
- [jobs.js:121-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L121-L137)
- [jobs.js:155-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L155-L170)
- [jobs.js:182-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L182-L253)
- [jobs.js:288-316](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L288-L316)
- [jobs.js:328-343](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L328-L343)
- [index.js:1468-1523](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1823-L1875)

### Scoring Model and Normalized Reputation Scores
- Factors
  - Fee score: measured volume divided by fee unit, capped.
  - Success score: decay-weighted success ratio with pseudo-observations.
  - Age score: tenure-based logarithmic curve weighted by recency.
  - External score: normalized ERC-8004 feedback, capped and limited by matured total.
  - Community score: penalty based on age-weighted flags.
  - Propagation score: inherited trust from counterparties’ hard standing.
- Determinism
  - Uses chain clock for time-dependent factors to ensure identical computation across operators.

```mermaid
flowchart TD
A["Inputs: registeredAt, attestations, flags, externalScore, measuredFeeScore, activity, propagation, now"] --> B["feeScore = min(20, volume/feeUnit)"]
A --> C["successScore = floor(success/(total+prior)*15)"]
A --> D["ageScore = log2(spanDays+1)*3 * recency"]
A --> E["externalScore = clamp(0..25)"]
A --> F["communityScore = max(0, 5 - flags*2)"]
A --> G["propagationScore = min(5, sum(hardStanding/25))"]
B --> H["total = sum(factors)"]
C --> H
D --> H
E --> H
F --> H
G --> H
```

**Diagram sources**
- [scoring.js:9-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:33-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:55-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L60)
- [scoring.js:88-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L90-L98)
- [scoring.js:98-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [scoring.js:9-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:33-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:55-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L60)
- [scoring.js:88-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L90-L98)
- [scoring.js:98-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

## Dependency Analysis
Key dependencies and relationships:
- `index.js` depends on all core modules to orchestrate the epoch and serve HTTP endpoints.
- `chain.js` depends on ethers and contract ABIs; provides retry wrappers and proposal/finalization methods.
- `payment-scan.js` depends on `chain.js` for RPC access and `store.js` for crediting and checkpointing.
- `payments.js` is pure except for config reading; used by scoring and attestation paths.
- `merkle.js` is pure hashing and proof generation used to commit evidence roots.
- `external.js` is optional and gated by environment variables.
- `jobs.js` is optional and read-only, integrated via HTTP endpoint.
- `response-cache.js` caches serialized evidence bodies keyed by revision token.

```mermaid
graph LR
Index["index.js"] --> Chain["chain.js"]
Index --> Policy["epoch-policy.js"]
Index --> Payments["payments.js"]
Index --> Scan["payment-scan.js"]
Index --> Store["store.js"]
Index --> Merkle["merkle.js"]
Index --> External["external.js"]
Index --> Jobs["jobs.js"]
Index --> Cache["response-cache.js"]
Scan --> Store
Index --> Score["scoring.js"]
```

**Diagram sources**
- [index.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L60)
- [chain.js:1-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1-L186)
- [payment-scan.js:42-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L42-L46)
- [store.js:18-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L19-L21)
- [merkle.js:18-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L18-L19)
- [external.js:18-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L18-L29)
- [jobs.js:53-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L53-L76)
- [response-cache.js:35-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L43)

**Section sources**
- [index.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L60)
- [chain.js:1-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1-L186)
- [payment-scan.js:42-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L42-L46)
- [store.js:18-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L19-L21)
- [merkle.js:18-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L18-L19)
- [external.js:18-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L18-L29)
- [jobs.js:53-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L53-L76)
- [response-cache.js:35-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L43)

## Performance Considerations
- Chunked processing
  - Phase 1 reads use `mapChunked` to cap concurrent calls and preserve order.
  - Payment scans split recipients and block ranges to avoid RPC limits.
- Concurrent RPC calls
  - Batch independent reads using `Promise.all` within chunks to reduce round trips.
  - Payer standing lookups are grouped and fetched concurrently.
- Caching strategies
  - In-memory payer score cache cleared per epoch.
  - Byte-bounded LRU response cache for evidence payloads keyed by revision token.
  - Badge cache with TTL and short TTL for unavailable states.
- RPC resilience
  - Exponential backoff for view calls and log scans.
  - Distinction between throttling and real errors to avoid resubmitting potentially mempool’d transactions.

**Section sources**
- [index.js:201-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L286-L324)
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L681-L714)
- [index.js:936-943](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1167-L1174)
- [index.js:1525-1562](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1877-L1914)
- [chain.js:90-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L210-L224)
- [chain.js:128-146](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L262-L275)
- [response-cache.js:35-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L43)

## Troubleshooting Guide
- Epoch failures
  - Aborted epochs are logged and counted; the guard prevents overlapping runs and protects against nonce collisions.
  - Payment scan failures do not abort the epoch; they are retried next cycle with checkpoint resume.
- RPC throttling and rate limits
  - Throttled proposals and finalizations are skipped and retried next epoch; metrics distinguish throttling from real errors.
  - View calls retry transient network errors with exponential backoff.
- State persistence
  - Health endpoint probes writability and last persist result; failures surface as unhealthy status.
  - State file writes are atomic (temp + rename + fsync) to avoid corruption.
- Divergence investigation
  - Use `/divergence` endpoints to inspect factor deltas, evidence roots, and recommended comparison endpoint.
  - Ensure checker epoch is shorter than half the challenge window to observe proposals.
- Payment scan canary
  - When no payments are credited, the canary verifies the filter shape; “failed” indicates a broken query, not quietness.

**Section sources**
- [index.js:244-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L389-L409)
- [index.js:477-482](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L647-L652)
- [index.js:880-899](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1098-L1130)
- [index.js:1054-1112](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1310-L1377)
- [store.js:271-299](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L480-L516)
- [index.js:1294-1346](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1639-L1692)
- [payment-scan.js:239-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L261-L329)

## Conclusion
The oracle’s epoch pipeline ensures deterministic, auditable reputation scoring through:
- Two-phase processing that separates stateless reads from sequential writes.
- Pull-based payment scanning that aligns operator evidence sets.
- Clear primary/checker roles coordinated by challenge windows.
- Robust divergence detection with actionable diagnostics.
- Optional ERC-8183 job observation for future evidence integration.
- Careful performance tuning and resilient error handling to maintain reliability under RPC constraints.
