# Performance Optimization

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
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
- [overview.md:104-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L158)
- [architecture.md:10-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L10-L42)

**Section sources**
- [overview.md:104-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L158)
- [architecture.md:10-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L10-L42)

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
- [SigvaraIdentity.sol:32-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L109)
- [SigvaraReputation.sol:78-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L78-L223)
- [index.js:1046-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1046-L1118)
- [metrics.js:1-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L136)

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
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [SigvaraReputation.sol:375-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L538)

**Section sources**
- [overview.md:104-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L158)
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [architecture.md:44-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L44-L100)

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
- On `main`, `PendingScore` gained `proposer` and `finalizableAt` at the end of its struct, and the inflow pause (`InflowGuard`) keeps its state in an ERC-7201 namespaced slot, so adding either to a live proxy shifts no existing variable.

**Section sources**
- [SigvaraIdentity.sol:81-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L81-L125)
- [SigvaraReputation.sol:182-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L182-L223)

#### Function Call Patterns and Gas-Saving Guards
- `SigvaraReputation.proposeIfEmpty` prevents overwriting a pending proposal. This is important for the checker operator because overwriting would restart the challenge window and destroy divergence evidence. On `main` it does replace a pending proposal whose proposer has lost its authority, since that one can never be finalized.
- `finalizeReputation` performs permissionless finalization after the challenge window, reducing dependency on any single party’s liveness. On `main` the end of the window is fixed when the proposal is made (`finalizableAt`, a contract-side value that the oracle reads with the rest of the pending proposal and decides from, judging a proposal that predates the field against the live window, as the contract does), and finalizing also asks whether the proposer could still make the proposal.
- `getTotalScore` does read-time maturity extrapolation rather than storing matured values per block, saving storage writes while still exposing spendable scores.

Gas-saving patterns:
- Early guards skip expensive computation when a proposal is already pending or an agent is slashed/unbonded.
- View functions compute totals without extra storage writes.
- Evidence verification uses Merkle proofs instead of full data inclusion.

**Section sources**
- [SigvaraReputation.sol:392-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L392-L454)
- [SigvaraReputation.sol:456-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L456-L518)
- [SigvaraReputation.sol:732-805](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L805)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)

#### Operator Index Optimization in Identity
- `SigvaraIdentity` maintains an operator-to-agents list and a position map to support constant-time removal via swap-and-pop.
- This avoids linear scans on the transfer path, preventing self-inflicted DoS where an operator registers many agents and blocks their own transfers due to gas exhaustion.

Optimization implications:
- Transfer operations become more predictable and less likely to hit block gas limits.
- Paging helpers exist for callers who cannot afford unbounded lists.

**Section sources**
- [SigvaraIdentity.sol:110-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L110-L125)
- [SigvaraIdentity.sol:472-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L472-L518)
- [SigvaraIdentity.sol:599-641](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L599-L641)

#### Upgradeable Contract Efficiency
- Initialization methods are versioned (`initializeV2`, `initializeV3`, `initializeV4`) so live proxies consume only the needed upgrade logic.
- Fail-closed wiring ensures missing configuration (e.g., identity registry, stake view) causes safe reverts rather than silent misconfiguration.
- Admin setters allow post-deployment wiring without requiring full redeployments. On `main` the wiring setters (`setStakeView`, `setOperatorBond`, `setSlashBeneficiary`) need `UPGRADER_ROLE`, so they go through the timelock, and the setters for the periods, the score window and the maturity rate have floors and ceilings.

Operational performance benefits:
- Upgrades are targeted and auditable.
- Misconfiguration is caught early.
- Governance can tune parameters like maturity rate and challenge window without changing implementation code.

**Section sources**
- [SigvaraReputation.sol:322-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L322-L369)
- [SigvaraReputation.sol:595-613](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L595-L613)
- [SigvaraIdentity.sol:199-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L199-L218)

### Oracle Service Performance Tuning

#### Epoch Orchestration and Concurrency
- The oracle runs epochs with a guard against overlapping executions to prevent nonce collisions from shared wallet usage.
- Phase 1 performs stateless reads concurrently but in chunks, sized in calls and 1.5 seconds apart, to avoid overwhelming RPC providers.
- Phase 2 handles writes sequentially because they share the oracle wallet nonce, but it batches guard reads ahead in chunks to reduce round trips, with the same wait before every chunk.

