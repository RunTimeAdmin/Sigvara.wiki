# Performance Optimization

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js)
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
This document provides advanced performance optimization guidance for Sigvara across its smart contracts, oracle service, monitoring, and operational workflows. It focuses on:
- Gas optimization techniques for upgradeable contracts, including storage layout, function call patterns, and proposal/finalization flows.
- Oracle service tuning, including caching, database-like persistence, concurrent RPC handling, and epoch scheduling.
- Monitoring and metrics collection to detect bottlenecks, regressions, and capacity limits.
- Profiling, benchmarking, and load testing strategies grounded in the repository’s existing test suites and runtime behavior.
- Scalability considerations for high-throughput scenarios, memory management, and resource allocation across distributed components.

The guidance is derived from the current codebase and deployment model, which uses UUPS upgradeable proxies, an optimistic reputation update flow, a bonded oracle operator with a checker mode, and Prometheus-style in-memory metrics.

## Project Structure
At a high level, Sigvara consists of:
- On-chain registry and reputation contracts under `src/`.
- An off-chain Node.js oracle service under `oracle/` that computes scores, scans chain events, proposes and finalizes updates, and exposes HTTP endpoints.
- A TypeScript SDK under `packages/sdk/` used by consumers and operators.
- Foundry-based contract tests and JavaScript tests for the oracle.
- Documentation describing protocol architecture, token policy, and deployment status.

```mermaid
graph TB
subgraph "On-chain"
ID["SigvaraIdentity<br/>agent registry"]
REP["SigvaraReputation<br/>score anchor"]
STK["SigvaraStaking<br/>bond + slash"]
ORB["SigvaraOracleBond<br/>operator bond"]
end
subgraph "Off-chain"
ORC["Oracle Service<br/>epoch loop, scoring, RPC"]
MET["Metrics Exporter<br/>Prometheus text"]
SDK["SDK Consumers<br/>threshold checks"]
end
ORC --> REP
ORC --> ID
ORC --> MET
SDK --> REP
STK --> REP
ORB --> REP
```

**Diagram sources**
- [README.md:70-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L70-L121)
- [architecture.md:10-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L10-L40)

**Section sources**
- [README.md:70-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L70-L121)
- [architecture.md:10-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L10-L40)

## Core Components
The performance-critical components are:
- `SigvaraIdentity`: agent identity, operator index, status transitions, and transfer mechanics.
- `SigvaraReputation`: optimistic score proposals, challenge windows, maturity, evidence roots, and threshold reads.
- Oracle service: epoch orchestration, payment scanning, concurrent RPC batching, caching, and metrics.

Key performance characteristics visible in the code:
- Contracts use UUPS upgradeable proxies and append-only storage layout changes to avoid rewrites during upgrades.
- Reputation updates are optimistic: propose, challenge window, then finalize.
- The oracle batches independent reads, chunks large workloads, and separates read-heavy phases from write-heavy phases.
- Metrics are in-process counters exposed as Prometheus text.

**Section sources**
- [SigvaraIdentity.sol:30-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L30-L105)
- [SigvaraReputation.sol:79-199](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L79-L199)
- [index.js:237-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L237-L264)
- [metrics.js:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L1-L76)

## Architecture Overview
Sigvara’s trust layer sits above ERC-8004 identity and feedback. The oracle consumes signals such as payment-backed attestations, watchdog flags, external feedback, and counterparty standing, then proposes normalized scores. Slashing can zero a score, and consumers gate actions on `meetsThreshold`.

```mermaid
sequenceDiagram
participant Source as "Signal Sources"
participant Oracle as "Oracle Service"
participant Identity as "SigvaraIdentity"
participant Reputation as "SigvaraReputation"
participant Staking as "SigvaraStaking"
participant Consumer as "Consumer / SDK"
Source->>Oracle : Attestations, flags, payments
Oracle->>Identity : Read agent info
Oracle->>Oracle : Compute factors and Merkle root
Oracle->>Reputation : proposeReputation()
Reputation-->>Oracle : ScoreProposed event
Note over Reputation : Challenge window open
Consumer->>Reputation : meetsThreshold()
alt Committee rejects
Staking->>Reputation : rejectReputation()
else Window elapses
Oracle->>Reputation : finalizeReputation()
Reputation-->>Consumer : Live score
end
Staking->>Reputation : zeroReputation() on slash
```

