# Monitoring & Alerting

<cite>
**Referenced Files in This Document**   
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md)
- [oracle/index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js)
- [oracle/metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js)
- [oracle/README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md)
- [oracle/watcher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher.js)
- [oracle/watcher-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher-policy.js)
- [oracle/chain.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/chain.js)
- [src/SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol)
- [test/E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/E2E.t.sol)
- [test/SlashDrillFork.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SlashDrillFork.t.sol)
- [docker-compose.oracle.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docker-compose.oracle.yml)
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
This document defines monitoring and alerting for Sigvara operations, focusing on the off-chain reputation oracle, its Prometheus-style metrics, slash-related economic events, and operational health signals. It explains what to monitor, how alerts should be structured, how logs are produced, how dashboards can be built, and how incident response integrates with the checker and divergence watcher.

The repository exposes:
- A live HTTP oracle service that computes and proposes agent reputation scores each epoch.
- A `/metrics` endpoint exposing Prometheus-compatible counters and gauges.
- A `/health` endpoint designed for production alerting.
- A checker mode operator that independently recomputes scores and records divergences.
- A divergence watcher that classifies divergences and sends escalation notifications.
- On-chain staking and slashing logic that zeroes reputation and distributes slashed stake.

**Section sources**
- [README.md:70-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L70-L120)
- [oracle/README.md:1-13](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L1-L13)

## Project Structure
Monitoring-relevant code is concentrated in the `oracle/` directory, with supporting protocol behavior in Solidity contracts and test suites.

```mermaid
graph TB
subgraph "Oracle Service"
IDX["index.js<br/>epoch loop, scoring, RPC calls"]
MET["metrics.js<br/>Prometheus exposition"]
CHN["chain.js<br/>RPC backoff, rate limiting"]
WCH["watcher.js<br/>divergence watcher"]
WPL["watcher-policy.js<br/>alert classification & webhook formatting"]
end
subgraph "Protocol Contracts"
STK["SigvaraStaking.sol<br/>slash lifecycle"]
REP["SigvaraReputation.sol<br/>score anchoring"]
end
subgraph "Tests"
E2E["E2E.t.sol<br/>slash + zero score"]
SLASH["SlashDrillFork.t.sol<br/>slash drill flow"]
end
IDX --> MET
IDX --> CHN
WCH --> WPL
IDX --> STK
IDX --> REP
E2E --> STK
SLASH --> STK
```