Tuning recommendations:
- Keep `LOG_CHUNK_SIZE` and `PAYMENT_SCAN_CHUNK` aligned with provider batch limits and rate limits; the epoch's own read chunks are constants, 10 agents at two reads each or 6 at three with fee gating active, so that each fits one batch of 20.
- Monitor `epochsStarted`, `epochsSucceeded`, and `epochsFailed` to detect epoch stalls.
- Ensure the checker’s epoch interval is comfortably shorter than half the challenge window.
- Each transaction is waited for a bounded time (`TX_WAIT_SECONDS`, then one replacement at the same nonce and twice the fee), so a dropped transaction cannot hold an epoch, and every later tick, for ever.

**Section sources**
- [index.js:1046-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1046-L1118)
- [index.js:1768-1822](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1768-L1822)
- [index.js:1854-1936](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1854-L1936)

#### Payment Scanning and Decoupled Evidence Intake
- The oracle can scan chain `Transfer` logs for the addresses of agents that have bonded, crediting payments even if no attestation was submitted. A registration that never bonds is neither read nor scanned for, so these scans grow with bonded agents, not registrations (ADR 0013).
- A canary check validates that the scan query itself works when no payments are found, distinguishing “no activity” from “broken query.” It uses the newest payment of any agent, since an old one may sit outside the blocks a pruned node still serves ([payment-scan.js:307-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L307-L310)).
- Checkpoints ensure partial scans resume safely without losing unresolved blocks.