**Diagram sources**
- [README.md:325-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L325-L364)
- [SigvaraReputation.sol:317-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L450)

**Section sources**
- [README.md:70-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L70-L121)
- [README.md:325-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L325-L364)
- [architecture.md:42-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L42-L90)

## Detailed Component Analysis

### Smart Contract Gas Optimization

#### Storage Layout and Upgrade Safety
- Both `SigvaraIdentity` and `SigvaraReputation` use OpenZeppelin UUPS upgradeable proxies.
- New state variables are appended after existing ones so upgrades do not shift base slots. This avoids expensive storage migration and keeps proxy compatibility predictable.
- In `SigvaraIdentity`, fields like `slashSuspended`, `stakeView`, `pendingOperator`, `operatorChangedAt`, `operatorTransferCount`, and `operatorAgentIndex` are appended deliberately.
- In `SigvaraReputation`, fields like `identityRegistry`, `maturityRatePerDay`, `maturedScore`, `maturedAt`, `operatorBond`, and `evidenceRoots` are appended.

Optimization implications:
- Append-only layout reduces upgrade risk and keeps gas costs stable across versions.
- Avoid inserting new mappings before live mappings; otherwise, slot shifts can silently change semantics or break access control.

**Section sources**
- [SigvaraIdentity.sol:79-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L79-L121)
- [SigvaraReputation.sol:159-199](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L159-L199)

#### Function Call Patterns and Gas-Saving Guards
- `SigvaraReputation.proposeIfEmpty` prevents overwriting a pending proposal. This is important for the checker operator because overwriting would restart the challenge window and destroy divergence evidence.
- `finalizeReputation` performs permissionless finalization after the challenge window, reducing dependency on any single party’s liveness.
- `getTotalScore` does read-time maturity extrapolation rather than storing matured values per block, saving storage writes while still exposing spendable scores.

Gas-saving patterns:
- Early guards skip expensive computation when a proposal is already pending or an agent is slashed/unbonded.
- View functions compute totals without extra storage writes.
- Evidence verification uses Merkle proofs instead of full data inclusion.

**Section sources**
- [SigvaraReputation.sol:333-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L333-L386)
- [SigvaraReputation.sol:388-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L388-L431)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L583-L627)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L636-L644)

#### Operator Index Optimization in Identity
- `SigvaraIdentity` maintains an operator-to-agents list and a position map to support constant-time removal via swap-and-pop.
- This avoids linear scans on the transfer path, preventing self-inflicted DoS where an operator registers many agents and blocks their own transfers due to gas exhaustion.

Optimization implications:
- Transfer operations become more predictable and less likely to hit block gas limits.
- Paging helpers exist for callers who cannot afford unbounded lists.

**Section sources**
- [SigvaraIdentity.sol:106-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L106-L121)
- [SigvaraIdentity.sol:458-504](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L458-L504)
- [SigvaraIdentity.sol:556-597](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L556-L597)

#### Upgradeable Contract Efficiency
- Initialization methods are versioned (`initializeV2`, `initializeV3`, `initializeV4`) so live proxies consume only the needed upgrade logic.
- Fail-closed wiring ensures missing configuration (e.g., identity registry, stake view) causes safe reverts rather than silent misconfiguration.
- Admin setters allow post-deployment wiring without requiring full redeployments.

Operational performance benefits:
- Upgrades are targeted and auditable.
- Misconfiguration is caught early.
- Governance can tune parameters like maturity rate and challenge window without changing implementation code.

**Section sources**
- [SigvaraReputation.sol:270-311](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L270-L311)
- [SigvaraReputation.sol:475-490](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L475-L490)
- [SigvaraIdentity.sol:186-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L186-L205)

