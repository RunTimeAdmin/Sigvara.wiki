# Debugging & Performance Profiling

<cite>
**Referenced Files in This Document**   
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [SigvaraStaking.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol)
- [Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [metrics.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js)
- [Dockerfile](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Dockerfile)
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
This document provides a complete debugging and performance profiling guide for Sigvara development across on-chain Solidity contracts, Foundry tooling, and the Node.js Oracle service. It covers:

- Solidity debugging with Foundry: unit tests, fuzzing, invariant testing, verbose traces, script diagnostics, and deployment artifacts.
- Transaction tracing and state inspection using Foundry’s EVM primitives and test helpers.
- Performance profiling for gas usage, execution time measurement, RPC pressure, and memory/cache behavior.
- Oracle debugging: Node.js logging, log analysis, metric monitoring, and operational safeguards.
- Practical examples for identifying bottlenecks, optimizing gas consumption, and resolving common issues.
- Profiling strategies for both on-chain and off-chain components, with concrete commands and files referenced from the repository.

## Project Structure
The repository is organized into clear layers:

- On-chain contracts under `src/`, with tests under `test/`.
- Foundry configuration under `foundry.toml`.
- Deployment scripts under `script/`.
- The Oracle service under `oracle/`, including HTTP endpoints, chain readers, scoring logic, persistence, metrics, and Docker packaging.
- SDK and site assets are present but not central to this debugging/profiling guide.

```mermaid
graph TB
subgraph "On-chain"
Contracts["Solidity contracts<br/>src/*"]
Tests["Foundry tests<br/>test/*"]
Scripts["Deployment scripts<br/>script/*"]
Config["Foundry config<br/>foundry.toml"]
end
subgraph "Off-chain"
Oracle["Oracle service<br/>oracle/index.js"]
Metrics["Prometheus-style metrics<br/>oracle/metrics.js"]
Docker["Container build<br/>oracle/Dockerfile"]
end
Config --> Tests
Scripts --> Contracts
Tests --> Contracts
Oracle --> Contracts
Metrics --> Oracle
Docker --> Oracle
```

**Diagram sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [overview.md:557-685](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L685)
- [index.js:1-320](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L320)
- [metrics.js:1-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L142)
- [Dockerfile:1-35](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Dockerfile#L1-L35)

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [overview.md:557-685](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L685)

## Core Components
This section maps the key debugging and profiling entry points:

- Foundry configuration and optimizer settings control compilation, fuzz runs, and RPC endpoints.
- Contract tests exercise lifecycle flows, slashing, reputation updates, and upgrade safety.
- Oracle index orchestrates epochs, payment scanning, scoring, divergence detection, and metrics reporting.
- Metrics module exposes counters and gauges for epoch health, proposal/finalization outcomes, payment scans, checker comparisons, and cache statistics.
- Dockerfile documents build reproducibility and source inclusion practices that affect debugging in production containers.

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [E2E.t.sol:13-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L13-L17)
- [SigvaraStaking.t.sol:30-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L30-L105)
- [index.js:1046-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1046-L1118)
- [metrics.js:8-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L142)
- [Dockerfile:1-35](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Dockerfile#L1-L35)

## Architecture Overview
The debugging and profiling architecture spans three layers:

- On-chain layer: Solidity contracts expose state and events; Foundry tests simulate full lifecycles and invariant properties.
- Script layer: Deployment scripts write artifacts only during broadcast, preventing accidental dry-run artifacts. The write happens when forge runs the script locally, before the transactions confirm, so a failed broadcast can leave a file naming contracts that do not exist; check the chain with `scripts/record-implementations.mjs` before trusting it, and do not use `--resume`.
- Off-chain layer: The Oracle service reads chain state, computes scores, proposes/finalizes reputation, and exposes Prometheus-compatible metrics.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Forge as "Foundry (forge)"
participant EVM as "In-memory EVM"
participant Chain as "Arc RPC"
participant Oracle as "Oracle Service"
participant Metrics as "Metrics Export"
Dev->>Forge : Run tests / scripts
Forge->>EVM : Execute contract logic
EVM-->>Dev : Logs, traces, assertions
Dev->>Forge : Deploy or simulate scripts
Forge->>Chain : Broadcast or read
Chain-->>Forge : Receipts / state
Oracle->>Chain : Read agents, scores, fees
Oracle->>Oracle : Compute score + scan payments
Oracle->>Chain : Propose / finalize
Oracle->>Metrics : Increment counters / set gauges
Metrics-->>Dev : Prometheus text exposition
```

**Diagram sources**
- [overview.md:557-685](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L685)
- [Deploy.s.sol:367-397](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L396-L426)
- [index.js:1046-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1046-L1118)
- [metrics.js:170-207](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L170-L207)

## Detailed Component Analysis

### Solidity Debugging with Foundry
Foundry is used for building, testing, fuzzing, and scripting. Key configuration includes:

- Source/output directories, libraries, remappings, optimizer settings, solc version, and RPC endpoints.
- Fuzz profiles for default and CI runs.
- Filesystem permissions for deployments artifact writing.

Practical debugging techniques:

- Unit tests: run all contract tests in an in-memory EVM without network access.
- Invariant tests: drive randomized call sequences to assert protocol invariants.
- E2E integration tests: cover full agent lifecycle flows with fixture contracts.
- Verbose output: use `-vvv` to inspect detailed trace information for failing tests.
- Script diagnostics: deploy scripts print context and avoid writing artifacts during dry runs.

Recommended commands and references:

- Build and test: `forge build`, `forge test`
- CI fuzz intensity: `FOUNDRY_PROFILE=ci forge test`
- Invariant suite: `forge test --match-contract StakingInvariantTest`
- Operator bond invariants: `forge test --match-contract OracleBondInvariantTest`
- Score store, fee registry and identity registry invariants: `forge test --match-contract ReputationInvariantTest`, `EpochFeesInvariantTest` and `IdentityInvariantTest`
- E2E suite with verbose traces: `forge test --match-contract E2EIntegrationTest -vvv`
- Deploy-script and handover tests: `forge test --match-contract DeployScriptGuardsTest`, `DeployScriptRunTest` and `SplitAuthorityTest`

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [overview.md:557-685](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L685)
- [E2E.t.sol:13-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L13-L17)
- [Deploy.s.sol:367-397](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L396-L426)

### Transaction Tracing and State Inspection
Foundry’s EVM environment enables deep inspection:

- Time manipulation: `vm.warp` advances block timestamps to test challenge windows and unbonding periods.
- Address/key generation: `makeAddr`, `makeAddrAndKey` create deterministic actors for tests.
- Storage slot pinning: tests load storage slots to verify upgrade-safe layout and prevent silent misalignment.
- Reentrancy guard slot checks: ensure inherited guards do not shift sequential storage.

Use these patterns to:

- Reproduce time-sensitive flows like slash challenges and finalization windows.
- Validate that upgrades preserve mapping base slots.
- Confirm reentrancy protection does not alter storage layout.

**Section sources**
- [E2E.t.sol:163-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L163-L169)
- [E2E.t.sol:323-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L323-L329)
- [SigvaraStaking.t.sol:758-826](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L758-L826)
- [SigvaraStaking.t.sol:876-882](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L876-L882)

### Gas Analysis and Optimization
Gas optimization opportunities visible in the codebase:

- Batched JSON-RPC calls: ethers batches concurrent calls issued in the same tick, at most 20 to a batch, reducing round trips.
- Chunked processing: phase-one and phase-two loops process agents in chunks sized in calls, 1.5 seconds apart, to avoid RPC bursts.
- Guard reads before writes: cheap pre-checks reduce reverted proposals and wasted gas.
- Optimizer settings: Foundry enables optimizer with configured runs.

Guidance:

- Prefer concurrent independent reads within a single tick to leverage batching.
- Use chunking to keep RPC pressure flat as agent count grows.
- Keep guard reads close to writes to bound stale-state windows.
- Tune optimizer runs based on trade-offs between compile time and deployed gas costs.

**Section sources**
- [index.js:1768-1822](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1768-L1822)
- [index.js:1854-1895](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1854-L1895)
- [foundry.toml:10-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L10-L12)

### Execution Time Measurement
Execution timing is measured at multiple levels:

- Epoch start timestamp: logs epoch start and increments epoch counters.
- Chain clock usage: uses block timestamps instead of wall clocks to ensure deterministic scoring and operator convergence.
- Process uptime gauge: exposed via metrics for long-running observability.

Operational tips:

- Log epoch boundaries and failures to detect skipped or overlapping epochs.
- Use chain timestamps consistently to avoid drift-induced divergence.
- Monitor uptime and last successful epoch timestamp to detect stalls.

**Section sources**
- [index.js:1537-1543](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1537-L1543)
- [index.js:1690-1694](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1690-L1694)
- [metrics.js:157-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L157-L159)
- [metrics.js:458-465](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L458-L465)

### Memory Usage and Cache Behavior
The Oracle service tracks evidence response cache statistics:

- Hits, misses, evictions, entries, and serialized bytes.
- Optional exposure when evidence cache stats are supplied to metrics exposition.

The state file is the other large allocation. It is written in pieces of about 1 MB (`state-serialize.js`), and the peak memory of one save was measured on Node 20 at 189 MB with 100,000 payments (a 38 MB file) against 449 MB before, 280 MB against 700 MB with 200,000, and 395 MB against 1,628 MB with 400,000. The mainnet compose file limits a container to 768 MB, which the old save would have passed at roughly 225,000 payments, and starts node with a 640 MB heap, above the 432 MB V8 allows there by default. Stored payment events are frozen, and `merkle.js` caches each leaf and each agent's root by identity; on 5,000 events, building the leaves became about three times faster (1,450 ms to 480 ms by the figures in `merkle.js`) with the encoding written by hand, and a cache hit costs a lookup.

Profiling approach:

- Observe hit rate to determine whether cache is effective.
- Track entries and bytes to monitor memory growth.
- Size the container for the peak of a save, not the size of the state file.
- Correlate cache misses with RPC errors and badge request volume.

**Section sources**
- [metrics.js:467-482](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L467-L482)

### Oracle Service Debugging
The Oracle service is the primary off-chain component to debug:

- Configuration validation: required env vars and epoch interval parsing fail fast at startup, and so does any numeric setting that is set and unusable (a blank value means unset), a wrong `ORACLE_MODE`, a malformed signing key (never printed), and an RPC on a chain other than `EXPECTED_CHAIN_ID`.
- Checker mode safeguards: prevents fee charging and enforces divergence tolerance.
- Epoch loop guards: prevents overlapping epochs and handles transient RPC failures gracefully. An epoch does not run while the chain's clock is more than `MAX_CLOCK_SKEW_SECONDS` from the host's.
- Payment scanning: backfills transfers, credits evidence, and runs canary checks to validate query correctness.
- Divergence detection: compares checker vs primary scores, records evidence roots, and surfaces actionable details.

Debugging workflow:

- Validate environment variables and epoch intervals before starting.
- Inspect epoch logs for skipped triggers, failed scans, and throttled writes.
- Review divergence records to identify evidence mismatches or arithmetic disagreements.
- Read `/health`: `commit` says which code is running, `stateSource` says whether the state was recovered from its backup, and `chainId` beside `expectedChainId` says which chain the RPC is on. With a payment chain configured, `paymentChains` says how far each scan has reached and what the last one found, and `paymentChainHold` what held back the last epoch ([index.js:3544-3550](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3544-L3550)).
- Use metrics to track propose/finalize success rates, payment scan results, and checker agreement/divergence.

**Section sources**
- [index.js:87-283](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L87-L283)
- [index.js:1046-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1046-L1118)
- [index.js:1193-1364](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1193-L1364)
- [index.js:2072-2239](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2072-L2239)

### Metric Monitoring and Observability
The metrics module provides Prometheus-style exposition:

- Counters: epochs, proposals, finalizations, attestations, payment scans, checker comparisons, throttling, refused or unconfirmed transactions, epoch-fee charges, HTTP requests.
- Gauges: last successful epoch timestamp, active agents, evidence cache size and bytes.
- Static registry enforcement: every metric name used must be declared; undeclared names are no-ops, which CI catches by scanning source files.

Monitoring strategy:

- Alert on epoch failures, payment scan canary failures, and high propose/finalize error rates.
- Watch checker divergence counts and evidence cache miss ratios.
- Ensure all metric names are declared to avoid silent zero counters.

**Section sources**
- [metrics.js:8-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L142)
- [metrics.js:170-207](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L170-L207)
- [metrics.js:467-482](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L467-L482)
- [metrics.test.js:258-301](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L258-L301)

### Practical Examples

#### Identifying Bottlenecks
- RPC burst mitigation: observe phase-one and phase-two chunk sizes and batched calls.
- Payment scan performance: check `paymentsPulled`, `paymentScanErrors`, and canary failure counts.
- Score computation cost: note payer score caching and concurrency comments describing measured improvements.

**Section sources**
- [index.js:1768-1822](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1768-L1822)
- [index.js:707-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L707-L830)
- [metrics.js:64-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L64-L72)

#### Optimizing Gas Consumption
- Reduce reverted proposals by validating pending status and bonding before proposing.
- Use chain clock and pure scoring functions to avoid unnecessary recomputation.
- Leverage Foundry optimizer settings for compiled contract efficiency.

**Section sources**
- [index.js:1854-1895](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1854-L1895)
- [index.js:1998-2063](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1998-L2063)
- [foundry.toml:10-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L10-L12)

#### Resolving Common Development Issues
- Dry-run artifact leakage: deploy scripts skip writing artifacts unless broadcasting.
- Undeclared metrics: CI test scans source files to ensure every metric name is registered.
- Epoch interval misconfiguration: startup validation refuses invalid values to prevent runaway scheduling.

**Section sources**
- [Deploy.s.sol:367-397](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L396-L426)
- [metrics.test.js:258-301](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L258-L301)
- [index.js:240-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L240-L246)

## Dependency Analysis
The following diagram shows core dependencies among debugging and profiling components:

```mermaid
graph LR
FoundryConfig["foundry.toml"] --> Tests["test/*"]
Tests --> Contracts["src/*"]
Scripts["script/*"] --> Contracts
Index["oracle/index.js"] --> ChainReader["chain.js"]
Index --> Scoring["scoring.js"]
Index --> Payments["payments.js"]
Index --> Metrics["oracle/metrics.js"]
Docker["oracle/Dockerfile"] --> Index
```

**Diagram sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [index.js:1-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L49)
- [metrics.js:1-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L142)
- [Dockerfile:1-35](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Dockerfile#L1-L35)

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [index.js:1-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L49)
- [metrics.js:1-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L142)
- [Dockerfile:1-35](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Dockerfile#L1-L35)

## Performance Considerations
General guidance derived from the codebase:

- Concurrency over serial awaits: batch independent chain reads to reduce latency.
- Chunking over unbounded parallelism: limit concurrent work to avoid RPC rate limits.
- Deterministic time: use chain timestamps to ensure reproducible scoring and minimize divergence.
- Metrics-driven tuning: track propose/finalize success, payment scan throughput, and checker agreement to guide optimizations.
- Container reproducibility: build from lockfiles and copy source wholesale to avoid missing modules in production images.
## Troubleshooting Guide
Common issues and how to diagnose them:

- Epoch already running: overlapping triggers are skipped; check scheduler configuration and manual `/epoch` calls.
- Epoch aborted due to RPC failure: transient errors are logged and counted; retry next epoch rather than restarting repeatedly.
- Transaction refused or never mined: a fee above `MAX_FEE_GWEI` or a worst-case cost above `MAX_TX_COST` is refused before it is signed, and a transaction not mined within `TX_WAIT_SECONDS` is replaced once at the same nonce. A refusal, or a transaction still not mined after the replacement, is counted in `sigvara_oracle_tx_refused_total` and is a reason to look at the RPC.
- Payment scan empty but query broken: canary checks detect filter failures; alert on canary failures.
- Checker divergence: compare evidence roots and per-factor differences; open challenge window allows committee rejection.
- Undeclared metric names: CI will report problems where metrics are incremented but not registered.

Actionable steps:

- Inspect epoch logs and metrics for `epochsFailed`, `paymentScanErrors`, `checkerDivergences`.
- Verify environment variables and epoch intervals at startup.
- Review divergence payloads and compare evidence roots via the oracle’s evidence endpoint.
- Ensure all metric names are declared and exported.

**Section sources**
- [index.js:1046-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1046-L1118)
- [index.js:1193-1364](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1193-L1364)
- [index.js:2072-2239](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2072-L2239)
- [metrics.test.js:258-301](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L258-L301)

## Conclusion
Sigvara’s debugging and profiling stack combines Foundry-based on-chain verification with a robust, observable Oracle service. By leveraging Foundry’s EVM capabilities, chunked and batched RPC handling, deterministic chain-clock scoring, and comprehensive metrics, developers can identify bottlenecks, optimize gas usage, and resolve issues across both layers. The repository’s tests, scripts, and metrics provide strong foundations for reliable development and production operations.
## Appendices

### Commands Quick Reference
- Build and test: `forge build`, `forge test`
- CI fuzz: `FOUNDRY_PROFILE=ci forge test`
- Invariant tests: `forge test --match-contract StakingInvariantTest`
- E2E tests with traces: `forge test --match-contract E2EIntegrationTest -vvv`
- Oracle tests: `cd oracle && node --test`

**Section sources**
- [overview.md:557-685](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L685)