Tuning recommendations:
- Enable payment scanning when evidence consistency between operators matters.
- Watch `paymentScans`, `paymentsPulled`, `paymentScanErrors`, and `paymentScanCanaryFailures`.
- Tune `chunkSize`, `paceMs`, and confirmation depth based on RPC provider capabilities.
- The Arc testnet endpoints limit with a bucket of about 60 requests. Measured on 3 October 2026, back-to-back `getLogs` calls were refused about 60% of the time, 250 ms between calls failed every call after the first 60, and the default 500 ms sustained 72 of 72. Do not lower `LOG_CHUNK_SIZE` to ease throttling: the limit is on request rate, so a smaller chunk means more calls. A mainnet note in `oracle/.env.mainnet.checker.example` records QuickNode refusing 16 of 60 calls at two a second.
- A log read a node refuses for its size is asked for in halves, in the link scan, the registry scan, the payment scans and the indexer ([log-spans.js:61-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/log-spans.js#L61-L70)).
- Payer standing reads go 10 at a time, 1.5 seconds apart (`PAYER_READ_CHUNK`, `PAYER_READ_PACE_MS`, [index.js:779-785](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L779-L785)). These are constants, not settings.
- Both providers (`chain.js`, `external.js`) send at most 20 calls in a JSON-RPC batch (`MAX_BATCH_CALLS`, `batchMaxCount`), where ethers would otherwise send up to 100. Arc's public RPC answered 20 and refused the rest when measured on 4 November 2026 ([read-retry.js:8-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/read-retry.js#L8-L12), [chain.js:202](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L202-L202), [external.js:128](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L128-L128)). Every provider the oracle and its services use is built by `rpc-provider.js`: each request has a 30 second deadline, ethers does not retry it, and the network is fixed, so `eth_chainId` is not asked beside every wave of reads ([rpc-provider.js:9-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/rpc-provider.js#L9-L29)). The epoch's two read steps size their chunks in calls with `chunkForReads` and wait `READ_PACE_MS`, 1.5 seconds, between chunks. The guard step waits before every chunk, since its first follows phase 1 ([epoch-policy.js:366-379](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L366-L379), [index.js:1786-1822](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1786-L1822), [index.js:1864-1882](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1864-L1882)). These are constants too. Both testnet operators have run this since 5 November 2026 ([operations-runbook.md:24-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L24-L25)). Since 16 November 2026 an agent whose reads the node refused through every retry is read once more, at least `REREAD_PAUSE_MS` (10 seconds) later, before anything is written for it ([epoch-policy.js:381-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L381-L386)).

**Section sources**
- [index.js:1120-1364](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1120-L1364)

#### Caching Strategies
- Payer standings are read at the block of the day's snapshot, the start of the UTC day of the score's time, and kept until the snapshot moves, so a counterparty is read once a day rather than every epoch, and a read already in flight is shared ([index.js:707-749](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L707-L749)).
- Response caching is available through `response-cache.js`, and badge metrics expose cache hits versus RPC errors.
- Evidence responses can be cached to reduce recomputation and RPC pressure.
- Stored payment events are frozen, and `merkle.js` caches each leaf and each agent's root by identity. An epoch in which an agent's evidence has not changed reuses its root instead of hashing every payment again.

Tuning recommendations:
- Use payer standing cache for propagation calculations.
- Monitor badge cache hit ratio; falling ratios indicate increased RPC load.
- The evidence response cache is fixed at 32 MiB and the badge cache at 500 entries for 60 seconds; watch memory against the container limit.

**Section sources**
- [index.js:707-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L707-L830)
- [metrics.js:54-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L54-L59)

#### Database-like Persistence and State Management
- The oracle persists attestations, flags, links, scan state, payment events, cooldowns, and divergences through `store.js`.
- State is loaded at startup and persisted after successful operations, ensuring resilience across restarts. The file is read back a piece at a time from its bytes (`parseJsonBuffer`), so a load peaks at the parsed state plus one piece rather than about twice the file ([state-serialize.js:110-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/state-serialize.js#L110-L120)), and `/attest` writes that arrive within 100 ms of each other share one save ([index.js:2561-2580](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2561-L2580)).
- The file is written in pieces of about 1 MB rather than as one string, and the file each save replaces is kept as `<state>.bak`. Measured on Node 20, the peak memory of one save fell from 449 MB to 189 MB with 100,000 payments and from 700 MB to 280 MB with 200,000; save time is unchanged at 100,000 payments and 12 to 26 percent lower beyond that.

Tuning recommendations:
- Mount persistent volumes for state durability.
- Size the container for the peak of a save, not the size of the file (the mainnet compose file limits it to 768 MB, and node's heap to 640 MB).
- Prune expired cooldowns and old divergences to bound memory growth.
- Back up state files alongside chain indices to enable recovery.

**Section sources**
- [index.js:329-389](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L329-L389)

#### Concurrent Processing Patterns
- Independent RPC reads are issued concurrently using `Promise.all`, but grouped into chunks to respect provider limits.
- Payer score lookups deduplicate addresses and batch misses together.
- Guard reads for multiple candidates are batched to minimize sequential latency.

Tuning recommendations:
- Profile RPC latency and adjust `LOG_CHUNK_SIZE`, `PAYMENT_SCAN_CHUNK` and the scan pace.
- Use separate RPC providers for primary, checker, and watcher roles to reduce contention.
- Track `httpRequests`, `rateLimitHits`, and provider-specific throttling metrics.

**Section sources**
- [index.js:796-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L796-L830)
- [index.js:1869-1895](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1869-L1895)

### Monitoring and Metrics Collection

#### Built-in Metrics
The oracle exports Prometheus-style metrics covering:
- Epoch lifecycle: started, succeeded, failed.
- Proposal and finalization attempts and outcomes.
- Fee charges (taken, skipped, already paid) and errors.
- Attestation acceptance and rejection reasons.
- Payment verification and RPC errors.
- Checker comparisons: diverged vs agreed.
- Badge requests, cache hits, and RPC errors.
- ERC-8183 job reads and errors.
- Payment scan counts, pulled payments, errors, canary failures, and refused credits.
- Provider throttling and rate limit hits.
- Transactions refused for their fee, or sent and never seen mined.
- HTTP request volume.
- Process uptime, last successful epoch timestamp, and active agents.

Operational guidance:
- Alert on `epochsFailed`, `paymentScanErrors`, `paymentScanCanaryFailures`, `txCapped`, `txUnconfirmed`, and rising `proposeThrottled`/`finalizeThrottled`.
- Track `checkerDivergences` to detect scoring disagreements.
- Monitor badge cache hit ratio to detect cache inefficiency.
- Use `activeAgents` gauge to understand workload scaling.

**Section sources**
- [metrics.js:1-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L136)
- [metrics.js:170-485](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L170-L485)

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
- [index.js:1768-1822](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1768-L1822)
- [index.js:1323-1364](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1323-L1364)
- [metrics.js:54-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L54-L59)

### Profiling, Benchmarking, and Load Testing

#### Existing Test Coverage
- Contract tests include unit, fuzz, E2E, upgrade, deploy-script, handover, and invariant suites (843 tests as of 29 November 2026).
- Oracle tests (1681 as of 29 November 2026) cover adversarial scenarios, badges, the JSON-RPC batch limit and the epoch's read pace, chain interactions and chain safety (fee caps, transaction replacement, wrong chain), epoch policy, external feeds, the ERC-8004 reviewer filter and links made on chain, the ERC-8004 publisher and its signer, HTTP helpers, jobs, merkle proofs, metrics, payments, payments scanning, scoring, startup settings and the signing key, store behavior and the streamed state file, policy watchers, and end-to-end runs of the real `index.js` and `watcher.js` against a stubbed chain.
- SDK tests (409) cover agent, challenge, DID, evidence, gate, keys, MCP, outcomes, standing, stake, verifier, x402 and integration paths.

Benchmarking guidance:
- Use Foundry fuzz profiles to stress edge cases and gas-sensitive paths.
- Use the harnesses in `scripts/mutation` to measure whether the contract and deploy-script tests would catch a deliberate break.
- Run oracle tests to validate scoring determinism and error handling.
- Use integration tests to exercise full lifecycle: registration, staking, reputation proposal/finalization, slashing, and dispute resolution.

Load testing guidance:
- Simulate high-throughput attestation ingestion and payment scanning.
- Generate many operator-agent relationships to test paging and index removal.
- Stress RPC providers with controlled bursts to validate chunking and backoff behavior.

**Section sources**
- [overview.md:557-684](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L684)

### Scalability Considerations

#### High-Throughput Scoring
- Chunked concurrent reads prevent RPC saturation.
- Sequential writes protect nonce ordering while minimizing redundant checks.
- Checker mode adds auditability without competing for the same proposal slot.

Recommendations:
- Scale horizontally by running independent operators with separate RPC providers. A second operator runs as a checker, not as a second proposer.
- `PHASE_ONE_CHUNK` and `GUARD_CHUNK` come from `chunkForReads` in `runEpochInner` and `READ_PACE_MS` is a constant, so none of them is a setting; the settings that change provider load are `LOG_CHUNK_SIZE`, `PAYMENT_SCAN_CHUNK` and `PAYMENT_SCAN_PACE_MS`.
- Ensure the checker epoch cadence is shorter than half the challenge window.

**Section sources**
- [index.js:1768-1822](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1768-L1822)
- [index.js:1854-1936](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1854-L1936)
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)

#### Memory Management
- In-memory caches for payer standings and response data must be sized appropriately.
- Persistent state should be pruned periodically to avoid unbounded growth.
- A save of the state file peaks at the live state plus one piece of about 1 MB (395 MB at 400,000 payments, against 1,628 MB before the file was streamed).
- Evidence cache size and byte usage are exposed via metrics.

Recommendations:
- Monitor evidence cache entries and bytes.
- Implement eviction policies for stale evidence and divergences.
- Separate process memory for heavy computations from long-lived state stores.

**Section sources**
- [index.js:707-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L707-L830)
- [metrics.js:467-482](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L467-L482)

#### Resource Allocation Across Distributed Components
- Primary oracle, checker, and watcher run on separate hosts and RPC providers.
- The watcher observes disagreement without holding keys, reducing risk exposure.
- Separation ensures one failure does not silence both auditing and alerting.
- The two slash keepers run on separate hosts, each with its own key and RPC endpoint, and hold no role.

Recommendations:
- Deploy each role on isolated infrastructure.
- Use distinct RPC providers to avoid shared rate limits.
- Monitor divergence exposure and escalation paths.

**Section sources**
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)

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
- [SigvaraIdentity.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L12-L20)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [index.js:17-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L17-L47)

**Section sources**
- [SigvaraIdentity.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L12-L20)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [index.js:17-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L17-L47)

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
- [index.js:1046-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1046-L1118)
- [index.js:1323-1364](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1323-L1364)
- [index.js:2072-2239](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2072-L2239)
- [metrics.js:106-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L106-L136)

### Contract-Level Issues
- Missing identity registry or stake view: initialization must complete before proposals or status changes.
- Agent slashed or unbonded: proposals revert; ensure agent is Active and bonded.
- Pending proposal race: use `proposeIfEmpty` for checker mode to avoid overwriting.

**Section sources**
- [SigvaraIdentity.sol:199-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L199-L218)
- [SigvaraReputation.sol:624-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L624-L667)
- [SigvaraReputation.sol:392-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L392-L454)

## Conclusion
Sigvara’s performance hinges on careful gas-aware contract design, deterministic and concurrent oracle processing, robust caching, and comprehensive metrics. By maintaining append-only storage layouts, batching RPC calls, enforcing optimistic proposal flows, and monitoring key counters, operators can optimize throughput, reduce latency, and detect regressions early. For high-throughput deployments, horizontal scaling, isolated roles, and bounded memory usage are essential. The existing test suites and metrics provide a strong foundation for profiling, benchmarking, and load testing across all layers.
## Appendices

### Key Configuration and Environment Variables
- Oracle environment variables include RPC URL, private key (or key file), identity and reputation addresses, expected chain id, epoch interval, host/port, trusted proxies, log chunk size, admin tokens, fee registry address, external RPC and registry addresses, checker mode, divergence tolerance, primary evidence URL, transaction wait and fee caps, and the clock-skew limit.
- Payment scanning configuration includes asset, confirmations, chunk size, pace, and from block.

**Section sources**
- [index.js:102-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L102-L162)
- [index.js:1120-1250](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1120-L1250)