### Oracle Service Performance Tuning

#### Epoch Orchestration and Concurrency
- The oracle runs epochs with a guard against overlapping executions to prevent nonce collisions from shared wallet usage.
- Phase 1 performs stateless reads concurrently but in chunks to avoid overwhelming RPC providers.
- Phase 2 handles writes sequentially because they share the oracle wallet nonce, but it batches guard reads ahead in chunks to reduce round trips.

Tuning recommendations:
- Keep chunk sizes aligned with provider batch limits and rate limits.
- Monitor `epochsStarted`, `epochsSucceeded`, and `epochsFailed` to detect epoch stalls.
- Ensure the checker’s epoch interval is comfortably shorter than half the challenge window.

**Section sources**
- [index.js:237-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L237-L264)
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L511-L547)
- [index.js:570-626](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L570-L626)

#### Payment Scanning and Decoupled Evidence Intake
- The oracle can scan chain `Transfer` logs for registered agent addresses, crediting payments even if no attestation was submitted.
- A canary check validates that the scan query itself works when no payments are found, distinguishing “no activity” from “broken query.”
- Checkpoints ensure partial scans resume safely without losing unresolved blocks.

Tuning recommendations:
- Enable payment scanning when evidence consistency between operators matters.
- Watch `paymentScans`, `paymentsPulled`, `paymentScanErrors`, and `paymentScanCanaryFailures`.
- Tune `chunkSize`, `paceMs`, and confirmation depth based on RPC provider capabilities.

**Section sources**
- [index.js:266-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L266-L450)

#### Caching Strategies
- Payer standing cache avoids repeated RPC calls for the same counterparty within an epoch.
- Response caching is available through `response-cache.js`, and badge metrics expose cache hits versus RPC errors.
- Evidence responses can be cached to reduce recomputation and RPC pressure.

Tuning recommendations:
- Use payer standing cache for propagation calculations.
- Monitor badge cache hit ratio; falling ratios indicate increased RPC load.
- Size evidence cache according to expected evidence request volume and memory constraints.

**Section sources**
- [index.js:201-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L201-L235)
- [metrics.js:32-37](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L32-L37)

#### Database-like Persistence and State Management
- The oracle persists attestations, flags, links, scan state, payment events, cooldowns, and divergences through `store.js`.
- State is loaded at startup and persisted after successful operations, ensuring resilience across restarts.

Tuning recommendations:
- Mount persistent volumes for state durability.
- Prune expired cooldowns and old divergences to bound memory growth.
- Back up state files alongside chain indices to enable recovery.

**Section sources**
- [index.js:124-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L124-L159)

#### Concurrent Processing Patterns
- Independent RPC reads are issued concurrently using `Promise.all`, but grouped into chunks to respect provider limits.
- Payer score lookups deduplicate addresses and batch misses together.
- Guard reads for multiple candidates are batched to minimize sequential latency.

Tuning recommendations:
- Profile RPC latency and adjust chunk sizes.
- Use separate RPC providers for primary, checker, and watcher roles to reduce contention.
- Track `httpRequests`, `rateLimitHits`, and provider-specific throttling metrics.

**Section sources**
- [index.js:217-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L217-L235)
- [index.js:582-596](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L582-L596)

### Monitoring and Metrics Collection

#### Built-in Metrics
The oracle exports Prometheus-style metrics covering:
- Epoch lifecycle: started, succeeded, failed.
- Proposal and finalization attempts and outcomes.
- Fee charges and errors.
- Attestation acceptance and rejection reasons.
- Payment verification and RPC errors.
- Checker comparisons: diverged vs agreed.
- Badge requests, cache hits, and RPC errors.
- ERC-8183 job reads and errors.
- Payment scan counts, pulled payments, errors, canary failures, and refused credits.
- Provider throttling and rate limit hits.
- HTTP request volume.
- Process uptime, last successful epoch timestamp, and active agents.

