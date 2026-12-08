# Oracle Score Computation

<cite>
**Referenced Files in This Document**
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
- [response-cache.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [jobs.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js)
- [watcher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js)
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
This document explains the oracle’s score computation engine: how epochs are scheduled, how reputation is computed and batched, how determinism and state are enforced, how primary and checker operators interact, and how divergence detection, challenge handling, metrics, caching, and error handling work together. It also summarizes the API surface used for attestation, evidence retrieval, job reading, health, and administrative functions.

The system is designed so that two independent operators scoring the same agent from the same on-chain evidence produce identical scores. Deterministic time sources, pure scoring functions, chunked RPC access, durable state, and explicit divergence reporting form the core guarantees.

## Project Structure
The oracle implementation lives under `oracle/`. The most relevant files for score computation are:

- `index.js` — HTTP server entry point, epoch scheduler, payment scanning, operator mode control, and orchestration of chain reads, scoring, and proposals/finalizations.
- `scoring.js` — Pure reputation factors and total score computation.
- `epoch-policy.js` — Epoch scheduling validation, action decisions, checker decision logic, the deadline of a pending proposal (`finalizableAtOf`), and concurrency helpers.
- `store.js` — Durable state for attestations, flags, links, payment events, divergences, and scan checkpoints.
- `response-cache.js` — Byte-bounded LRU cache for serialized responses such as evidence proofs.
- `metrics.js` — Prometheus-style counters and gauges for monitoring.
- `jobs.js` — ERC-8183 job registry reader that converts escrow verdicts into evidence compatible with the existing scoring pipeline.
- `watcher.js` — External process that polls a checker’s divergence records and alerts before challenge windows close.

```mermaid
graph TB
Client["Client / Auditor"] --> HTTP["HTTP Server<br/>index.js"]
HTTP --> Chain["Chain Layer<br/>chain.js (external)"]
HTTP --> Store["Durable State<br/>store.js"]
HTTP --> Scoring["Score Engine<br/>scoring.js"]
HTTP --> Policy["Epoch Policy<br/>epoch-policy.js"]
HTTP --> Cache["Response Cache<br/>response-cache.js"]
HTTP --> Metrics["Metrics<br/>metrics.js"]
HTTP --> Jobs["ERC-8183 Jobs<br/>jobs.js"]
Watcher["Divergence Watcher<br/>watcher.js"] --> HTTP
```

**Diagram sources**
- [index.js:1-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L2302)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
- [response-cache.js:1-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L127)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [jobs.js:1-388](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L1-L389)
- [watcher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js)

**Section sources**
- [index.js:1-332](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L332)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [store.js:1-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1-L204)
- [response-cache.js:1-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L127)
- [metrics.js:1-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L183)
- [jobs.js:1-140](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L1-L140)
- [watcher.js:1-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L1-L75)

## Core Components
- Epoch scheduler and runner: validates interval, guards against overlapping runs, imports payer-signed outcomes from the other operators, scans payments, batches agent reads, computes scores, proposes or finalizes on-chain, and tracks outcomes.
- Deterministic scoring engine: pure functions for fee, success, age, external, community, and propagation factors; total score is the sum of clamped factor values.
- Operator policy: decides whether to propose, finalize-then-propose, skip, or diverge based on pending proposals, challenge window, chain clock, and tolerance.
- Durable store: persists attestations, flags, links, payment events, divergences, and scan checkpoints with atomic writes and decay-aware pruning.
- Response cache: byte-bounded LRU cache keyed by revision token for expensive evidence responses.
- Metrics: Prometheus-style exposition for epoch, proposal, finalization, payment scan, checker, and cache performance.
- Job reader: optional ERC-8183 escrow evidence converted into the same evidence shape used by payments.
- Divergence watcher: read-only polling service that escalates actionable disputes before challenge windows expire.

**Section sources**
- [index.js:1053-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L2302)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [store.js:29-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L29-L265)
- [response-cache.js:35-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L124)
- [metrics.js:8-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L183)
- [jobs.js:143-316](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L143-L316)
- [watcher.js:49-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L49-L148)

## Architecture Overview
The oracle runs an HTTP server that exposes endpoints for attestation, evidence, jobs, health, metrics, and administrative operations. Internally it coordinates:

1. Configuration and startup checks for RPC, private key, addresses, epoch interval, checker mode, divergence tolerance, and optional fee registry.
2. Chain initialization and optional external identity/reputation feeds.
3. Loading of persistent state for attestations, flags, links, payment events, divergences, and scan checkpoints.
4. Scheduled epoch execution that:
   - Scans verified payments across a block range.
   - Reads the registered agents that have bonded (ADR 0013) and their on-chain status concurrently in chunks.
   - Applies bond and slash filters.
   - Computes deterministic scores using chain time.
   - Proposes or finalizes according to policy.
   - In checker mode, compares its own score with the pending proposal and records divergence when needed.
5. Caching of expensive evidence responses.
6. Exposure of Prometheus metrics.

```mermaid
sequenceDiagram
participant Scheduler as "Epoch Scheduler"
participant Index as "index.js"
participant Chain as "Chain Layer"
participant Store as "store.js"
participant Scoring as "scoring.js"
participant Policy as "epoch-policy.js"
participant Contract as "SigvaraReputation"
Scheduler->>Index : Trigger runEpoch()
Index->>Store : Load persistent state
Index->>Chain : getRegisteredAgents()
Index->>Index : runPaymentScan(agents)
Index->>Chain : mapChunked(agent reads)
Index->>Policy : decideAction(...) or decideCheckerAction(...)
alt Propose path
Index->>Scoring : computeScore({now=chainNow})
Index->>Contract : proposeReputation(...), or proposeIfEmpty(...) in checker mode
Contract-->>Index : tx result
else Finalize path
Index->>Contract : finalizeReputation(didHash)
Contract-->>Index : tx result
end
Index->>Store : persistState()
```

**Diagram sources**
- [index.js:1053-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L2302)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [store.js:687-732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L687-L732)

## Detailed Component Analysis

### Epoch Processing Pipeline
The epoch pipeline enforces safe timing, idempotent behavior, and bounded RPC pressure:

- Interval validation prevents misconfiguration from running epochs continuously.
- A global guard prevents overlapping epoch runs.
- Before anything is read for scoring or signed, the epoch checks which chain the RPC serves (against `EXPECTED_CHAIN_ID` when set, and against the chain the state file was saved on), warns about transactions from the oracle wallet still pending from an earlier epoch, and compares the chain's latest block time with the host clock. A gap past `MAX_CLOCK_SKEW_SECONDS` (600 by default) means one of the two is wrong, and no epoch runs. A failed check aborts that epoch, which is counted, and the next tick tries again.
- Payment scanning runs before scoring so the epoch reflects chain state rather than per-operator HTTP delivery.
- Phase one performs concurrent reads in chunks sized in calls, 1.5 seconds apart, to avoid RPC bursts.
- Phase two applies sequential write guards while batching guard reads.
- Slashed agents are pruned; uncovered agents are skipped when fee gating is active.
- Scores are computed using chain time, not host time.
- Proposals and finalizations are tracked with metrics and robust error handling.

```mermaid
flowchart TD
Start(["Epoch start"]) --> ValidateInterval["Validate EPOCH_HOURS"]
ValidateInterval --> GuardOverlap{"Already running?"}
GuardOverlap --> |Yes| Skip["Skip trigger"]
GuardOverlap --> |No| PreFlight["Check chain id and clock skew"]
PreFlight --> ScanPayments["runPaymentScan(agents)"]
ScanPayments --> ReadAgents["mapChunked(agentInfo, pendingScore, covered)"]
ReadAgents --> FilterAgents["Filter slashed/uncovered/errors"]
FilterAgents --> GuardBatch["Guard chunk: fresh info + bonded"]
GuardBatch --> Decide{"Primary or Checker?"}
Decide --> |Primary| PrimaryFlow["decideAction -> propose/finalize/skip"]
Decide --> |Checker| CheckerFlow["decideCheckerAction -> compare/diverge/finalize/skip"]
PrimaryFlow --> Compute["computeScore(now=chainNow)"]
CheckerFlow --> Compute
Compute --> Persist["persistState()"]
Persist --> End(["Epoch end"])
```

**Diagram sources**
- [index.js:1053-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L2302)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)

