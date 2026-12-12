# Monitoring & Alerting

<cite>
**Referenced Files in This Document**   
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [oracle/index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [oracle/metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [oracle/README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
- [oracle/watcher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js)
- [oracle/watcher-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js)
- [oracle/keeper.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js)
- [oracle/indexer.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js)
- [scripts/check-live.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs)
- [oracle/chain.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js)
- [src/SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [test/E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [test/SlashDrillFork.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillFork.t.sol)
- [docker-compose.oracle.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml)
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
- Two slash keepers that execute a slash once its deadline has passed, and alert on what they leave to a person.
- An outside check, `scripts/check-live.mjs`, run from GitHub Actions on a schedule, and a public status page at [sigvara.xyz/status](https://sigvara.xyz/status).
- On-chain staking and slashing logic that zeroes reputation and distributes slashed stake.

**Section sources**
- [overview.md:104-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L157)
- [oracle/README.md:1-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1-L14)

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
- [oracle/index.js:1-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L50)
- [oracle/metrics.js:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L10)
- [oracle/chain.js:232-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L232-L253)
- [oracle/watcher.js:74-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L74-L117)
- [oracle/watcher-policy.js:155-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L155-L201)
- [src/SigvaraStaking.sol:393-416](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L393-L416)

**Section sources**
- [oracle/index.js:1-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L50)
- [oracle/metrics.js:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L10)
- [oracle/README.md:33-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L33-L46)

## Core Components
This section maps the monitoring surface to concrete components.

| Area | What to Monitor | Source | Why It Matters |
|---|---|---|---|
| Oracle process health | Uptime, last successful epoch, store writability, state persistence, where the state was loaded from, the chain the RPC is on | `/health` (`stateSource`, `chainId`, `expectedChainId`), `sigvara_oracle_uptime_seconds`, `sigvara_oracle_last_successful_epoch_timestamp_seconds` | Detects stale scoring (two epoch intervals with no success, counted from process start until the first), volume mount failures, restart loops, a state file that was recovered from its backup, or an RPC on the wrong chain. |
| Epoch pipeline | Started/succeeded/failed epochs, propose attempts, finalize attempts | `sigvara_oracle_epochs_total`, `sigvara_oracle_propose_attempts_total`, `sigvara_oracle_finalize_attempts_total` | Shows whether the oracle is progressing through its scoring cycle. |
| Proposal outcomes | Success, error, slot taken, throttled | `sigvara_oracle_propose_total{result}`, `sigvara_oracle_propose_throttled_total` | Distinguishes normal proposal races from RPC/provider issues. |
| Finalization outcomes | Success, error, throttled | `sigvara_oracle_finalize_total{result}`, `sigvara_oracle_finalize_throttled_total` | Finalize is permissionless, so a proposal another party finalized first counts as `success`, on a checker only when the live score is dated the proposal's `proposedAt` and holds its factors (otherwise it counts neither). `error` is a finalize that failed with the proposal still pending, logged as `finalize failed:`. A throttled finalize counts in `sigvara_oracle_finalize_throttled_total`, and one refused for its fee or not seen mined in `sigvara_oracle_tx_refused_total`, each once and not as an error. After an error, a throttle or a refusal the agent waits for the next epoch ([index.js:1659-1673](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1659-L1673), [index.js:1966-1997](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1966-L1997)). |
| Refused reads | Agents left for the next epoch because a read made while scoring them was still refused after its retries | `sigvara_oracle_agents_held_by_throttled_read_total` | No proposal was sent for these agents, so they do not count as throttled proposals. Each is logged as `RPC throttled one of its reads; nothing sent, trying again next epoch` ([index.js:2468-2481](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2468-L2481)). A refused guard read is logged as an error and not counted here ([index.js:1911-1921](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1911-L1921)). |
| Attestation intake | Accepted, accepted but not saved (`accepted_not_durable`), rejected cooldown, rejected payment, other rejections | `sigvara_oracle_attest_total{result}` | Tracks abuse patterns and verification failures. A count of `accepted_not_durable` means the state file could not be written. |
| Write durability | Flags, resolves and links accepted but not saved | `sigvara_oracle_writes_not_durable_total` | A count above zero means the state file could not be written; the change is in memory only until a save works. |
| Payment evidence | Verified payments, RPC errors, scan counts, pulled payments, canary failures | `sigvara_oracle_payments_verified_total`, `sigvara_oracle_payment_rpc_errors_total`, `sigvara_oracle_payment_scans_total`, `sigvara_oracle_payments_pulled_total`, `sigvara_oracle_payment_scan_canary_failures_total` | Ensures the pull scanner is working and not silently missing settlements. |
| Payment chains | Scans completed and failed, epochs held back by a scan that is behind, each chain's mode, cursor and last scan | `sigvara_oracle_payment_chain_scans_total`, `sigvara_oracle_payment_chain_scan_errors_total`, `sigvara_oracle_epochs_held_by_payment_chain_total`, `/health` (`paymentChains`, `paymentChainHold`) | Without a payment chain configured, which is off by default, the counters stay at 0 and the `/health` fields are absent ([payment-chains.js:43-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L43-L45), [metrics.js:384-397](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L384-L397), [index.js:3564-3570](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3564-L3570)). In shadow, scoring carries on when a scan fails ([operations-runbook.md:752](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L752-L752)). A chain that is `on` and falls behind holds the epoch ([index.js:1705-1740](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1705-L1740)). |
| Checker agreement | Divergences vs agreements | `sigvara_oracle_checker_comparisons_total{verdict}` | Independent recomputation disagreement is a critical integrity signal. |
| Checker deferrals | Finalizes and empty slots left to the primary | `sigvara_oracle_checker_deferred_total{action}` | Counts only while the primary is not yet `CHECKER_GRACE_MINUTES` late; a checker whose own finalize or propose successes climb means the primary was late ([metrics.js:257-262](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L257-L262)). |
| Payer-outcome import | Outcomes imported from the other operator, refused, imports stopped early, and conflicting outcomes | `sigvara_oracle_payer_outcomes_imported_total`, `sigvara_oracle_payer_outcome_import_refused_total`, `sigvara_oracle_payer_outcome_import_errors_total`, `sigvara_oracle_payer_outcome_conflicts_total` | An outcome one operator holds and the other does not shows up as different evidence roots. Refused or conflicts climbing means a peer serves outcomes that fail this oracle's checks or differ from what it holds. |
| Payer negatives | Agents left unscored for a payer's "not delivered": due with its refunds not read, or starting to count before a proposal could land | `sigvara_oracle_agents_held_by_payer_negative_total`, `/health` (`payer_negative` in `paymentChainHold.reasons`) | An operator that never ran `PAYER_OUTCOMES=both` holds no negatives, so it stays at 0. These agents are not counted in `sigvara_oracle_epochs_held_by_payment_chain_total`. Without a payment chain configured `/health` has no `paymentChainHold`, and this counter and the log are the signal ([metrics.js:400-402](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L400-L402), [index.js:2538-2541](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2538-L2541), [index.js:3564-3570](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3564-L3570)). |
| External feeds | Flags received/resolved, links created, jobs reads/errors, score RPC errors | `sigvara_oracle_flags_total`, `sigvara_oracle_links_total`, `sigvara_oracle_jobs_reads_total`, `sigvara_oracle_score_rpc_errors_total` | Observes watchdog and ERC-8183 feed health. |
| Cache performance | Evidence cache hits/misses/evictions, badge requests/hits/RPC errors | `sigvara_oracle_evidence_cache_total`, `sigvara_oracle_badge_requests_total` | High miss rates increase chain load and latency. |
| Economic activity | Skipped unbonded agents | `sigvara_oracle_skipped_unbonded_total` | Signals stake changes. `sigvara_oracle_proposals_rejected_total` is still exposed but reads 0, since the oracle does not count committee rejections; read them from `ScoreRejected` events on `SigvaraReputation` ([metrics.js:265-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L265-L267), [SigvaraReputation.sol:231](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L231-L231)). |
| Transaction safety | Transactions refused for their fee, or sent and never seen mined | `sigvara_oracle_tx_refused_total{reason}` (`fee_cap`, `unconfirmed`) | Either one is a reason to look at the RPC. |
| Epoch fees | Charges taken, skipped, already paid, failed | `sigvara_oracle_fee_charges_total{result}` | `skipped` for long means proposals are being refused: look at the oracle's bond and the agents' status. |
| Operator authority | Pending proposals whose proposer lost its authority | `sigvara_oracle_proposals_stranded_total` | Nonzero after a key rotation is expected; otherwise an operator was removed with proposals in flight. |
| HTTP surface | Requests refused before routing, handlers that threw | `sigvara_oracle_http_refused_total{reason}` (`bad_target`, `handler_error`) | The second should stay at zero; either climbing means probing or a route bug. |
| Event index | Whether it polls, how far behind it is, how full it is | `index.sigvara.xyz/health` (`ok`, `behind`, `logs`, `maxLogs`, `full`, `lastError`) | It answers 503 when it has not polled for a few minutes, is more than 3,600 blocks behind, or is full. At `INDEX_MAX_LOGS` it stops reading on and keeps answering with what it has, and `check-live` fails from 80% full ([indexer.js:285-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L285-L304), [check-live.mjs:225-226](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L225-L226)). |
| Divergence watcher | When it last polled the checker | the checker's `/health` (`watcherSeenMs`), read by `scripts/check-live.mjs services` | The watcher alerts on changes only, so a stopped one looks like one with nothing to report. `check-live` fails once its last poll is 30 minutes old, or the checker has been up that long with none since it started ([check-live.mjs:187-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L187-L200), [index.js:4038-4039](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4038-L4039)). The status page holds the checker's row to the same rule ([status.js:45-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/status.js#L45-L54), [status.js:76-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/status.js#L76-L77)). |
| Slash execution | Pending slashes past their deadline, and what each keeper did | `scripts/check-live.mjs services`, each keeper's webhook alerts, `[keeper] run at block N: ...` in its log | `check-live` fails when a Pending slash is more than six hours past its deadline, unless it is held on purpose. It shares nothing with the keepers, so it is what notices when both are down ([check-live.mjs:345-366](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L345-L366), [operations-runbook.md:805-819](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L805-L819)). |
| Operator wallets | Each balance against its floor: the two operators, the publisher and both keepers | `wallets` in `deployments/5042002.json`, read by `scripts/check-live.mjs services` | A wallet with no gas stops proposing, finalizing or posting, so `check-live` fails when one is under its floor ([check-live.mjs:288-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L288-L304), [5042002.json:12-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/deployments/5042002.json#L12-L33)). |

**Section sources**
- [oracle/metrics.js:8-144](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L144)
- [oracle/metrics.js:173-492](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L492)
- [oracle/README.md:206-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L206-L245)

## Architecture Overview
The monitoring architecture spans four layers:

1. **Service layer:** The oracle process emits structured console logs and Prometheus metrics.
2. **Integrity layer:** A checker operator independently recomputes scores and records divergences.
3. **Alerting layer:** A watcher polls the checker’s divergence endpoint, classifies findings, and forwards alerts to webhooks. It reads each disputed agent's proposal one at a time, with retries, because a node can refuse a whole JSON-RPC batch over its limit ([watcher.js:228-247](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L228-L247)).
4. **Outside layer:** `scripts/check-live.mjs` runs from GitHub Actions on a schedule, from a place that shares no account, host or credential with what it watches. A failed run emails the repository owner, a second alert path beside the watcher. The status page at [sigvara.xyz/status](https://sigvara.xyz/status) holds the operators, the disagreements and the index's `/health` to the same limits, and does not read slashes or wallets ([live-checks.yml:3-6](https://github.com/RunTimeAdmin/Sigvara/blob/main/.github/workflows/live-checks.yml#L3-L6), [check-live.mjs:16-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L16-L28), [status.js:2-4](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/status.js#L2-L4)).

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
- [oracle/index.js:1104-1125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1104-L1125)
- [oracle/index.js:1544-1775](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1544-L1775)
- [oracle/index.js:2078-2251](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2078-L2251)
- [oracle/metrics.js:253-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L253-L267)
- [oracle/README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)
- [oracle/watcher.js:74-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L74-L117)

## Detailed Component Analysis

### Prometheus Metrics Collection
The oracle uses an in-memory counter/gauge registry and renders it as Prometheus text. Every metric name used by `inc()` or `set()` must be declared; otherwise it is silently dropped. Tests enforce this invariant.

Key metric families include:
- Process uptime and epoch timing.
- Epoch lifecycle: started, succeeded, failed.
- Proposal lifecycle: attempts, successes, errors, slot taken, throttled.
- Finalization lifecycle: attempts, successes, errors, throttled.
- Attestation intake: accepted, accepted but not saved (`accepted_not_durable`), rejected cooldown, rejected payment, rejected other.
- Write durability: flags, resolves and links taken while the state file could not be written (`sigvara_oracle_writes_not_durable_total`).
- Payment verification: verified payments, RPC errors, scans, pulled payments, refused credits, canary failures.
- Payment chains: scans completed, scans that could not complete, and epochs held back by a scan that was behind, wholly or for some agents ([metrics.js:384-397](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L384-L397)).
- Checker comparisons: diverged vs agreed.
- Payer-signed outcome import: imported, refused, stopped early, conflicts.
- `sigvara_oracle_proposals_rejected_total`, which the oracle never increments, so it reads 0. A committee rejection is the `ScoreRejected` event on `SigvaraReputation`.
- Transaction safety: transactions refused for their fee or never seen mined, epoch-fee charges, and proposals stranded behind a proposer that lost its authority.
- External inputs: flags, links, jobs, score RPC errors.
- Requests refused before routing, or ended by an unexpected error.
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
FinalizeOK --> |No| ClassifyFinalize{"Throttled / Fee Cap or Unconfirmed / Stranded / Other"}
ClassifyFinalize --> |Throttled| IncFinalizeThrottled["Increment finalizeThrottled<br/>(the agent waits for the next epoch)"]
ClassifyFinalize --> |Fee Cap or Unconfirmed| IncFinalizeRefused["Increment txCapped / txUnconfirmed<br/>(the agent waits for the next epoch)"]
ClassifyFinalize --> |Stranded| IncStranded["Increment proposalsStranded"]
ClassifyFinalize --> |Other| CheckPending["Re-read the slot"]
CheckPending --> |Still pending| IncFinalizeError["Increment finalizeErrors"]
CheckPending --> |Already finalized| IncFinalizeSuccess
CheckPending --> |Empty, live score differs, checker only| LogGone["Log it, count neither"]
DecideAction --> |Propose| IncProposeAttempts["Increment proposeAttempts"]
IncProposeAttempts --> TryPropose["Call proposeReputation()<br/>(proposeIfEmpty() in checker mode)"]
TryPropose --> ProposeOK{"Success?"}
ProposeOK --> |Yes| IncProposeSuccess["Increment proposeSuccesses"]
ProposeOK --> |No| ClassifyFailure{"Throttled / Slot Taken / Fee Cap or Unconfirmed / Error"}
ClassifyFailure --> |Throttled| IncProposeThrottled["Increment proposeThrottled"]
ClassifyFailure --> |Slot Taken| IncSlotTaken["Increment proposeSlotTaken"]
ClassifyFailure --> |Fee Cap or Unconfirmed| IncTxRefused["Increment txCapped / txUnconfirmed"]
ClassifyFailure --> |Error| IncProposeError["Increment proposeErrors"]
```

**Diagram sources**
- [oracle/index.js:1104-1125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1104-L1125)
- [oracle/index.js:1659-1673](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1659-L1673)
- [oracle/index.js:1950-1997](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1950-L1997)
- [oracle/index.js:2287-2332](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2287-L2332)
- [oracle/metrics.js:8-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L139)
- [oracle/metrics.js:180-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L180-L267)

**Section sources**
- [oracle/metrics.js:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L10)
- [oracle/metrics.js:146-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L146-L162)
- [oracle/metrics.js:173-492](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L492)
- [oracle/README.md:206-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L206-L245)

### Reputation Score Monitoring
Reputation is computed off-chain and anchored on-chain. Monitoring should track both the oracle’s internal computation and the on-chain outcome.

Important signals:
- `activeAgents`: number of agents the last epoch computed a score for, proposed or not, so a checker that proposes nothing still counts every agent it scored ([index.js:2076](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2076-L2076), [index.js:2576](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2576-L2576)).
- `lastSuccessfulEpochTimestampSeconds`: time since the last successful epoch.
- `proposalsRejected`: declared but not incremented by the oracle, so it reads 0. A committee rejection is the `ScoreRejected` event on chain.
- `checkerDivergences`: independent recomputation disagreement.
- `skippedUnbonded`: agents below minimum stake. Only agents that have bonded are read (ADR 0013), so a registration that never bonded is not counted.
- `proposalsStranded`: pending proposals whose proposer lost its authority (the contract will not finalize them); the primary replaces one with a fresh proposal and a checker takes over from it.

Operational guidance:
- Treat rising `epochsFailed` as immediate investigation.
- Treat sustained `checkerDivergences` as integrity risk.
- Use `checkerDivergences` and the watcher's alerts to catch a bad proposal before it becomes live, and `ScoreRejected` events to see the committee reject one.
- Use `skippedUnbonded` to detect stake withdrawals or insufficient bonding.

**Section sources**
- [oracle/metrics.js:141-144](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L141-L144)
- [oracle/metrics.js:265-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L265-L267)
- [oracle/metrics.js:274-282](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L274-L282)
- [oracle/metrics.js:470-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L470-L473)
- [oracle/index.js:1933-1938](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1933-L1938)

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
Pending --> Cancelled : "cancelSlash() / vetoSlash() / expireSlash()"
Disputed --> Executed : "resolveDispute(uphold), by the admin, after the challenge deadline and before the dispute expires"
Disputed --> Cancelled : "resolveDispute(reject) / expireDispute() / vetoSlash()"
Executed --> SlashedAgent : "zero reputation"
SlashedAgent --> [*]
```

**Diagram sources**
- [src/SigvaraStaking.sol:393-416](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L393-L416)
- [overview.md:268-297](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L268-L297)
- [test/E2E.t.sol:472-507](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L472-L507)
- [test/SlashDrillFork.t.sol:258-278](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillFork.t.sol#L258-L278)

This is the lifecycle on `main`. The admin Safe, not the committee, rules on a dispute and cannot uphold one before the challenge deadline or once it can be expired; the admin can also veto a pending or disputed slash, a slash nobody finishes can be lapsed by anyone 14 days after its deadline, and a dispute the admin never rules on can be expired after 14 days. After any dropped proposal the committee waits one challenge period before filing against the agent again. The Arc testnet contracts have followed this lifecycle since 26 October 2026, and the refusal of a late uphold since the staking upgrade of 28 October, with the admin a single EOA rather than a Safe.

Two slash keepers (`oracle/keeper.js`) have been live on Arc testnet since 5 November 2026, funded with 20 USDC each, and on 19 November 2026 the primary keeper executed its first slash, against one of the simulation's ring agents, in [this transaction](https://explorer.testnet.arc.io/tx/0x801de41e50e7113b23c942265feea145d56f53cae6d8f483c85f9c2d14633337). Each alerts by webhook on an execution, a slash that is refused, a send that did not go out or did not confirm, a dispute, a lapse, low gas, half an hour stuck behind a pending transaction of its own, and six failed runs in a row, raised again each day they go on, after which the next run that finishes sends `The slash keeper is running again` ([keeper.js:222-224](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L222-L224), [keeper.js:245-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L245-L255), [keeper.js:266-284](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L266-L284)). They stop at the lapse and never call `expireSlash` or `expireDispute`, so those stay a person's decision ([operations-runbook.md:785-793](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L785-L793), [operations-runbook.md:812-815](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L812-L815), [operations-runbook.md:832-833](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L832-L833)).

Recommended alert categories:
| Event | Severity | Condition | Response |
|---|---|---|---|
| Slash proposal initiated | Critical | New slash proposal detected | Verify evidence, notify committee, check agent status. |
| Slash dispute opened | High | Proposal enters disputed state | Preserve evidence, prepare defense or mitigation. |
| Slash vetoed or lapsed | High | `SlashVetoed` event, or `SlashCancelled` emitted by `expireSlash` or `expireDispute` | Confirm the agent was reinstated if it is still bonded, and note the cooldown before the committee can file again. |
| Slash executed | Critical | Agent status becomes slashed and reputation is zeroed | Freeze affected integrations, review stake distribution, update dashboards. `SlashExecuted` carries `burned` and `toVictim` only; an indexer that decoded the old event sees a new topic since the 2 November 2026 staking upgrade. |
| Stake withdrawal near minimum | Warning | Active agent approaching `minimumStake` | Notify operator, warn about slash exposure. |
| Queued withdrawal swept | High | Slash execution removes queued withdrawal amount | Confirm slash correctness, reconcile claimable balances. |

**Section sources**
- [src/SigvaraStaking.sol:393-416](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L393-L416)
- [test/E2E.t.sol:472-507](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L472-L507)
- [test/SlashDrillFork.t.sol:258-278](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillFork.t.sol#L258-L278)
- [overview.md:268-328](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L268-L328)

### Oracle Failure Detection
The oracle distinguishes between transient provider failures and protocol-level failures.

Critical failure signals:
- `epochsFailed` increases.
- `/health` returns 503.
- `sigvara_oracle_tx_refused_total` rises: a fee cap tripped, or a transaction was sent and never seen mined, even after one replacement.
- `stateSource` on `/health` reads anything but `file` after a restart.
- `paymentScanCanaryFailures` increases.
- `paymentScanRefused` increases.
- `paymentChainScanErrors` or `epochsHeldByPaymentChain` rises, with a payment chain configured ([metrics.js:77-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L77-L81)).
- `proposeThrottled`, `finalizeThrottled` or `agentsHeldByThrottledRead` rises sharply.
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
- [oracle/README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [oracle/metrics.js:374-457](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L374-L457)
- [oracle/index.js:1104-1125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1104-L1125)
- [oracle/index.js:1330-1360](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1330-L1360)

**Section sources**
- [oracle/README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [oracle/metrics.js:374-457](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L374-L457)
- [oracle/index.js:1330-1360](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1330-L1360)

### Log Aggregation Strategy
The oracle writes structured console logs prefixed with `[oracle]`. These logs describe:
- Epoch lifecycle.
- Agent filtering (slashed, uncovered, unbonded).
- Proposal/finalization outcomes.
- Payment scan results.
- Divergence detection.
- Rate limiting and RPC retries.
- Flag and outcome writes, each with the name of the credential that made it: `flag raised on <didHash> by <name> (now <count>)`, `<n> flag(s) cleared on <didHash> by <name>`, and `outcome success on <didHash> for <txHash> by <name>` (or `failure`, and with no `for` part when payment verification is off), so the flags and outcomes a leaked token filed can be found ([index.js:3993-3997](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3993-L3997), [index.js:4187](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4187), [index.js:4234](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4234)). A `/link` or `/epoch` call is not logged with its caller, and a payer-signed outcome, which needs no credential, gets no such line.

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
- [oracle/index.js:1104-1125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1104-L1125)
- [oracle/index.js:1544-1775](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1544-L1775)
- [oracle/index.js:1933-1938](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1933-L1938)
- [oracle/index.js:2219-2251](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2219-L2251)
- [oracle/chain.js:232-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L232-L253)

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
- Proposals rejected by committee, read from `ScoreRejected` events; `sigvara_oracle_proposals_rejected_total` reads 0.
- Checker divergences vs agreements.
- Slash proposal and execution events.
- Stake withdrawal queue changes.

Grafana integration recommendations:
- Add the oracle host as a Prometheus target.
- Create panels using metric families documented in `metrics.js`.
- Use labels such as `status="started"` and `result="success"` to avoid ambiguous queries.
- Set recording rules for derived series like epoch success rate and divergence rate.

**Section sources**
- [oracle/README.md:206-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L206-L245)
- [oracle/metrics.js:173-492](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L492)
- [docker-compose.oracle.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml)

### Incident Response Procedures
Incidents fall into several categories:

| Category | Trigger | Immediate Action | Escalation |
|---|---|---|---|
| Oracle down | `/health` 503 or no scrape | Restart container, check volume mount, verify RPC URL. | Page on-call if not recovered within 5 minutes. |
| Stale scoring | Last successful epoch older than 2× epoch interval (counted from process start if none has completed) | Inspect epoch logs, check RPC rate limits, and whether the RPC is on the expected chain with a clock close to the host's. | Notify operations and checker operator. |
| RPC provider throttling | Rising `rateLimitHits`, `proposeThrottled`, `finalizeThrottled`, `agentsHeldByThrottledRead` | Reduce burst, adjust pacing, switch provider if needed. | Review provider capacity plan. |
| Payment scan broken | `paymentScanCanaryFailures` > 0 | Validate asset, chain, confirmations, and filter. | Investigate provider indexing or configuration drift. |
| Checker divergence | `checkerDivergences` increases | Compare evidence roots, check code versions, inspect scoring inputs. | Alert slashing committee if challenge window is open. |
| Checker not checking | Watcher alert `the checker is not checking`: checker unreachable, reporting itself not ok (a `/health` that answers 503 counts here, not as unreachable), its divergence list unreadable, not a checker, too slow to see proposals, or no epoch completed within `MAX_SILENCE_MINUTES`. It pages when the checker stops checking and again whenever the cause changes, not on every poll ([watcher.js:160-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L160-L193), [watcher-policy.js:76-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L76-L125)) | Check the checker's host, RPC and `/health`. Until it clears, an empty divergence list means nothing was looked at. The disputes the checker still lists are relayed whatever the alert says, each re-read on chain first; only a list that cannot be read, or is not a checker's, has nothing to relay ([watcher.js:208-212](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L208-L212)). | Notify the checker operator. |
| Checker list cut short | Watcher alert `the checker has more disputes than its list shows`: `/divergence` says `truncated: true`, so its list holds only the newest 100 of its `total` records. Paged once each time the list becomes cut short ([watcher.js:214-226](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L214-L226)) | Read each agent that matters at the checker's `/divergence/<didHash>`: the watcher does not check a dispute among the older records. | Notify the checker operator. |
| Credit removed | Watcher alert `the checker found a credit the chain no longer holds`: the checker's `/health` reports more `creditsRemoved` than the last poll. Paged once per new count, and once more after a watcher restart ([watcher.js:195-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L195-L206)) | Follow runbook section 9 ([operations-runbook.md:911-937](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L911-L937)). | Notify both operators. |
| Watcher stopped | `check-live` fails with `checker: the watcher last polled it N minutes ago`, or with `no watcher has polled it in the N minutes since it started`: the checker's `/health` shows no poll from the watcher for 30 minutes ([check-live.mjs:187-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L187-L200)) | Read the watcher's log and restart it on its host (`docker compose -f docker-compose.watcher.vps.yml up -d`). Until it polls again, its silence means nothing. | Notify whoever runs the watcher. |
| Watcher failing | Watcher alert after three polls in a row fail. A poll fails when a disputed agent's proposal could not be read, after the agents it could read have alerted ([watcher.js:286-289](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L286-L289)) | Check the watcher's own RPC and the checker URL. Until it clears, silence means nothing. | Notify whoever runs the watcher. |
| Slash proposal | New slash event | Verify evidence, freeze dependent services, preserve logs. | A decision is needed before action: the committee files and can cancel, and on `main` the admin rules on a dispute and can veto. |
| Slash executed | Reputation zeroed | Stop trusting the agent, reconcile stake distribution, update dashboards. | Post-incident review and stake accounting. |
| Slash overdue | `check-live` fails: a Pending slash is more than six hours past its deadline and not held on purpose | Read each keeper's log and `docker ps` on its host. | Both keepers are down, out of gas or refused: follow `docs/operations-runbook.md`, section 7, with most of the 14 days left. |
| Wallet under its floor | `check-live` fails: a wallet in `deployments/5042002.json` is below its `minUsdc` | Send it testnet USDC. | Follow "Gas" in `docs/operations-runbook.md`. |

Escalation workflow:
1. Automated alert fires based on metrics or health checks.
2. Watcher classifies divergence as actionable, expired, superseded, or closed.
3. First notification names the agent (its 32-byte hash), the proposed total, the checker's total, the factors that differ and how long is left to reject it, counted to the proposal's own deadline (`finalizableAt`). The evidence roots are in the checker's divergence record, not in the alert.
4. A final warning, `LAST CALL`, fires once the proposal is still open with `FINAL_WARNING_MINUTES` (60 by default) or less left. The watcher keeps each dispute it has paged, with the checker's record of it, and re-reads that proposal on chain every poll, so the last call goes out whatever the checker lists by then, or whether it answers at all. A dispute first seen inside that final window gets one page, not two. Each dispute is paged once even when `/divergence` lists it several times, and is forgotten once its proposal is closed, superseded or expired. That record is held in memory, so after a restart anything still open is paged again. Polls run one at a time: a tick that comes while a poll is still running is skipped ([watcher.js:87-91](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L87-L91), [watcher.js:228-276](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L228-L276), [watcher.js:324-336](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L324-L336), [watcher-policy.js:126-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L126-L170)).
5. Human responders verify evidence, consult committee, and decide whether to reject or accept the proposal.

Communication protocols:
- Use a dedicated operations channel for automated alerts.
- Include checker hostname and commit information where available.
- Avoid sending raw private keys, RPC secrets, or admin tokens in messages.
- The watcher builds its divergence alerts only from fields it can check (a 32-byte hash, a fixed list of factor names, figures rendered as numbers). Discord alerts switch mentions off and Slack alerts are escaped, so text that arrives from the checker cannot ping a channel. Alerts and logs give a failed read in the node's own words (`wordsOf` in `log-spans.js`) with any URL removed, and say that a checker did not return JSON without repeating what it sent ([watcher.js:82-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L82-L85), [watcher.js:107-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L107-L117), [log-spans.js:13-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/log-spans.js#L13-L16)).
- Keep a timeline of actions, including who acted and when.

**Section sources**
- [oracle/README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)
- [oracle/watcher.js:74-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L74-L117)
- [oracle/watcher-policy.js:155-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L155-L201)
- [overview.md:268-328](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L268-L328)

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
- Do not alert on the 404 a primary gives for `/divergence`; it is expected. (A watcher pointed at a primary reports it as a misconfiguration, because an empty list there would read as "checked, found nothing".)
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
- [oracle/README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)
- [oracle/metrics.test.js:169-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L169-L184)
- [oracle/metrics.test.js:276-301](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.test.js#L276-L301)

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
- [oracle/README.md:33-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L33-L46)
- [oracle/README.md:206-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L206-L245)
- [oracle/watcher-policy.js:155-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L155-L201)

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
- [oracle/index.js:1-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L50)
- [oracle/metrics.js:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L10)
- [oracle/chain.js:232-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L232-L253)
- [oracle/watcher.js:74-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L74-L117)
- [oracle/README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)

Potential coupling risks:
- If the RPC provider changes behavior, payment scans and score reads may fail silently unless monitored.
- If the checker runs slower than the challenge window, it misses proposals and produces misleading silence.
- If the watcher shares infrastructure with the checker, its silence cannot be trusted.
- If `/metrics` is scraped too aggressively, it adds load but does not expose sensitive data.

**Section sources**
- [oracle/README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)
- [oracle/chain.js:232-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L232-L253)

## Performance Considerations
Monitoring should not degrade the oracle:
- Scrape `/metrics` at a reasonable interval, such as 15–60 seconds.
- Avoid scraping `/evidence` or `/score` from monitoring tools; these are expensive read paths.
- Use Prometheus recording rules for heavy queries instead of repeated complex PromQL.
- Monitor evidence cache hit ratios; falling hit rates indicate increased chain load.
- Track badge RPC errors separately from general score RPC errors.
- Use chunked RPC reads and backoff policies already implemented in `chain.js` and `read-retry.js`. A log read a node refuses for its size is asked for in halves (`log-spans.js`).

**Section sources**
- [oracle/metrics.js:54-63](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L54-L63)
- [oracle/metrics.js:475-492](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L475-L492)
- [oracle/chain.js:232-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L232-L253)

## Troubleshooting Guide
Common symptoms and diagnostics:

| Symptom | Likely Cause | Diagnostic Step | Resolution |
|---|---|---|---|
| `/health` returns 503 | State path unwritable, last persist failed, or stale epoch | Check `storeWritable`, `statePersisted`, `lastSuccessfulEpochMs`, `timeSinceLastEpochMs`, and the log for a failed save's error | Fix volume mount, free disk space, investigate epoch failure. |
| Epochs failing repeatedly | RPC error, agent fetch failure, an RPC on a chain other than `EXPECTED_CHAIN_ID`, or a chain clock far from the host's | Inspect `epochsFailed`, epoch logs, RPC errors | Retry provider, reduce burst, check contract addresses, `EXPECTED_CHAIN_ID` and the host's clock. |
| Payment scan credited nothing | Wrong asset, wrong chain, or broken filter | Check `paymentScanCanaryFailures` and scan config | Correct `PAYMENT_ASSET`, chain, and confirmations. |
| A payment scan logs `holds more transfers to <address> than one answer takes; passed over` | One address had more transfers in one block than one answer from the node can carry | Look at that block on the explorer: a run of zero-value transfers to one agent means someone filled it | Nothing to fix in the oracle: the scan went on, and only that agent's payments in that block went uncredited ([payment-scan.js:442-447](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L442-L447)). |
| A payer negative logs `hold more matching transfers than one answer takes; read as holding no refund` | Its refund read met a block no answer can hold | The same look at the block | Nothing to fix in the oracle: the read went on and took that block as holding no refund ([index.js:587-592](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L587-L592)). |
| `payment chain <id> scan failed` in the log, and `sigvara_oracle_payment_chain_scan_errors_total` rising | The chain's RPC is down or refusing. A range the node refuses for its size is halved, so a dense range alone should not stop a scan. `(rpc -32005)` or similar repeating at one block may be a refusal worded in a way `oracle/log-spans.js` does not know | Read `paymentChains` on `/health`, and check that `lastBlockTs` moves between epochs | In shadow, scoring carries on and the next epoch resumes from the last block saved. Lowering `CHUNK` gets it past the range in the meantime ([operations-runbook.md:744-758](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L744-L758)). |
| `scoring nothing this epoch` naming a payment chain or the scored chain's payment scan, or `agent(s) left unscored` | A scan of a chain that is `on` has not passed its delay, or the scored chain's scan is too far behind for a proposal to land in time. A chain in shadow never holds an epoch | Read `paymentChainHold` on `/health`: `chains` when the whole epoch was held, which also counts as failed, or `agents` when agents were left unscored while it ran, with `reasons` saying why (`scan_behind`, `payer_negative` or `write_budget`). Agents held for a scan behind count in `sigvara_oracle_epochs_held_by_payment_chain_total`, and that epoch counts as failed only when every agent it would have scored was held for a scan behind, a payer's negative or a full ledger. `paymentChainHold` is cleared as each epoch starts, so it describes the latest one | Fix that chain's RPC; the next epoch scores once the scan has caught up ([index.js:1705-1740](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1705-L1740), [index.js:2534-2575](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2534-L2575), [index.js:1546-1547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1546-L1547), [payment-chains.js:438-459](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L438-L459)). |
| `agent(s) left unscored for a payer's negative`, or `sigvara_oracle_agents_held_by_payer_negative_total` rising | A payer's "not delivered" is due and this operator has not finished reading the agent's refunds, or, on the primary, it starts to count before a proposal could land | The agent's own line says which: `a payer negative is due and its refunds are not read yet` or `a payer negative starts to count before a proposal could land`. `could not read refunds for` gives the RPC error, and `this epoch's time for reading them is spent` means the 10 minutes all refund reads share ran out. `paymentChainHold.reasons` includes `payer_negative` | Fix the RPC of the payment's chain. Each read goes on from where the last stopped, and a run of these for one agent means its refund read cannot keep up ([index.js:516-621](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L516-L621), [index.js:2034-2051](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2034-L2051), [metrics.js:82-84](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L82-L84)). |
| `payer negative(s) not read for refunds this epoch`, or `sigvara_oracle_payer_negatives_unread_total` rising | More held negatives than an epoch's ten minutes of refund reads reach | Whether the count falls by the next epoch: the most urgent are read first [index.js:516-617](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L516-L617) | A steady rise means the queue grows faster than the reads: check the RPC's pace for that chain. |
| `REMOVED credit` in the log, `sigvara_oracle_credits_removed_total` rising, `creditsRemoved` above 0 in `/health`, or the watcher's `the checker found a credit the chain no longer holds` | A credited transaction is no longer where it was credited, read once its block was final: the chain replaced a final block | Compare `removed` in both operators' `/evidence/<didHash>` ([index.js:3388-3402](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3388-L3402)) | Treat it as a chain incident: raise the confirmation settings on both operators, and tell the committee if a proposal or a slash rests on it ([operations-runbook.md:911-937](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L911-L937)). |
| `credit(s) not read again this epoch`, or `sigvara_oracle_credits_not_reread_total` rising | The re-read ran out of time, or a read did not settle a credit (an RPC error, a block without its list). Those credits still count | Whether it falls by the next epoch | After an upgrade the backlog takes an epoch or two, longer behind a rate-limited RPC; a steady rise after that means the scored chain's RPC is failing. |
| Checker reports divergences | Different evidence or different scoring inputs | Compare `ownEvidenceRoot` and `proposedEvidenceRoot`, and read `evidenceMatchesProposal`: true means the checker scored exactly the proposal's evidence, so a remaining difference is arithmetic | Align operators, fix scanner, or escalate to committee. |
| A payer-signed outcome on one operator only for more than two hours | The import is failing, stalled, or refused it | Read the `payer outcomes from` log lines and the import counters; run `node scripts/check-live.mjs outcomes` | Follow `docs/operations-runbook.md`, section 2. |
| Proposals throttled | RPC provider rate limit | Check `proposeThrottled` and `rateLimitHits` | Pace requests or upgrade provider tier. |
| `index.sigvara.xyz/health` fails, or the explorer pages say the event index did not answer | The index's RPC key revoked or out of credits, the poll lagging, the index full, or the container down | Read `lastError`, `behind` and `full` on `/health`, then `docker logs sigvara-index`; `node scripts/check-live.mjs services` checks it on the live-checks schedule | Follow `docs/operations-runbook.md`, section 4. |
| The explorer pages fall back because a history takes more than 20 `/events` answers (`the event index has more than 20 pages for this history`), `/health` says `full: true`, or `check-live` says `index: holds N of at most M logs` | The history has outgrown the pages' 20 answers of up to 5,000 logs, or the index holds `INDEX_MAX_LOGS` logs (100,000 by default, which fits the 256 MB `mem_limit`), or more than 80% of them | Read `logs`, `maxLogs` and `full` on `index.sigvara.xyz/health` | A full index stops reading on and keeps answering with what it has, and the pages read the rest from the chain. Raise `INDEX_MAX_LOGS` and `mem_limit` together, by about 2 MB per thousand logs, and restart. That does not change the pages' 20 answers: settle what `docs/event-index.md` lists as not bounded before the index serves a much larger history ([explorer.js:33-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L33-L34), [explorer.js:532](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L532-L532), [event-index.md:54-61](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L54-L61), [docker-compose.indexer.vps.yml:56](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.indexer.vps.yml#L56-L56)). |
| `/events` answers 429, `too many new questions; try again in a minute` | A client has had 120 new answers in a minute; an answer already in the cache does not count. With `TRUSTED_PROXIES` unset, everyone behind the proxy shares that limit | Read `TRUSTED_PROXIES` in the index's `.env` | Keep it at the proxy network's subnet ([indexer.js:325-328](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L325-L328), [operations-runbook.md:407-411](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L407-L411)). |
| `the ERC-8004 link scan has not reached block N, today's snapshot`, or `scoring nothing this epoch` | The link scan is behind, its logs cannot be listed, or the registry's chain cannot be read (only with `EXTERNAL_LINK_FROM_BLOCK` set) | Read the epoch log, and compare `linkScanState.cursor` in the two operators' state files | Follow `docs/operations-runbook.md`, section 3, "ERC-8004 links made on chain". |
| `[publisher] posting blocked: ...` | A live gate failed: the `agentWallet` changed, the signer is not answering or signs as another address, the balance is under the floor, or a transaction is pending | `docker logs sigvara-publisher` on the primary's host | Follow `docs/operations-runbook.md`, section 5. A pending transaction that never settles needs a look by hand. |
| `The ERC-8004 publisher has failed N runs in a row`, by webhook | Six runs in a row have had a problem: the feedback or validation pass failed, or in live mode a gate blocked posting or answering. It is raised again each day while that goes on, and the run that ends it sends `The ERC-8004 publisher is running again` | `docker logs sigvara-publisher`, which has every alert whether `WEBHOOK_URL` is set or not | Follow `docs/operations-runbook.md`, section 5 ([publisher.js:602-643](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L602-L643), [operations-runbook.md:539-542](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L539-L542)). |
| Slash proposal pending | Challenge window open | Read on-chain slash state and challenge deadline | Wait, dispute, or execute depending on evidence. |
| `slashes: ... hours past its deadline and nobody has executed it` from `check-live` | Both keepers are down, out of gas or refused it | `docker ps` and `docker logs sigvara-keeper` on each keeper's host | Follow `docs/operations-runbook.md`, section 7. |
| `[keeper] run at block N: ...` counts `refused`, `failed`, `blocked` or `lapsed` | `refused` with `ReporterNotAuthorized`: the reporter has left the committee. `failed`: it reverted, the fee is above `KEEPER_MAX_FEE_GWEI` or the gas above `KEEPER_MAX_GAS`, or it was sent with no receipt. The webhook says `did not send an execution` when a fee or gas cap, or a fee or gas read that failed, stopped it before the transaction was sent, and `did not confirm an execution` otherwise ([keeper.js:266-270](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L266-L270), [keeper.js:299-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L299-L309)). `blocked`: a transaction of its own is pending. After 30 minutes of runs that find it blocked, the webhook warns that it is stuck, and again a day later if it still is ([keeper.js:245-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L245-L255)). `lapsed`: nobody executed it for a fortnight | `docker logs sigvara-keeper`, and look the transaction up | A current committee member can `cancelSlash` a refused one, or it lapses. A failed one is tried again every run. A lapsed one is a person's decision: execute by hand, or `expireSlash` ([operations-runbook.md:821-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L821-L830)). |
| `wallets: <name> ... under its floor` from `check-live` | A wallet in `deployments/5042002.json` has fallen below its `minUsdc` | Read the balances `check-live` logs | Send it testnet USDC ([operations-runbook.md:39-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L39-L43)). |

**Section sources**
- [oracle/README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [oracle/metrics.js:374-457](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L374-L457)
- [oracle/index.js:1330-1360](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1330-L1360)
- [src/SigvaraStaking.sol:393-416](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L393-L416)
- [oracle/publisher.js:602-643](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L602-L643)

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
| Finalization lifecycle | `sigvara_oracle_finalize_total{result="error"}` | The finalize failed and the proposal is still pending; the `finalize failed:` log line gives the reason. A proposal another party finalized first counts as `success`. |
| Attestation intake | `sigvara_oracle_attest_total{result="rejected_cooldown"}` | Monitor abuse patterns. |
| Attestation durability | `sigvara_oracle_attest_total{result="accepted_not_durable"}` | Alert on any increase: the state file cannot be written. Fix the volume or free disk space; `/health` is 503 meanwhile. |
| Write durability | `sigvara_oracle_writes_not_durable_total` | Alert on any increase: a flag, resolve or link was taken while the state file cannot be written. Fix the volume or free disk space; `/health` is 503 meanwhile. |
| Payment evidence | `sigvara_oracle_payment_scan_canary_failures_total` | Alert immediately. |
| Payment chains | `sigvara_oracle_epochs_held_by_payment_chain_total` | A run of them means that chain's RPC, or the scored chain's, needs a look ([index.js:1733-1737](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1733-L1737), [metrics.js:77-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L77-L78)). |
| Checker integrity | `sigvara_oracle_checker_comparisons_total{verdict="diverged"}` | Escalate if challenge window open. |
| Committee action | `ScoreRejected` events on `SigvaraReputation` | Alert on new rejections. `sigvara_oracle_proposals_rejected_total` reads 0: the oracle does not count them. |
| Economic state | `sigvara_oracle_skipped_unbonded_total` | Monitor stake withdrawals. |
| Transaction safety | `sigvara_oracle_tx_refused_total{reason}` | Look at the RPC when either reason climbs. |
| Epoch fees | `sigvara_oracle_fee_charges_total{result="skipped"}` | Proposals are being refused; check the oracle's bond and the agents' status. |
| Payer-outcome import | `sigvara_oracle_payer_outcome_conflicts_total` | Investigate any increase: a peer serves a different outcome for a payment this oracle holds one for (`docs/operations-runbook.md`, section 3). |

**Section sources**
- [oracle/metrics.js:8-144](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L144)
- [oracle/metrics.js:173-492](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L492)
- [oracle/README.md:206-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L206-L245)