Operational guidance:
- Alert on `epochsFailed`, `paymentScanErrors`, `paymentScanCanaryFailures`, and rising `proposeThrottled`/`finalizeThrottled`.
- Track `checkerDivergences` to detect scoring disagreements.
- Monitor badge cache hit ratio to detect cache inefficiency.
- Use `activeAgents` gauge to understand workload scaling.

**Section sources**
- [metrics.js:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L1-L76)
- [metrics.js:110-314](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L110-L314)

#### Bottleneck Identification
Common bottlenecks visible in the code:
- RPC rate limiting during bulk reads or writes.
- Long epoch durations caused by sequential waits.
- Evidence cache misses increasing RPC load.
- Payment scan queries failing or being pruned by provider node history policies.
- Large operator agent lists causing paging overhead.

Detection strategies:
- Compare `epochsStarted` vs `epochsSucceeded` over time.
- Correlate `rateLimitHits` with proposal/finalization success rates.
- Inspect `paymentScanRefused` for state inconsistencies.
- Review `badgeCacheHits` vs `badgeRequests` for cache effectiveness.

**Section sources**
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L511-L547)
- [index.js:419-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L419-L450)
- [metrics.js:32-37](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L32-L37)

### Profiling, Benchmarking, and Load Testing

#### Existing Test Coverage
- Contract tests include unit, fuzz, E2E, upgrade, and invariant suites.
- Oracle tests cover adversarial scenarios, badges, chain interactions, epoch policy, external feeds, HTTP helpers, jobs, merkle proofs, metrics, payments, payments scanning, scoring, store behavior, and policy watchers.
- SDK tests cover agent, challenge, DID, gate, keys, stake, verifier, and integration paths.

Benchmarking guidance:
- Use Foundry fuzz profiles to stress edge cases and gas-sensitive paths.
- Run oracle tests to validate scoring determinism and error handling.
- Use integration tests to exercise full lifecycle: registration, staking, reputation proposal/finalization, slashing, and dispute resolution.

Load testing guidance:
- Simulate high-throughput attestation ingestion and payment scanning.
- Generate many operator-agent relationships to test paging and index removal.
- Stress RPC providers with controlled bursts to validate chunking and backoff behavior.

**Section sources**
- [README.md:486-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L486-L557)

### Scalability Considerations

#### High-Throughput Scoring
- Chunked concurrent reads prevent RPC saturation.
- Sequential writes protect nonce ordering while minimizing redundant checks.
- Checker mode adds auditability without competing for the same proposal slot.

Recommendations:
- Scale horizontally by running independent operators with separate RPC providers.
- Tune `PHASE_ONE_CHUNK` and `GUARD_CHUNK` based on provider throughput.
- Ensure the checker epoch cadence is faster than the challenge window.

**Section sources**
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L511-L547)
- [index.js:570-626](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L570-L626)
- [architecture.md:92-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L92-L125)

#### Memory Management
- In-memory caches for payer standings and response data must be sized appropriately.
- Persistent state should be pruned periodically to avoid unbounded growth.
- Evidence cache size and byte usage are exposed via metrics.

Recommendations:
- Monitor evidence cache entries and bytes.
- Implement eviction policies for stale evidence and divergences.
- Separate process memory for heavy computations from long-lived state stores.

**Section sources**
- [index.js:201-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L201-L235)
- [metrics.js:296-311](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L296-L311)

#### Resource Allocation Across Distributed Components
- Primary oracle, checker, and watcher run on separate hosts and RPC providers.
- The watcher observes disagreement without holding keys, reducing risk exposure.
- Separation ensures one failure does not silence both auditing and alerting.

Recommendations:
- Deploy each role on isolated infrastructure.
- Use distinct RPC providers to avoid shared rate limits.
- Monitor divergence exposure and escalation paths.

**Section sources**
- [architecture.md:92-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L92-L125)

## Dependency Analysis