**Section sources**
- [index.js:1053-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L2302)
- [epoch-policy.js:57-69](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L57-L69)

### Deterministic Computation Requirements
Determinism is central to multi-operator agreement:

- Time source: scoring uses chain timestamp converted to milliseconds, not `Date.now()`.
- Pure scoring: all six factors are pure functions over inputs.
- Evidence roots: payment events are committed via Merkle roots, in a fixed order that does not depend on when each was credited ([architecture.md:97-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L97-L100)); divergences record each side’s evidence root.
- Payer standings: each is read at the block of the day's snapshot, the start of the UTC day of the score's time, and kept until the snapshot moves, so a checker auditing a proposal made the same day reads what its primary read ([index.js:714-756](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L714-L756)). A throttled or dropped read of a payer's standing is retried; one that still fails skips the agent for that epoch instead of reading as no standing, which would lower the proposal and make an honest checker record a divergence.
- External factor: read once per snapshot, from the same payers and to the same limits on both operators, so they read the same rows. A checker reads it at the snapshot of the proposal's own block, so with the ERC-8004 feed configured the primary leaves a linked agent for the next epoch when the UTC day of its scoring clock is not the UTC day of the latest block's time plus the time a proposal may take to land (four `TX_WAIT_SECONDS` and a minute, five minutes by default). It logs `its external factor's snapshot changes before a proposal could land; proposing next epoch` ([index.js:206-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L206-L208), [index.js:2053-2063](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2053-L2063)). A registry read the node cannot answer skips the agent in the same way ([external.js:20-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L20-L24), [external.js:195-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L195-L208), [index.js:874-891](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L874-L891)).
- Checker audit reconstruction: when auditing a pending proposal, the checker recomputes at the proposal’s recorded time, over the evidence as it stood then, so comparisons reflect what the primary should have computed. It weighs the flags it holds at that time too, not at its own clock, so a flag that passed a step of its decay in between does not move `communityScore` ([index.js:2163-2176](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2163-L2176)). It keeps the payments settled by `proposedAt`, and reads an outcome a payer signed after that as unreported when that is what makes the root match the one the proposal committed to (`evidence-as-of.js`). It reads only the fixed order, which every proposal commits to ([evidence-as-of.js:42](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L42-L42), [index.js:449-463](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L449-L463)). With a payment chain `on`, it also tries each whole-minute cut-off in the half hour before the proposal ([evidence-as-of.js:32-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L32-L40), [payment-chains.js:342-351](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L342-L351)).
- Payment chains: off by default, and a chain in `shadow`, the default mode, changes no score ([payment-chains.js:43-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L43-L45), [payment-chains.js:306-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L306-L312)). A payment from a chain that is `on` enters a score once older than that chain's delay, with its amount converted into the scored chain's fee units for the arithmetic only ([payment-chains.js:387-420](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L387-L420), [payment-chains.js:422-436](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L422-L436)).