**Diagram sources**
- [oracle/index.js:1-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L1-L22)
- [oracle/metrics.js:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L1-L10)
- [oracle/chain.js:79-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/chain.js#L79-L104)
- [oracle/watcher.js:59-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher.js#L59-L77)
- [oracle/watcher-policy.js:114-143](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher-policy.js#L114-L143)
- [src/SigvaraStaking.sol:326-349](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L326-L349)

**Section sources**
- [oracle/index.js:1-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L1-L22)
- [oracle/metrics.js:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L1-L10)
- [oracle/README.md:32-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L32-L45)

## Core Components
This section maps the monitoring surface to concrete components.

| Area | What to Monitor | Source | Why It Matters |
|---|---|---|---|
| Oracle process health | Uptime, last successful epoch, store writability, state persistence | `/health`, `sigvara_oracle_uptime_seconds`, `sigvara_oracle_last_successful_epoch_timestamp_seconds` | Detects stale scoring, volume mount failures, or restart loops. |
| Epoch pipeline | Started/succeeded/failed epochs, propose attempts, finalize attempts | `sigvara_oracle_epochs_total`, `sigvara_oracle_propose_attempts_total`, `sigvara_oracle_finalize_attempts_total` | Shows whether the oracle is progressing through its scoring cycle. |
| Proposal outcomes | Success, error, slot taken, throttled | `sigvara_oracle_propose_total{result}`, `sigvara_oracle_propose_throttled_total` | Distinguishes normal proposal races from RPC/provider issues. |
| Finalization outcomes | Success, error, throttled | `sigvara_oracle_finalize_total{result}`, `sigvara_oracle_finalize_throttled_total` | Finalize is permissionless; errors may mean another party finalized first. |
| Attestation intake | Accepted, rejected cooldown, rejected payment, other rejections | `sigvara_oracle_attest_total{result}` | Tracks abuse patterns and verification failures. |
| Payment evidence | Verified payments, RPC errors, scan counts, pulled payments, canary failures | `sigvara_oracle_payments_verified_total`, `sigvara_oracle_payment_rpc_errors_total`, `sigvara_oracle_payment_scans_total`, `sigvara_oracle_payments_pulled_total`, `sigvara_oracle_payment_scan_canary_failures_total` | Ensures the pull scanner is working and not silently missing settlements. |
| Checker agreement | Divergences vs agreements | `sigvara_oracle_checker_comparisons_total{verdict}` | Independent recomputation disagreement is a critical integrity signal. |
| External feeds | Flags received/resolved, links created, jobs reads/errors, score RPC errors | `sigvara_oracle_flags_total`, `sigvara_oracle_links_total`, `sigvara_oracle_jobs_reads_total`, `sigvara_oracle_score_rpc_errors_total` | Observes watchdog and ERC-8183 feed health. |
| Cache performance | Evidence cache hits/misses/evictions, badge requests/hits/RPC errors | `sigvara_oracle_evidence_cache_total`, `sigvara_oracle_badge_requests_total` | High miss rates increase chain load and latency. |
| Economic activity | Skipped unbonded agents, proposals rejected by committee | `sigvara_oracle_skipped_unbonded_total`, `sigvara_oracle_proposals_rejected_total` | Signals stake changes and committee intervention. |

**Section sources**
- [oracle/metrics.js:8-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L8-L81)
- [oracle/metrics.js:110-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L110-L313)
- [oracle/README.md:148-182](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L148-L182)

## Architecture Overview
The monitoring architecture spans three layers:

1. **Service layer:** The oracle process emits structured console logs and Prometheus metrics.
2. **Integrity layer:** A checker operator independently recomputes scores and records divergences.
3. **Alerting layer:** A watcher polls the checker’s divergence endpoint, classifies findings, and forwards alerts to webhooks.

```mermaid
sequenceDiagram
participant Chain as "Arc Testnet"
participant Oracle as "Primary Oracle"
participant Metrics as "Prometheus Scrape Target"
participant Checker as "Checker Operator"
participant Watcher as "Divergence Watcher"
participant Ops as "Operations Channel"
Chain-->>Oracle : Agent events, pending scores, challenge windows
Oracle->>Metrics : Increment epoch, propose, finalize, attest counters
Metrics-->>Ops : Prometheus scrape
Oracle->>Chain : Propose / finalize reputation
Checker->>Chain : Read pending scores
Checker->>Checker : Recompute factors and total score
alt Scores agree
Checker->>Metrics : Increment checkerAgreed
else Scores disagree
Checker->>Metrics : Increment checkerDivergences
Checker->>Watcher : GET /divergence
Watcher->>Chain : Re-read pending score
Watcher->>Ops : Actionable alert if window open
Watcher->>Ops : Final warning near deadline
end
```

**Diagram sources**
- [oracle/index.js:244-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L244-L264)
- [oracle/index.js:452-509](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L452-L509)
- [oracle/index.js:682-767](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L682-L767)
- [oracle/metrics.js:181-189](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L181-L189)
- [oracle/README.md:597-646](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L597-L646)
- [oracle/watcher.js:59-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher.js#L59-L77)

## Detailed Component Analysis

### Prometheus Metrics Collection
The oracle uses an in-memory counter/gauge registry and renders it as Prometheus text. Every metric name used by `inc()` or `set()` must be declared; otherwise it is silently dropped. Tests enforce this invariant.

Key metric families include:
- Process uptime and epoch timing.
- Epoch lifecycle: started, succeeded, failed.
- Proposal lifecycle: attempts, successes, errors, slot taken, throttled.
- Finalization lifecycle: attempts, successes, errors, throttled.
- Attestation intake: accepted, rejected cooldown, rejected payment, rejected other.
- Payment verification: verified payments, RPC errors, scans, pulled payments, refused credits, canary failures.
- Checker comparisons: diverged vs agreed.
- Committee rejection count.
- External inputs: flags, links, jobs, score RPC errors.
- Badge and evidence cache performance.

```mermaid
flowchart TD
Start(["Epoch Start"]) --> CountStart["Increment epochsStarted"]
CountStart --> ScanAgents["Scan registered agents"]
ScanAgents --> ScanPayments["Run payment scan"]
ScanPayments --> ComputeScores["Compute six-factor scores"]
ComputeScores --> DecideAction{"Skip / Finalize / Propose"}
DecideAction --> |Finalize| IncFinalizeAttempts["Increment finalizeAttempts"]
IncFinalizeAttempts --> TryFinalize["Call finalizeScore()"]
TryFinalize --> FinalizeOK{"Success?"}
FinalizeOK --> |Yes| IncFinalizeSuccess["Increment finalizeSuccesses"]
FinalizeOK --> |No| CheckPending["Check still pending"]
CheckPending --> |Still pending| IncFinalizeError["Increment finalizeErrors"]
CheckPending --> |Already finalized| IncFinalizeSuccess
DecideAction --> |Propose| IncProposeAttempts["Increment proposeAttempts"]
IncProposeAttempts --> TryPropose["Call proposeIfEmpty()"]
TryPropose --> ProposeOK{"Success?"}
ProposeOK --> |Yes| IncProposeSuccess["Increment proposeSuccesses"]
ProposeOK --> |No| ClassifyFailure{"Throttled / Slot Taken / Error"}
ClassifyFailure --> |Throttled| IncProposeThrottled["Increment proposeThrottled"]
ClassifyFailure --> |Slot Taken| IncSlotTaken["Increment proposeSlotTaken"]
ClassifyFailure --> |Error| IncProposeError["Increment proposeErrors"]
```

**Diagram sources**
- [oracle/index.js:244-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L244-L264)
- [oracle/index.js:628-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L628-L647)
- [oracle/index.js:787-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L787-L800)
- [oracle/metrics.js:8-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L8-L76)
- [oracle/metrics.js:117-189](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L117-L189)

**Section sources**
- [oracle/metrics.js:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L1-L10)
- [oracle/metrics.js:83-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L83-L99)
- [oracle/metrics.js:110-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L110-L313)
- [oracle/README.md:148-182](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L148-L182)

### Reputation Score Monitoring
Reputation is computed off-chain and anchored on-chain. Monitoring should track both the oracle’s internal computation and the on-chain outcome.

Important signals:
- `activeAgents`: number of agents scored in the last epoch.
- `lastSuccessfulEpochTimestampSeconds`: time since the last successful epoch.
- `proposalsRejected`: committee-rejected proposals.
- `checkerDivergences`: independent recomputation disagreement.
- `skippedUnbonded`: agents below minimum stake.

Operational guidance:
- Treat rising `epochsFailed` as immediate investigation.
- Treat sustained `checkerDivergences` as integrity risk.
- Use `proposalsRejected` to detect bad proposals before they become live.
- Use `skippedUnbonded` to detect stake withdrawals or insufficient bonding.

**Section sources**
- [oracle/metrics.js:78-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L78-L81)
- [oracle/metrics.js:187-189](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L187-L189)
- [oracle/metrics.js:191-199](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L191-L199)
- [oracle/metrics.js:291-294](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L291-L294)
- [oracle/index.js:612-616](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L612-L616)

### Slash Proposals and Stake Withdrawal Alerts
Slashing is the primary economic enforcement mechanism. The staking contract freezes bonds during pending or disputed slash proposals, prevents active agents from withdrawing below minimum stake, and zeros reputation when a slash executes.

Alert rules should cover:
- New slash proposals.
- Active dispute windows.
- Executed slashes.
- Stake withdrawals that approach minimum stake.
- Queued withdrawals swept by slash execution.

```mermaid
stateDiagram-v2
[*] --> NoProposal
NoProposal --> Pending : "initiateSlash()"
Pending --> Disputed : "disputeSlash()"
Pending --> Executed : "executeSlash() after challenge"
Disputed --> Executed : "resolveDispute(uphold)"
Disputed --> Cancelled : "resolveDispute(reject) / expireDispute()"
Executed --> SlashedAgent : "zero reputation"
SlashedAgent --> [*]
```

**Diagram sources**
- [src/SigvaraStaking.sol:326-349](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L326-L349)
- [README.md:229-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L229-L257)
- [test/E2E.t.sol:474-509](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/E2E.t.sol#L474-L509)
- [test/SlashDrillFork.t.sol:217-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SlashDrillFork.t.sol#L217-L237)

Recommended alert categories:
| Event | Severity | Condition | Response |
|---|---|---|---|
| Slash proposal initiated | Critical | New slash proposal detected | Verify evidence, notify committee, check agent status. |
| Slash dispute opened | High | Proposal enters disputed state | Preserve evidence, prepare defense or mitigation. |
| Slash executed | Critical | Agent status becomes slashed and reputation is zeroed | Freeze affected integrations, review stake distribution, update dashboards. |
| Stake withdrawal near minimum | Warning | Active agent approaching `minimumStake` | Notify operator, warn about slash exposure. |
| Queued withdrawal swept | High | Slash execution removes queued withdrawal amount | Confirm slash correctness, reconcile claimable balances. |

**Section sources**
- [src/SigvaraStaking.sol:326-349](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L326-L349)
- [test/E2E.t.sol:474-509](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/E2E.t.sol#L474-L509)
- [test/SlashDrillFork.t.sol:217-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SlashDrillFork.t.sol#L217-L237)
- [README.md:229-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L229-L267)

### Oracle Failure Detection
The oracle distinguishes between transient provider failures and protocol-level failures.

Critical failure signals:
- `epochsFailed` increases.
- `/health` returns 503.
- `paymentScanCanaryFailures` increases.
- `paymentScanRefused` increases.
- `proposeThrottled` or `finalizeThrottled` rises sharply.
- `scoreRpcErrorsTotal` or `jobsErrors` rise.
- `rateLimitHits` increases.

```mermaid
flowchart TD
Health["GET /health"] --> Ok{"ok == true?"}
Ok --> |No| AlertHealth["Alert: unhealthy"]
Ok --> |Yes| EpochAge["Check last successful epoch"]
EpochAge --> Stale{"Stale scoring?"}
Stale --> |Yes| AlertStale["Alert: stale epoch"]
Stale --> |No| Metrics["Scrape Prometheus metrics"]
Metrics --> Errors{"Errors rising?"}
Errors --> |Yes| AlertErrors["Alert: RPC/provider errors"]
Errors --> |No| Canary["Check payment scan canary"]
Canary --> CanaryFail{"Canary failed?"}
CanaryFail --> |Yes| AlertCanary["Alert: scan query unreliable"]
CanaryFail --> |No| Normal["Normal operation"]
```

**Diagram sources**
- [oracle/README.md:71-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L71-L147)
- [oracle/metrics.js:256-284](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L256-L284)
- [oracle/index.js:244-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L244-L264)
- [oracle/index.js:419-439](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L419-L439)

**Section sources**
- [oracle/README.md:71-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L71-L147)
- [oracle/metrics.js:256-284](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L256-L284)
- [oracle/index.js:419-439](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L419-L439)

### Log Aggregation Strategy
The oracle writes structured console logs prefixed with `[oracle]`. These logs describe:
- Epoch lifecycle.
- Agent filtering (slashed, uncovered, unbonded).
- Proposal/finalization outcomes.
- Payment scan results.
- Divergence detection.
- Rate limiting and RPC retries.

Recommended aggregation:
- Collect stdout/stderr from the oracle container.
- Parse lines beginning with `[oracle]` into structured fields: timestamp, level, component, message.
- Tag logs with deployment metadata: commit hash, environment, RPC provider, operator mode.
- Retain recent operational logs for at least 30 days.
- Retain high-severity logs (slash, divergence, epoch failure) longer for auditability.
- Exclude sensitive values such as private keys, RPC tokens, or admin bearer tokens.

Log retention policy:
| Log Type | Retention | Reason |
|---|---:|---|
| Operational warnings | 30 days | Troubleshooting and trend analysis. |
| Epoch failures | 90 days | Incident reconstruction. |
| Slash events | 1 year | Economic and compliance audit trail. |
| Divergence records | 1 year | Integrity investigation. |
| RPC throttle noise | 7 days | Capacity planning only. |

**Section sources**
- [oracle/index.js:244-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L244-L264)
- [oracle/index.js:452-509](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L452-L509)
- [oracle/index.js:612-616](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L612-L616)
- [oracle/index.js:741-767](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L741-L767)
- [oracle/chain.js:79-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/chain.js#L79-L104)

### Dashboard Setup
Dashboards should separate protocol health, oracle internals, and economic signals.

#### Protocol Health Dashboard
- `/health` availability and status.
- Last successful epoch timestamp.
- Epoch duration trends.
- RPC error rates.
- Store writability and state persistence.

#### Oracle Internals Dashboard
- Epoch started/succeeded/failed.
- Proposal attempts vs success.
- Finalize attempts vs success.
- Throttled proposals/finalizations.
- Attestation acceptance/rejection breakdown.
- Payment scan progress and canary verdict.
- Evidence cache hit ratio.
- Badge request volume and RPC errors.

#### Economic and Integrity Dashboard
- Active agents.
- Skipped unbonded agents.
- Proposals rejected by committee.
- Checker divergences vs agreements.
- Slash proposal and execution events.
- Stake withdrawal queue changes.

Grafana integration recommendations:
- Add the oracle host as a Prometheus target.
- Create panels using metric families documented in `metrics.js`.
- Use labels such as `status="started"` and `result="success"` to avoid ambiguous queries.
- Set recording rules for derived series like epoch success rate and divergence rate.

**Section sources**
- [oracle/README.md:148-182](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L148-L182)
- [oracle/metrics.js:110-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L110-L313)
- [docker-compose.oracle.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docker-compose.oracle.yml)

### Incident Response Procedures
Incidents fall into several categories:

| Category | Trigger | Immediate Action | Escalation |
|---|---|---|---|
| Oracle down | `/health` 503 or no scrape | Restart container, check volume mount, verify RPC URL. | Page on-call if not recovered within 5 minutes. |
| Stale scoring | Last successful epoch older than 2× epoch interval | Inspect epoch logs, check RPC rate limits. | Notify operations and checker operator. |
| RPC provider throttling | Rising `rateLimitHits`, `proposeThrottled`, `finalizeThrottled` | Reduce burst, adjust pacing, switch provider if needed. | Review provider capacity plan. |
| Payment scan broken | `paymentScanCanaryFailures` > 0 | Validate asset, chain, confirmations, and filter. | Investigate provider indexing or configuration drift. |
| Checker divergence | `checkerDivergences` increases | Compare evidence roots, check code versions, inspect scoring inputs. | Alert slashing committee if challenge window is open. |
| Slash proposal | New slash event | Verify evidence, freeze dependent services, preserve logs. | Committee decision required before action. |
| Slash executed | Reputation zeroed | Stop trusting the agent, reconcile stake distribution, update dashboards. | Post-incident review and stake accounting. |

Escalation workflow:
1. Automated alert fires based on metrics or health checks.
2. Watcher classifies divergence as actionable, expired, superseded, or closed.
3. First notification includes context: agent DID, proposed score, own score, factor deltas, evidence root comparison, and challenge window status.
4. Final warning fires near the end of the challenge window if no resolution occurred.
5. Human responders verify evidence, consult committee, and decide whether to reject or accept the proposal.

Communication protocols:
- Use a dedicated operations channel for automated alerts.
- Include checker hostname and commit information where available.
- Avoid sending raw private keys, RPC secrets, or admin tokens in messages.
- Keep a timeline of actions, including who acted and when.

**Section sources**
- [oracle/README.md:597-646](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L597-L646)
- [oracle/watcher.js:59-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher.js#L59-L77)
- [oracle/watcher-policy.js:114-143](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher-policy.js#L114-L143)
- [README.md:229-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L229-L267)

### Best Practices for Monitoring
- Prefer labeled Prometheus metrics over ad-hoc log parsing for alerting.
- Use `/health` for liveness and readiness checks.
- Scrape `/metrics` regularly and validate that every declared metric appears in exposition.
- Separate infrastructure alerts (RPC, storage, process) from protocol alerts (slash, divergence, proposal rejection).
- Avoid alerting on expected race outcomes such as `slot_taken`.
- Use the checker’s divergence endpoint as a secondary source of truth, not just a backup.
- Retain evidence-root data for post-mortem analysis.
- Run the watcher on a third host, separate from the checker and primary oracle.

False positive reduction:
- Do not alert on empty `/divergence` responses from a primary; it is expected.
- Treat `unavailable` canary verdicts differently from `failed`.
- Account for provider rate limits before escalating to protocol incidents.
- Correlate slash alerts with agent status and stake levels.
- Suppress repeated alerts for the same unresolved divergence until the window closes or the proposal changes.

Alert fatigue prevention:
- Group related metrics into runbooks rather than dozens of individual alerts.
- Use severity tiers: info, warning, critical.
- Add suppression windows for known maintenance or catch-up periods.
- Require human confirmation before public-facing escalations.
- Review alert effectiveness quarterly and remove low-signal alerts.

**Section sources**
- [oracle/README.md:597-646](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L597-L646)
- [oracle/metrics.test.js:169-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.test.js#L169-L184)
- [oracle/metrics.test.js:276-301](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.test.js#L276-L301)

### Integration with Existing Monitoring Infrastructure
Prometheus:
- Scrape the oracle’s `/metrics` endpoint.
- Configure job labels for environment, operator role, and commit.
- Use PromQL to compute derived series such as epoch success rate and divergence rate.

Grafana:
- Build dashboards per the sections above.
- Use panels for health, metrics, and economic indicators.
- Link panels to runbooks and incident procedures.

Commercial solutions:
- Forward structured logs to a centralized logging platform.
- Export Prometheus metrics via remote write if supported.
- Map alerts to PagerDuty, Opsgenie, Slack, Discord, or Telegram using existing webhook integrations.

Existing Sigvara tooling:
- The watcher already supports webhook payloads and formats messages for common destinations.
- The oracle README documents reverse proxy exposure and which endpoints should remain internal.

**Section sources**
- [oracle/README.md:32-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L32-L45)
- [oracle/README.md:148-182](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L148-L182)
- [oracle/watcher-policy.js:114-143](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher-policy.js#L114-L143)

## Dependency Analysis
Monitoring depends on stable interactions between the oracle, chain RPC, checker, and watcher.

```mermaid
graph LR
RPC["Blockchain RPC Provider"] --> Index["oracle/index.js"]
Index --> Metrics["oracle/metrics.js"]
Index --> Store["Persistent State"]
Index --> Chain["oracle/chain.js"]
Checker["Checker Operator"] --> Divergence["/divergence"]
Watcher["oracle/watcher.js"] --> Divergence
Watcher --> Webhook["Webhook Destination"]
Metrics --> Prometheus["Prometheus"]
Prometheus --> Grafana["Grafana"]
```

**Diagram sources**
- [oracle/index.js:1-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L1-L22)
- [oracle/metrics.js:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L1-L10)
- [oracle/chain.js:79-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/chain.js#L79-L104)
- [oracle/watcher.js:59-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/watcher.js#L59-L77)
- [oracle/README.md:597-646](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L597-L646)

Potential coupling risks:
- If the RPC provider changes behavior, payment scans and score reads may fail silently unless monitored.
- If the checker runs slower than the challenge window, it misses proposals and produces misleading silence.
- If the watcher shares infrastructure with the checker, its silence cannot be trusted.
- If `/metrics` is scraped too aggressively, it adds load but does not expose sensitive data.

**Section sources**
- [oracle/README.md:597-646](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L597-L646)
- [oracle/chain.js:79-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/chain.js#L79-L104)

## Performance Considerations
Monitoring should not degrade the oracle:
- Scrape `/metrics` at a reasonable interval, such as 15–60 seconds.
- Avoid scraping `/evidence` or `/score` from monitoring tools; these are expensive read paths.
- Use Prometheus recording rules for heavy queries instead of repeated complex PromQL.
- Monitor evidence cache hit ratios; falling hit rates indicate increased chain load.
- Track badge RPC errors separately from general score RPC errors.
- Use chunked RPC reads and backoff policies already implemented in `chain.js`.

**Section sources**
- [oracle/metrics.js:32-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L32-L41)
- [oracle/metrics.js:296-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L296-L313)
- [oracle/chain.js:79-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/chain.js#L79-L104)

## Troubleshooting Guide
Common symptoms and diagnostics:

| Symptom | Likely Cause | Diagnostic Step | Resolution |
|---|---|---|---|
| `/health` returns 503 | State path unwritable, last persist failed, or stale epoch | Check `storeWritable`, `statePersisted`, `lastSuccessfulEpochMs` | Fix volume mount, free disk space, investigate epoch failure. |
| Epochs failing repeatedly | RPC error or agent fetch failure | Inspect `epochsFailed`, epoch logs, RPC errors | Retry provider, reduce burst, check contract addresses. |
| Payment scan credited nothing | Wrong asset, wrong chain, or broken filter | Check `paymentScanCanaryFailures` and scan config | Correct `PAYMENT_ASSET`, chain, and confirmations. |
| Checker reports divergences | Different evidence or different scoring inputs | Compare `ownEvidenceRoot` and `proposedEvidenceRoot` | Align operators, fix scanner, or escalate to committee. |
| Proposals throttled | RPC provider rate limit | Check `proposeThrottled` and `rateLimitHits` | Pace requests or upgrade provider tier. |
| Slash proposal pending | Challenge window open | Read on-chain slash state and challenge deadline | Wait, dispute, or execute depending on evidence. |

**Section sources**
- [oracle/README.md:71-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L71-L147)
- [oracle/metrics.js:256-284](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L256-L284)
- [oracle/index.js:419-439](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/index.js#L419-L439)
- [src/SigvaraStaking.sol:326-349](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L326-L349)

## Conclusion
Sigvara’s monitoring surface is centered on the oracle’s Prometheus metrics, health endpoint, checker-driven divergence detection, and on-chain slash mechanics. Effective operations require:
- Clear separation between infrastructure, protocol, and economic alerts.
- Strong reliance on `/health` and `/metrics` for automated detection.
- Use of the checker and watcher as integrity and escalation mechanisms.
- Careful handling of slash proposals and stake withdrawals.
- Structured logging with appropriate retention.
- Dashboards that make real-time protocol health visible without adding load.

When deployed correctly, this system makes oracle failures, evidence inconsistencies, slash events, and stake anomalies observable, actionable, and auditable.
## Appendices

### Key Metric Reference Summary
| Metric Family | Example Series | Alert Guidance |
|---|---|---|
| Epoch lifecycle | `sigvara_oracle_epochs_total{status="failed"}` | Alert on non-zero rate. |
| Proposal lifecycle | `sigvara_oracle_propose_total{result="error"}` | Investigate RPC and contract interaction. |
| Finalization lifecycle | `sigvara_oracle_finalize_total{result="error"}` | Check whether another party finalized first. |
| Attestation intake | `sigvara_oracle_attest_total{result="rejected_cooldown"}` | Monitor abuse patterns. |
| Payment evidence | `sigvara_oracle_payment_scan_canary_failures_total` | Alert immediately. |
| Checker integrity | `sigvara_oracle_checker_comparisons_total{verdict="diverged"}` | Escalate if challenge window open. |
| Committee action | `sigvara_oracle_proposals_rejected_total` | Alert on new rejections. |
| Economic state | `sigvara_oracle_skipped_unbonded_total` | Monitor stake withdrawals. |

**Section sources**
- [oracle/metrics.js:8-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L8-L81)
- [oracle/metrics.js:110-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/metrics.js#L110-L313)
- [oracle/README.md:148-182](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/README.md#L148-L182)