```mermaid
graph LR
ID["SigvaraIdentity.sol"] --> STK["SigvaraStaking.sol"]
REP["SigvaraReputation.sol"] --> ID
REP --> ORB["SigvaraOracleBond.sol"]
ORC["oracle/index.js"] --> CHAIN["chain.js"]
ORC --> EXTERNAL["external.js"]
ORC --> PAYMENTS["payments.js"]
ORC --> SCORING["scoring.js"]
ORC --> STORE["store.js"]
ORC --> METRICS["metrics.js"]
```

**Diagram sources**
- [SigvaraIdentity.sol:10-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L10-L18)
- [SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L12-L20)
- [index.js:5-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L5-L21)

**Section sources**
- [SigvaraIdentity.sol:10-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L10-L18)
- [SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L12-L20)
- [index.js:5-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L5-L21)

## Performance Considerations

### Gas Optimization Techniques
- Prefer view functions for reads to avoid transaction costs.
- Batch independent reads and chunk large workloads.
- Use Merkle proofs for evidence verification instead of full data inclusion.
- Maintain append-only storage layouts for upgrade safety.
- Avoid unbounded loops in hot paths; provide paging APIs.

### Oracle Service Tuning
- Use chain clock for deterministic scoring and decay calculations.
- Deduplicate and batch RPC calls.
- Cache frequently accessed data within epochs.
- Separate read and write phases to reduce contention.
- Monitor and tune chunk sizes, pacing, and confirmation depths.

### Monitoring and Regression Detection
- Track epoch success rates and proposal/finalization outcomes.
- Alert on provider throttling and rate limit hits.
- Watch checker divergence counts and badge cache hit ratios.
- Validate payment scan canary results to detect broken queries.

### Profiling and Benchmarking
- Run Foundry fuzz and invariant tests to find gas and logic regressions.
- Use oracle tests to validate scoring determinism and error handling.
- Simulate high-throughput scenarios to validate concurrency and caching.

### Scalability and Resource Allocation
- Scale operators horizontally with independent RPC providers.
- Bound memory usage with cache eviction and state pruning.
- Isolate roles to prevent shared failure modes.
## Troubleshooting Guide

### Common Oracle Issues
- Epoch skipped due to overlapping execution: check `epochRunning` guard and nonce collisions.
- RPC throttling: monitor `proposeThrottled`, `finalizeThrottled`, and `rateLimitHits`; adjust pacing and chunk sizes.
- Payment scan query broken: watch `paymentScanCanaryFailures`; verify provider node history retention.
- Divergence between operators: inspect `checkerDivergences` and compare evidence roots.

**Section sources**
- [index.js:237-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L237-L264)
- [index.js:419-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L419-L450)
- [index.js:688-767](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L688-L767)
- [metrics.js:55-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L55-L76)

### Contract-Level Issues
- Missing identity registry or stake view: initialization must complete before proposals or status changes.
- Agent slashed or unbonded: proposals revert; ensure agent is Active and bonded.
- Pending proposal race: use `proposeIfEmpty` for checker mode to avoid overwriting.

**Section sources**
- [SigvaraIdentity.sol:186-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L186-L205)
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L511-L528)
- [SigvaraReputation.sol:333-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L333-L386)

## Conclusion
Sigvara’s performance hinges on careful gas-aware contract design, deterministic and concurrent oracle processing, robust caching, and comprehensive metrics. By maintaining append-only storage layouts, batching RPC calls, enforcing optimistic proposal flows, and monitoring key counters, operators can optimize throughput, reduce latency, and detect regressions early. For high-throughput deployments, horizontal scaling, isolated roles, and bounded memory usage are essential. The existing test suites and metrics provide a strong foundation for profiling, benchmarking, and load testing across all layers.
## Appendices

### Key Configuration and Environment Variables
- Oracle environment variables include RPC URL, private key, identity and reputation addresses, epoch interval, host/port, log chunk size, admin tokens, fee registry address, external RPC and registry addresses, checker mode, divergence tolerance, and primary evidence URL.
- Payment scanning configuration includes asset, confirmations, chunk size, pace, and from block.

**Section sources**
- [index.js:40-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L40-L72)
- [index.js:266-368](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L266-L368)
