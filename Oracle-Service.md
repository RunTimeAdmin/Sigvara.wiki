# Oracle Service

<cite>
**Referenced Files in This Document**
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [http-helpers.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [docker-compose.oracle.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/docker-compose.oracle.yml)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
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
This document describes Sigvara’s off-chain oracle service that computes normalized reputation scores for agents and anchors them on chain. The service exposes a small REST API for attestation submission, score preview, evidence retrieval, health checks, metrics, and operator controls. Internally it coordinates chain interaction, optional payment scanning, scoring computation, persistent state, and Prometheus-style metrics. It also supports a checker mode where a second operator independently recomputes pending scores and reports divergences to the slashing committee.

The oracle is designed so that anyone can audit its outputs: it publishes Merkle roots over the evidence used to compute each score, and serves the underlying events with proofs.

**Section sources**
- [README.md:1-13](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1-L13)
- [architecture.md:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L10)

## Project Structure
The oracle is a Node.js application built around a single HTTP server entry point and several focused modules:

- `index.js` — HTTP server, configuration, route handlers, epoch scheduler, and orchestration of chain, payments, scoring, store, cache, badge, jobs, and metrics.
- `http-helpers.js` — JSON helpers, bearer-token authentication, body parsing, rate limiting, client identification, and startup policy checks.
- `scoring.js` — Pure functions computing the six-factor reputation score.
- `epoch-policy.js` — Epoch scheduling validation, primary/checker decision logic, divergence comparison, and chunked mapping utilities.
- `store.js` — Persistent JSON-backed state for attestations, flags, links, cooldowns, payment events, scan checkpoints, and divergences.
- `metrics.js` — In-memory Prometheus counters and gauges exposed at `/metrics`.
- Supporting modules referenced by the entry point include chain interaction, external ERC-8004 integration, payment scanning, Merkle tree utilities, response caching, badge generation, job registry reading, and payment accounting.

```mermaid
graph TB
Client["Client"] --> HTTP["HTTP Server<br/>index.js"]
HTTP --> Helpers["Auth & Rate Limiting<br/>http-helpers.js"]
HTTP --> Store["Persistent State<br/>store.js"]
HTTP --> Scoring["Score Computation<br/>scoring.js"]
HTTP --> EpochPolicy["Epoch Decisions<br/>epoch-policy.js"]
HTTP --> Metrics["Prometheus Metrics<br/>metrics.js"]
HTTP --> Chain["Chain Interaction"]
HTTP --> Payments["Payment Accounting"]
HTTP --> External["ERC-8004 External Score"]
HTTP --> Jobs["ERC-8183 Job Registry"]
HTTP --> Cache["Response Cache"]
HTTP --> Badge["Badge Generator"]
HTTP --> PaymentScan["Payment Scanner"]
```

**Diagram sources**
- [index.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L60)
- [http-helpers.js:1-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L1-L16)
- [scoring.js:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L1-L8)
- [epoch-policy.js:1-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L1-L15)
- [store.js:1-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1-L12)
- [metrics.js:1-5](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L5)

**Section sources**
- [index.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L60)
- [package.json:1-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L19)

## Core Components
- HTTP server and routing: The entry point configures environment variables, initializes chain and external integrations, loads persistent state, and exposes endpoints such as `/health`, `/metrics`, `/attest`, `/flag`, `/flag/resolve`, `/link`, `/score/:didHash`, `/evidence/:didHash`, `/badge/:address.svg`, `/jobs/:address`, `/epoch`, and `/divergence`.
- Authentication: Bearer tokens are loaded from `ORACLE_ADMIN_TOKEN` and named `ORACLE_TOKEN_<NAME>` values. Tokens are compared using constant-time comparison, and callers are attributed by name.
- Rate limiting: A fixed-window limiter protects write endpoints and read endpoints behind a reverse proxy. The limiter key is derived from socket address or the last `X-Forwarded-For` entry when connections arrive via loopback.
- Persistence: Attestation counts, flag timestamps, agent links, cooldowns, payment events, deduplication keys, divergences, and scan checkpoints are persisted to a mounted volume. Writes use atomic temp-file plus rename plus fsync.
- Metrics: Prometheus-format exposition includes epoch lifecycle, proposal/finalization outcomes, attestations, flags, links, badges, jobs, payment scans, throttling, and evidence cache statistics.

**Section sources**
- [index.js:36-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L71-L190)
- [http-helpers.js:40-92](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L41-L93)
- [http-helpers.js:122-196](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L125-L341)
- [store.js:271-299](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L480-L516)
- [metrics.js:8-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L91)

## Architecture Overview
Sigvara sits on top of ERC-8004 identity and feedback. The oracle consumes multiple signals:

- Payment-backed attestations: Success or failure tied to an on-chain settlement.
- On-chain payment scanning: Optional pull-based discovery of transfers to registered agents.
- Flags: Community watchdog penalties.
- ERC-8004 feedback: Cross-protocol trust signal for linked identities.
- Counterparty standing: Payer reputation influences propagation.
- Tenure: Activity span weighted by recency.

The oracle proposes a computed score and Merkle root to `SigvaraReputation`; after a challenge window, it finalizes. Two operators may run: a primary proposing and finalizing, and a checker auditing proposals and reporting divergences.

```mermaid
graph TB
subgraph Sources["Signal Sources"]
CA["CounterAudit<br/>Attestations"]
WD["Watchdog<br/>Flags"]
CH["Chain<br/>Transfers"]
EREP["ERC-8004<br/>Feedback"]
end
subgraph Oracle["Oracle Service"]
API["REST API"]
Scan["Payment Scanner"]
Score["Scorer"]
Store["State Store"]
Metrics["Metrics"]
end
subgraph Contracts["On-Chain"]
REP["SigvaraReputation"]
STAKING["SigvaraStaking"]
end
CA --> API
WD --> API
CH --> Scan
EREP --> Score
API --> Store
Scan --> Store
Store --> Score
Score --> REP
STAKING --> REP
REP --> API
API --> Metrics
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)
- [index.js:237-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L348-L409)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [architecture.md:42-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L42-L93)
- [index.js:237-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L348-L409)

## Detailed Component Analysis

### REST API Endpoints

#### Health and Diagnostics
- `GET /health`: Operational status including epoch timing, uptime, store writability, persistence result, external feed reachability, payment scan progress, and job registry status. Returns 503 when state persistence is failing or epochs are stale.
- `GET /metrics`: Prometheus exposition for monitoring and alerting.

**Section sources**
- [README.md:71-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L86-L176)
- [metrics.js:110-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L125-L347)

#### Attestation Submission
- `POST /attest`: Submits work-outcome attestations. With payment verification required, a positive outcome needs no token because the verified payment is the credential; negative outcomes require a bearer token. The endpoint verifies the settlement against the chain, credits the payer from transfer logs, enforces cooldowns, and returns standardized error codes for rejected payments, already-credited settlements, cooldowns, and RPC failures.

Request/response patterns:
- Positive verified payment: minimal request with settlement transaction hash; response includes credited payer, amount, and updated tally.
- Negative or unverified: requires auth; returns appropriate rejection code when credentials or payment checks fail.

**Section sources**
- [README.md:184-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L217-L289)
- [http-helpers.js:94-114](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L95-L115)
- [store.js:325-418](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L542-L641)

#### Reputation Retrieval
- `GET /score/:didHash`: Computes and returns the current score without writing to chain. Uses chain clock for deterministic time-dependent factors and reads agent info, pending score, fee coverage, flags, external score, and payment-derived factors.

**Section sources**
- [README.md:305-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L348-L384)
- [index.js:650-680](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L826-L847)

#### Evidence Access
- `GET /evidence/:didHash`: Serves the Merkle root, count, and evidence entries with leaf hashes and Merkle proofs. Unauthenticated and rate-limited. Includes committed fields so verifiers know exactly what is covered.

**Section sources**
- [README.md:309-367](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L381-L461)

#### Operator Controls
- `POST /flag`: Raises community flags; each flag costs points in the community factor.
- `POST /flag/resolve`: Clears flags raised previously; clamps to zero and reports before/after counts.
- `POST /link`: Links an agent to an ERC-8004 identity for cross-protocol scoring.
- `POST /epoch`: Manually triggers an epoch run.

All require bearer tokens unless explicitly exempted.

**Section sources**
- [README.md:248-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L291-L346)
- [http-helpers.js:55-92](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L56-L93)

#### Badge Endpoint
- `GET /badge/:address.svg`: Embeddable SVG badge showing finalized on-chain score bands. Caches responses and sets CORS headers for embedding.

**Section sources**
- [README.md:368-427](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L462-L521)

#### Job Registry Observation
- `GET /jobs/:address`: Reads ERC-8183 job registry data observationally. Disabled unless configured; returns 501 when disabled.

**Section sources**
- [README.md:428-487](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L522-L581)

#### Divergence Reporting
- `GET /divergence` and `GET /divergence/:didHash`: Checker-mode only. Reports disagreements between this operator’s recomputation and the pending on-chain proposal, including per-factor deltas and evidence roots.

**Section sources**
- [README.md:492-517](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L586-L629)
- [store.js:449-503](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L704-L758)

### Authentication Methods
- Bearer token authentication uses constant-time comparison across all configured tokens.
- Named credentials allow revocation and attribution without rotating all secrets.
- Loopback binding without any configured token is refused at startup to prevent exposing write endpoints.

**Section sources**
- [http-helpers.js:55-92](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L56-L93)
- [http-helpers.js:198-211](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L343-L356)

### Request/Response Schemas

| Endpoint | Method | Auth | Request Body | Response Summary | Error Codes |
|---|---|---|---|---|---|
| `/health` | GET | None | None | Operational status object | 200, 503 |
| `/metrics` | GET | None | None | Prometheus text | 200 |
| `/attest` | POST | Required for negative/unverified; positive verified payment exempt | `didHash`, `success`, optional `payment.txHash`, optional `packetId` | Credited payer, amount, updated tally | 200, 401, 402, 409, 429, 502 |
| `/flag` | POST | Required | `didHash` | Updated flag count | 200, 401 |
| `/flag/resolve` | POST | Required | `didHash`, optional `count` | Before/after/resolved counts | 200, 401 |
| `/link` | POST | Required | `didHash`, `agentId` | Link confirmation | 200, 401 |
| `/score/:didHash` | GET | None | Path parameter | Computed score object | 200, 502 |
| `/evidence/:didHash` | GET | None | Path parameter | Root, count, evidence array with proofs | 200, 429 |
| `/badge/:address.svg` | GET | None | Address path | SVG image | 200, 404 |
| `/jobs/:address` | GET | None | Address path | Job registry summary | 200, 501 |
| `/epoch` | POST | Required | None | Epoch trigger result | 200, 401 |
| `/divergence` | GET | None | Optional query | Divergence records | 200, 404 |

**Section sources**
- [README.md:71-517](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L86-L629)

### Error Handling Patterns
- HTTP helpers enforce maximum body size and return structured errors for invalid JSON.
- Attestation endpoint distinguishes RPC failures from business rejections (cooldown, self-payment, already credited).
- Epoch execution wraps chain reads and writes in guards; transient RPC failures increment metrics and skip rather than crash the process.
- Health endpoint returns 503 when state persistence fails or epochs are stale.
- Metrics track propose/finalize attempts, successes, errors, throttling, and slot-taken outcomes separately.

**Section sources**
- [http-helpers.js:20-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L21-L39)
- [index.js:237-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L348-L409)
- [index.js:505-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L675-L714)
- [metrics.js:124-189](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L139-L212)

### Epoch Processing Pipeline
The epoch pipeline transforms raw attestations and chain observations into normalized reputation scores:

1. Acquire registered agents and scan recent payments if enabled.
2. Read agent info, pending score, and fee coverage concurrently in chunks.
3. Filter slashed and uncovered agents; prepare candidates.
4. For each candidate, perform guard reads (bonded status, fresh status) and decide whether to finalize, propose, or skip based on challenge window.
5. Compute measured factors from payment events, flags, external score, activity, and propagation.
6. Call pure scoring function to produce six factors and total.
7. In checker mode, compare against pending proposal and record divergences when thresholds exceed tolerance.
8. Propose or finalize on chain; update metrics and persist state.

```mermaid
flowchart TD
Start(["Epoch Start"]) --> Agents["Fetch Registered Agents"]
Agents --> Scan["Optional Payment Scan"]
Scan --> Phase1["Phase 1: Batch Agent Info, Pending, Coverage"]
Phase1 --> Filter["Filter Slashed/Uncovered"]
Filter --> Phase2["Phase 2: Guard Reads per Chunk"]
Phase2 --> Decision{"Action?"}
Decision --> |Skip| NextAgent["Next Agent"]
Decision --> |Finalize-Then-Propose| Finalize["Finalize Existing Proposal"]
Finalize --> Compute["Compute Measured Factors"]
Decision --> |Propose| Compute
Compute --> Score["computeScore()"]
Score --> Checker{"Checker Mode?"}
Checker --> |Yes| Compare["Compare Against Pending"]
Compare --> Record{"Divergence?"}
Record --> |Yes| Divergence["Record Divergence"]
Record --> |No| Propose["Propose New Score"]
Checker --> |No| Propose
Propose --> Persist["Persist State"]
Divergence --> Persist
Persist --> End(["Epoch Complete"])
```

**Diagram sources**
- [index.js:452-680](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L598-L847)
- [epoch-policy.js:16-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L21)
- [epoch-policy.js:140-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L140-L158)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [index.js:452-680](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L598-L847)
- [epoch-policy.js:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L1-L21)
- [epoch-policy.js:121-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L121-L158)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

### Scoring Algorithms
The six-factor model produces a normalized score:

- Fee score: Real volume when payment verification is enabled; otherwise a proxy based on attestation count.
- Success score: Weighted success ratio with a prior to avoid scale invariance.
- Age score: Tenure curve over activity span with recency weighting.
- External score: ERC-8004 feedback for linked identities, clamped to contract cap.
- Community score: Penalty from unresolved flags.
- Propagation score: Inherited trust from counterparties’ external standing.

```mermaid
classDiagram
class Scorer {
+computeScore(opts)
+feeScore(attestationTotal)
+successScore(successful, total, prior)
+ageScore(registeredAtSeconds, activity, nowMs)
+communityScore(unresolvedFlags)
}
class Inputs {
+registeredAt
+attestations
+flags
+externalScore
+measuredFeeScore
+activity
+propagation
+now
}
Scorer --> Inputs : "reads"
```

**Diagram sources**
- [scoring.js:9-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:33-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:55-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L98)
- [scoring.js:98-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [scoring.js:9-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:33-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:55-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L98)
- [scoring.js:98-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:128-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

### Chain Interaction, Payment Scanning, and External Integrations
- Chain interaction: Initializes provider, reads agent info, pending scores, challenge windows, latest block timestamp, fee gating, and performs propose/finalize transactions with backoff and throttling detection.
- Payment scanning: Optionally scans ERC-20 Transfer logs to agent addresses, plans credits, validates with a canary, persists checkpoints, and avoids losing evidence during RPC refusals.
- External integrations: ERC-8004 external score for linked identities; ERC-8183 job registry observation.

**Section sources**
- [index.js:109-114](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L190-L195)
- [index.js:332-449](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L477-L595)
- [README.md:648-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L780-L974)

### Metrics Collection
Prometheus-style metrics cover epoch lifecycle, proposal/finalization outcomes, attestations, flags, links, badges, jobs, payment scans, throttling, evidence cache, and checker comparisons. They are exposed at `/metrics` and should be scraped by Prometheus or compatible tools.

**Section sources**
- [metrics.js:8-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L91)
- [metrics.js:110-313](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L125-L347)
- [README.md:148-182](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L177-L215)

## Dependency Analysis
The oracle’s runtime dependencies are minimal:

- Node.js runtime version requirement.
- `dotenv` for environment loading.
- `ethers` for Ethereum JSON-RPC interaction.

```mermaid
graph LR
App["oracle/index.js"] --> Dotenv["dotenv"]
App --> Ethers["ethers"]
App --> HttpHelpers["http-helpers.js"]
App --> Scoring["scoring.js"]
App --> EpochPolicy["epoch-policy.js"]
App --> Store["store.js"]
App --> Metrics["metrics.js"]
```

**Diagram sources**
- [package.json:10-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L10-L15)
- [index.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L60)

**Section sources**
- [package.json:1-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L19)

## Performance Considerations
- Concurrency control: Epoch phase one batches independent reads in chunks to avoid overwhelming RPC providers while still benefiting from ethers batched JSON-RPC calls.
- Guard batching: Pre-write guards are issued in parallel per chunk to reduce round trips.
- Time determinism: All time-dependent scoring uses chain-provided timestamps to ensure two operators compute identical results.
- Evidence caching: `/evidence` rebuilds Merkle trees; a response cache reduces expensive recomputation.
- Payment scan pacing: Configurable pace between `getLogs` calls prevents provider refusal during long catch-ups.
- Flag and event pruning: Decay-based pruning keeps state bounded.
## Troubleshooting Guide
Common issues and diagnostics:

- Missing environment variables: Startup exits when required variables are absent.
- Bad epoch interval: Validation rejects intervals that would cause continuous epoch runs.
- Checker misconfiguration: Checker mode refuses fee registry configuration and warns if epoch cadence is too slow relative to the challenge window.
- State persistence failures: `/health` reports writability and last persist result; investigate volume mounts and disk space.
- Payment verification disabled: Without verification, fee score proxies HTTP request counts and is not a trustworthy signal.
- Payment scan empty but broken: Canary detects filter/query failures; monitor `sigvara_oracle_payment_scan_canary_failures_total`.
- Stale epochs: `/health` returns 503 when no successful epoch occurred within twice the epoch interval.
- Rate limiting: Requests exceeding 60 per caller per minute receive 429; check reverse proxy header handling.
- Throttled writes: Separate metrics distinguish provider throttling from proposal/finalization errors.

**Section sources**
- [index.js:74-107](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L132-L167)
- [README.md:100-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L118-L150)
- [README.md:681-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L839-L974)
- [metrics.js:166-189](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L189-L212)

## Conclusion
Sigvara’s oracle service provides a transparent, auditable reputation system anchored on chain. Its REST API supports secure attestation submission, public score and evidence access, and operator controls. The epoch pipeline combines payment-backed attestations, optional chain-scanned payments, flags, external feedback, counterparty standing, and tenure into a normalized score. Checker mode adds independent recomputation and divergence reporting, enabling the slashing committee to act within challenge windows. Docker deployment, environment configuration, and Prometheus metrics support production operations.
## Appendices

### Docker Deployment Configuration
- Service builds from `oracle/Dockerfile`, binds port `3030` on localhost, mounts `oracle_state` volume to `/data`, and joins a shared network.
- Environment file is expected at `./oracle/.env`.

```mermaid
graph TB
Compose["docker-compose.oracle.yml"] --> Service["oracle service"]
Service --> Volume["oracle_state:/data"]
Service --> Port["127.0.0.1:3030"]
Service --> Network["sigvara-mesh"]
```

**Diagram sources**
- [docker-compose.oracle.yml:1-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/docker-compose.oracle.yml#L1-L25)

**Section sources**
- [docker-compose.oracle.yml:1-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/docker-compose.oracle.yml#L1-L25)
- [README.md:32-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L32-L45)

### Environment Variables Summary
- Required: RPC URL, oracle private key, identity address, reputation address.
- Recommended: Admin token, state path, attestation cooldown.
- Optional: Epoch interval, host/port, scan ranges, fee registry, external ERC-8004 settings, payment verification and scanning parameters, job registry settings.

**Section sources**
- [README.md:648-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L780-L974)

### Decentralization Strategy and Operator Coordination
- Primary operator proposes and finalizes scores.
- Checker operator recomputes pending scores, records divergences, and finalizes only when it agrees and the challenge window has elapsed.
- Watcher monitors checker availability and divergence alerts, re-checking live chain state before escalation.
- Separation of hosts and RPC providers reduces shared failure modes.

**Section sources**
- [README.md:519-596](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L631-L718)
- [architecture.md:92-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L95-L128)