```mermaid
flowchart TD
Input["Agent data + payment events"] --> Now["now = chain.timestamp * 1000"]
Now --> Factors["feeScore, successScore, ageScore,<br/>externalScore, communityScore, propagationScore"]
Factors --> Clamp["Clamp factors to contract caps"]
Clamp --> Sum["total = sum(clamped factors)"]
Sum --> Output["Deterministic score object"]
```

**Diagram sources**
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [index.js:2006-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2006-L2075)

**Section sources**
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [index.js:484-837](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L484-L837)
- [index.js:2084-2178](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2084-L2178)

### Batch Processing of Reputation Calculations
Batching avoids both RPC bursts and sequential round trips:

- `mapChunked` limits concurrent mapper calls while preserving input order, and its `paceMs` argument is a wait between chunks only.
- Phase one reads agent info, pending score, and coverage in parallel per chunk. `chunkForReads` sizes a chunk in calls so it fits one JSON-RPC batch of at most 20, the limit the providers in `chain.js` and `external.js` keep to (`MAX_BATCH_CALLS`, `batchMaxCount`): 10 agents at two reads each, or 6 at three with fee gating active. The epoch waits `READ_PACE_MS`, 1.5 seconds, between chunks ([epoch-policy.js:366-379](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L366-L379), [read-retry.js:8-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/read-retry.js#L8-L12)).
- Phase two batches guard reads per chunk, waiting `READ_PACE_MS` before every chunk since its first follows phase one, but processes writes sequentially due to nonce sharing. An agent whose first reads or guard reads the node refused through every retry is read once more, at least `REREAD_PAUSE_MS` (10 seconds) later, before anything is written for it; refused again, it waits for the next epoch ([index.js:1823-1831](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1823-L1831), [index.js:1878-1889](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1878-L1889)).
- Payer score lookups are deduplicated and read 10 at a time, 1.5 seconds apart (`PAYER_READ_CHUNK`, `PAYER_READ_PACE_MS`), each group awaited together to exploit ethers batching ([index.js:786-792](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L786-L792), [index.js:818-835](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L818-L835)).

```mermaid
flowchart TD
Agents["Registered agents"] --> Chunk["Split into chunks"]
Chunk --> ParallelReads["Promise.all(agentInfo, pendingScore, covered)"]
ParallelReads --> Collect["Collect agentInfos in order"]
Collect --> GuardBatch["Batch bonded/guard reads"]
GuardBatch --> SequentialWrites["Sequential propose/finalize per agent"]
```

**Diagram sources**
- [epoch-policy.js:311-324](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L311-L324)
- [index.js:1777-1908](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1777-L1908)
- [index.js:1908-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1908-L2075)

**Section sources**
- [epoch-policy.js:295-324](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L295-L324)
- [index.js:1777-1908](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1777-L1908)

### Multi-Operator Architecture: Primary and Checker
- Primary operator proposes new scores and finalizes after the challenge window.
- Checker operator audits pending proposals independently, and finalizes an agreed score or proposes into an empty slot only once the primary is `CHECKER_GRACE_MINUTES` late ([epoch-policy.js:148-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L148-L228)).
- On main, a pending proposal whose proposer has lost its authority cannot be finalized. The primary replaces it with a fresh proposal, and a checker treats it as an empty slot once a dry run of `proposeIfEmpty` shows the contract would accept it (counted as `proposalsStranded`).
- Divergence detection compares totals and per-factor deltas against a configured tolerance.
- Divergences are persisted with evidence roots and diagnostic metadata.
- The watcher monitors checker divergence records and alerts before challenge windows close.

```mermaid
classDiagram
class Primary {
+proposeReputation()
+finalizeScore()
+decideAction(pending, window, now)
}
class Checker {
+proposeIfEmpty()
+comparePendingProposal()
+decideCheckerAction(pending, own, window, now, tolerance)
+recordDivergence()
}
class Policy {
+scoreDivergence(pendingData, own)
+DEFAULT_DIVERGENCE_TOLERANCE
}
class Store {
+recordDivergence()
+getDivergences()
+pruneDivergences()
}
Primary --> Policy : "uses"
Checker --> Policy : "uses"
Checker --> Store : "writes"
```

**Diagram sources**
- [epoch-policy.js:16-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L228)
- [store.js:1492-1542](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1492-L1542)
- [index.js:2084-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2084-L2302)

**Section sources**
- [epoch-policy.js:139-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L139-L228)
- [store.js:1492-1542](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1492-L1542)
- [index.js:2084-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2084-L2302)
- [watcher.js:1-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L1-L148)

### Challenge Handling and Divergence Detection
- Divergence detection reports both total difference and per-factor deltas.
- Tolerance validation prevents silent agreement or meaningless disagreement.
- Checker re-measures at the proposal’s recorded time, over the evidence as it stood then, to isolate evidence differences from clock drift and from payments that settled after the proposal.
- Divergences include evidence roots and event counts to diagnose why operators disagree, and whether the checker's evidence as of the proposal matched the proposal's root (`evidenceMatchesProposal`, `ownEvidenceRootAtProposal`). A match with different scores is an arithmetic disagreement, the serious kind.
- The watcher escalates actionable disputes and issues final warnings as windows close.

```mermaid
flowchart TD
Pending["Pending proposal"] --> Audit["Recompute at proposedAt"]
Audit --> Compare["scoreDivergence(pending, own)"]
Compare --> Tolerance{"Within tolerance?"}
Tolerance --> |No| Record["recordDivergence(evidence)"]
Tolerance --> |Yes| FinalizeOrSkip{"Window passed by the grace?"}
FinalizeOrSkip --> |Yes| Finalize["finalizeScore()"]
FinalizeOrSkip --> |No| Skip["skip, or defer to the primary"]
```

**Diagram sources**
- [epoch-policy.js:71-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L71-L228)
- [index.js:2142-2251](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2142-L2251)
- [store.js:1492-1542](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1492-L1542)

**Section sources**
- [epoch-policy.js:71-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L71-L228)
- [index.js:2142-2251](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2142-L2251)
- [watcher.js:208-276](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L208-L276)

### State Management and Checkpointing
- Attestations, flags, links, cooldowns, payment events, used-payment transaction keys, divergences, and scan checkpoints are persisted.
- Flags are stored as timestamps and decayed using the same curve as payments.
- Payment events and the arrays that hold them are frozen. A credit, a later outcome or a prune replaces the array, which supports revision-based cache invalidation and lets `merkle.js` cache leaves and roots by identity.
- Atomic file writes use temp file, fsync, and rename to prevent partial state. The file is written in pieces of about 1 MB rather than as one string, and the file it replaces is kept as `<state>.bak`.
- A state file that cannot be read falls back to the `.bak` (reported as `stateSource: backup` on `/health`), and if neither is usable the process stops instead of starting empty. The file records its chain id and a schema version, and one from another chain or from a newer build is refused.
- Scan checkpoints ensure restarts resume without replaying entire chains.

```mermaid
flowchart TD
Event["Attestation / Flag / Payment / Divergence"] --> Memory["In-memory Map/Set"]
Memory --> Persist["persist(): JSON + fsync + rename"]
Persist --> File["oracle-state.json"]
File --> Load["load(): migrate legacy flags, validate events"]
Load --> Memory
```

**Diagram sources**
- [store.js:29-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L29-L265)
- [store.js:547-584](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L547-L584)
- [store.js:687-732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L687-L732)

**Section sources**
- [store.js:29-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L29-L265)
- [store.js:547-584](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L547-L584)
- [store.js:687-732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L687-L732)

### Metrics Collection, Monitoring, and Alerting
- Counters track epochs, proposals, finalizations, fee charges, attestations, payment verification, payment scans, checker comparisons, throttling, and cache hits.
- Gauges expose uptime, last successful epoch timestamp, and active agents.
- Evidence cache statistics can be included in exposition.
- The watcher provides operational alerting for checker outages and actionable divergences.

```mermaid
graph TB
Index["index.js"] --> Metrics["metrics.inc()/set()"]
Metrics --> Prometheus["toPrometheusText()"]
Prometheus --> Export["/metrics exposition"]
Watcher["watcher.js"] --> Webhook["Webhook alerts"]
```

**Diagram sources**
- [metrics.js:8-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L183)
- [metrics.js:173-493](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L493)
- [watcher.js:119-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L119-L148)

**Section sources**
- [metrics.js:8-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L183)
- [metrics.js:173-493](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L493)
- [watcher.js:119-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L119-L148)

### Performance Optimization and Caching Strategies
- Chunked RPC reads limit burst pressure and leverage provider batching. A log read a node refuses for its size is asked for in halves (`log-spans.js`).
- Payer score lookups are deduplicated and awaited concurrently, 10 at a time and 1.5 seconds apart.
- Evidence response cache is byte-bounded LRU with revision invalidation.
- Payment event arrays are frozen to preserve revision identity.
- Merkle leaves are built by hand rather than through the ABI coder and cached against each frozen event, and roots against each frozen array, so an agent whose evidence has not changed reuses its root (5,000 events took 1,450 ms before and 480 ms with the hand-built encoding, and a cache hit is a lookup).
- Flag and payment event pruning removes low-weight history safely.

```mermaid
flowchart TD
Request["Evidence request"] --> Key["Key + revision"]
Key --> Cache["response-cache.get(key, revision, build)"]
Cache --> |Hit| Return["Return cached body"]
Cache --> |Miss| Build["Build proof + serialize"]
Build --> Size{"Size <= maxBytes?"}
Size --> |Yes| Store["Store in LRU"]
Size --> |No| ServeOnly["Serve without storing"]
Store --> Return
ServeOnly --> Return
```

**Diagram sources**
- [response-cache.js:35-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L124)
- [index.js:1777-1908](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1777-L1908)
- [index.js:794-837](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L794-L837)
- [store.js:903-1477](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L903-L1477)

**Section sources**
- [response-cache.js:35-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L124)
- [index.js:1777-1908](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1777-L1908)
- [index.js:794-837](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L794-L837)
- [store.js:903-1477](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L903-L1477)

### Error Handling
- Epoch failures are caught and logged without killing the process; the next tick retries.
- Payment scan failures do not abort scoring; checkpointing ensures resumption. A scan whose canary fails does not advance its checkpoint, so the range is scanned again at the next epoch.
- Proposal and finalization errors distinguish rate limiting, slot taken, and real failures.
- State persistence failures are exposed through health and last-persist tracking.
- A node that cannot answer for the ERC-8004 registry is thrown rather than read as a score of 0, and the agent is skipped for the epoch. Only a real revert counts as the registry refusing ([external.js:195-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L195-L208)).
- Watcher webhook delivery failures are logged without stopping the polling loop. Its alerts and logs carry the node's own words with any URL removed, and do not repeat what a checker sent instead of JSON ([watcher.js:82-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L82-L85), [watcher.js:107-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L107-L117)).

**Section sources**
- [index.js:1104-1125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1104-L1125)
- [index.js:1614-1619](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1614-L1619)
- [index.js:1950-1998](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1950-L1998)
- [index.js:2288-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2288-L2302)
- [store.js:589-732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L589-L732)
- [watcher.js:137-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L137-L148)

### API Endpoints Summary
The following endpoints are referenced by the codebase. Exact route definitions live in the HTTP layer; this section summarizes behavior derived from the implementation.

- `/attest` — Accepts attestation payloads; enforces cooldown and payment verification. A verified payment is credited for any caller sending `success: true`, but an outcome is stored only for a caller holding an oracle token or when the request carries the payer's signed outcome (`payerOutcome`, which needs no token), and anything other than `success: true` or a `payerOutcome` needs a token.
- `/flag` — Raises flags against agents (token required); `/flag/resolve` clears them, and flags decay on a half-life.
- `/evidence/:didHash` — Returns Merkle evidence and proofs for an agent; served from response cache when revision matches. The body is built a slice at a time, an agent with no payments is not cached, and `?offset=&limit=` (a limit of 1 to 1,000) serves one page ([index.js:4134-4153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4134-L4153)).
- `/outcomes`: Lists the payer-signed outcomes this oracle has taken, oldest first, for other operators to import; 404 unless `PAYER_OUTCOMES` and `PAYER_OUTCOMES_PUBLISH` are on.
- `/jobs` — Reads ERC-8183 job logs and returns assembled job evidence when configured.
- `/health` — Reports configuration readiness, state writability, and basic service status. It answers 503 when the state path is not writable, when the last state save failed, or when two epoch intervals pass with no successful epoch (counted from process start until the first one succeeds).
- `/metrics` — Exposes Prometheus-style counters and gauges.
- `/divergence` — Returns recent divergences recorded by checker mode.
- `/score/:didHash` — Retrieves computed score information; answers `502` with `code: "rpc_error"` when the node cannot answer for the chain or the ERC-8004 registry, and `503` with `code: "standings_pending"` and a `Retry-After` header while payers' standings it needs have not been read ([index.js:4421-4426](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4421-L4426)).
- Token-gated endpoints: `POST /epoch`, `/flag`, `/flag/resolve` and `/link`, plus `/attest` for an outcome the payer did not sign. Each credential is a named bearer token: `ORACLE_ADMIN_TOKEN`, which is never restricted, or an `ORACLE_TOKEN_<NAME>`, which `ORACLE_SCOPES_<NAME>` can limit to the scopes `attest`, `flag`, `link` and `epoch`, and `ORACLE_AGENTS_<NAME>` to the agents it lists.

Operational notes:
- Reads and writes are limited to 60 requests per caller per minute, in a separate bucket for each kind of route, and writes are metered before they are authorised.
- A request target that is not already a canonical path gets `400 bad request target`, and a handler that throws costs one request rather than the process.
- Credentials are parsed at startup, and a non-loopback bind with none configured refuses to start.
- Health and metrics are essential for monitoring liveness, state persistence, and performance.

**Section sources**
- [index.js:1-332](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L332)
- [metrics.js:173-493](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L493)
- [response-cache.js:35-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L124)
- [jobs.js:322-388](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L322-L389)
- [store.js:1568-1593](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1568-L1593)

## Dependency Analysis
The oracle’s internal dependencies emphasize separation of concerns:

- `index.js` orchestrates chain I/O, scoring, policy, store, cache, metrics, and optional job reading.
- `scoring.js` has no I/O and depends only on pure math.
- `epoch-policy.js` contains pure decision functions and concurrency helpers.
- `store.js` encapsulates persistence, decay, and deduplication.
- `response-cache.js` is a generic LRU cache with revision semantics.
- `metrics.js` is a lightweight counter/gauge module.
- `jobs.js` is optional and decoupled behind configuration.
- `watcher.js` is external to the oracle process and communicates over HTTP.

```mermaid
graph LR
Index["index.js"] --> Scoring["scoring.js"]
Index --> Policy["epoch-policy.js"]
Index --> Store["store.js"]
Index --> Cache["response-cache.js"]
Index --> Metrics["metrics.js"]
Index --> Jobs["jobs.js"]
Watcher["watcher.js"] --> Index
```

**Diagram sources**
- [index.js:1-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L50)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
- [response-cache.js:1-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L127)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [jobs.js:1-388](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L1-L389)
- [watcher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js)

**Section sources**
- [index.js:1-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L50)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
- [response-cache.js:1-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L127)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [jobs.js:1-388](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L1-L389)
- [watcher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js)

## Performance Considerations
- Use chunked RPC reads to avoid provider rate limits and reduce burst pressure.
- Prefer concurrent awaits within a single tick to benefit from provider batching.
- Deduplicate payer score lookups and clear caches per epoch.
- Keep evidence responses small enough to fit in the response cache budget; large responses are served but not cached.
- Prune old flags and payment events to bound state growth.
- Monitor metrics for propose/finalize throttling, payment scan canary failures, and evidence cache hit ratios.
## Troubleshooting Guide
Common operational issues and diagnostics:

- Epoch never advances: check `EPOCH_HOURS`, RPC connectivity, and `epochsStarted` vs `epochsFailed`. An epoch aborts, and is counted as failed, when the RPC serves a different chain from `EXPECTED_CHAIN_ID` or from the state file's, or when the chain clock and the host clock differ by more than `MAX_CLOCK_SKEW_SECONDS`.
- Payments not reflected: verify payment scan configuration, asset setting, and `paymentScanCanaryFailures`; inspect `paymentsPulled`.
- Divergences reported: review per-factor deltas, evidence roots, `evidenceMatchesProposal`, and `compareWith` URL; confirm both operators have the same payment evidence and the same payer-signed outcomes (`node scripts/check-live.mjs outcomes`).
- State not persisting: `/health` shows `storeWritable` and `statePersisted`, and the log says where the state file is and what went wrong writing it. Check disk space.
- High RPC errors: monitor `scoreRpcErrors`, `paymentRpcErrors`, and throttle counters; consider provider upgrades or backoff tuning.
- Checker silence: watcher will alert if the checker is unreachable or silent beyond `maxSilenceMs`.

**Section sources**
- [index.js:1053-2302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L2302)
- [metrics.js:8-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L183)
- [store.js:589-732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L589-L732)
- [watcher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js)

## Conclusion
The oracle’s score computation engine combines deterministic scoring, careful epoch scheduling, chunked RPC access, durable state, and explicit divergence reporting to support a secure multi-operator architecture. Primary operators propose and finalize scores, while checker operators independently audit and alert on disagreements. Metrics and the watcher provide operational visibility, and caching strategies keep expensive evidence responses efficient. Proper configuration of epoch intervals, divergence tolerance, payment verification, and state persistence is essential for reliable operation.
