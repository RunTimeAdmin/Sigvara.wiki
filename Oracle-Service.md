# Oracle Service

<cite>
**Referenced Files in This Document**
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [http-helpers.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [epoch-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
- [metrics.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js)
- [config.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/config.js)
- [secrets.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/secrets.js)
- [state-serialize.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/state-serialize.js)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [docker-compose.oracle.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml)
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

This page describes the oracle as it is on `main`. The testnet oracles each run one pinned commit (`SIGVARA_COMMIT` in the environment file) and report it in `/health`. Both have run `be65ee3` since 8 December 2026, 15:09 UTC ([operations-runbook.md:25-26](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L25-L26)), and `/health` reports the commit each one runs. The other services run the commits the runbook's table lists ([operations-runbook.md:20-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L20-L31)). A change merged to main reaches them only when someone changes the pin and recreates the container.

**Section sources**
- [README.md:1-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1-L14)
- [architecture.md:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L10)

## Project Structure
The oracle is a Node.js application built around a single HTTP server entry point and several focused modules:

- `index.js` — HTTP server, configuration, route handlers, epoch scheduler, and orchestration of chain, payments, scoring, store, cache, badge, jobs, and metrics.
- `http-helpers.js` — JSON helpers, bearer-token authentication and credential scopes, body parsing, rate limiting, client identification (with `TRUSTED_PROXIES`), canonical request-target parsing, and startup policy checks.
- `scoring.js` — Pure functions computing the six-factor reputation score.
- `epoch-policy.js` — Epoch scheduling validation, primary/checker decision logic, divergence comparison, chunked mapping utilities, and the clock-skew and stale-scoring checks.
- `store.js` — Persistent JSON-backed state for attestations, flags, links, cooldowns, payment events, scan checkpoints, and divergences, with a `.bak` of the previous save and a recorded `schemaVersion` and `chainId`.
- `metrics.js` — In-memory Prometheus counters and gauges exposed at `/metrics`.
- `config.js`: Startup checks on the numeric settings and on `ORACLE_MODE`. A value that is set and unusable stops the process, and a blank value means unset.
- `secrets.js`: Reads the signing key from the file named by `ORACLE_PRIVATE_KEY_FILE` or from `ORACLE_PRIVATE_KEY`, and refuses a malformed key with a message that never contains the value.
- `state-serialize.js`: Writes the state file in pieces of about 1 MB that join to exactly what `JSON.stringify` would produce, a long list inside an entry, such as one agent's payments, in slices of 256, and reads it back a piece at a time from the file's bytes (`parseJsonBuffer`). The format is unchanged ([state-serialize.js:26-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/state-serialize.js#L26-L28), [state-serialize.js:110-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/state-serialize.js#L110-L120)).
- Supporting modules referenced by the entry point include chain interaction, external ERC-8004 integration, payment scanning, Merkle tree utilities, response caching, badge generation, job registry reading, and payment accounting.
- `payer-outcome.js`: The checks on an outcome the payer signed (ADR 0006): its shape and timing, the EIP-712 signature by recovery or through ERC-1271, and reading another operator's `GET /outcomes` pages.
- `evidence-as-of.js`: The payment evidence as it stood when a pending proposal was made, which a checker scores that proposal over. Every tree it tries shares one memo of pair hashes, a cut-off that counts the same payments as the one before is skipped, and other work runs between trees ([evidence-as-of.js:44-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L44-L47)). It reads only the fixed order, which every proposal commits to ([evidence-as-of.js:42](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L42-L42)). With a payment chain `on`, it tries each whole-minute cut-off in the half hour before the proposal ([evidence-as-of.js:32-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L32-L40)).
- `payment-chains.js`: Payment evidence from chains other than the scored one ([ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md)): the per-chain settings, the scan, the delay, the cut-off, the conversion into the scored chain's fee units and the fixed order the evidence root is built over. With `PAYMENT_CHAIN_IDS` unset, the default, only that fixed order applies ([payment-chains.js:3-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L3-L46)).
- `indexer.js` and `event-index.js`: The event index the explorer pages read, a separate process that holds no key that signs ([indexer.js:3-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L3-L21), [event-index.js:3-13](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L3-L13)).
- `log-spans.js`: What a log read does when a node refuses it for its size: it is asked for in halves, in the link scan, the registry scan, the payment scans and the indexer ([log-spans.js:29-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/log-spans.js#L29-L83)). A single block still refused is up to the caller: the payment scans and the refund reads pass it over, and the other readers stop there as before ([log-spans.js:61-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/log-spans.js#L61-L75)).
- `read-retry.js`: `isTransientReadError`, `isRateLimited` and `readWithBackoff`, used by `chain.js`, `external.js`, `keeper.js`, `signer.js` and `watcher.js`. Most reads get four tries, with waits of 0.5, 1 and 2 seconds, and a refusal for the node's rate limit (JSON-RPC `-32005` or HTTP 429, also when ethers reports it as `exceeded maximum retry limit`) gets seven, each wait between half and all of a step that doubles to 8 seconds, about 24 seconds at most ([read-retry.js:36-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/read-retry.js#L36-L109)).
- `rpc-provider.js`: How the oracle and its services reach a node. Each request has a 30 second deadline (8 seconds in the policy signer), ethers does not retry it, the network is fixed, so `eth_chainId` is not asked beside every wave of reads, and a batch holds at most 20 calls ([rpc-provider.js:9-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/rpc-provider.js#L9-L29)).
- `keeper.js`: The slash keeper, a separate process that calls `executeSlash` once a simulated call passes. Its key holds no role, and it stops at the lapse ([keeper.js:3-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L3-L27), [operations-runbook.md:768-833](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L768-L833)).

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
- [index.js:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L77)
- [http-helpers.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L1-L31)
- [scoring.js:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L1-L8)
- [epoch-policy.js:1-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L1-L15)
- [store.js:1-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1-L12)
- [metrics.js:1-5](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L1-L5)

**Section sources**
- [index.js:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L77)
- [package.json:1-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L22)

## Core Components
- HTTP server and routing: The entry point configures environment variables, initializes chain and external integrations, loads persistent state, and exposes endpoints such as `/health`, `/metrics`, `/attest`, `/flag`, `/flag/resolve`, `/link`, `/score/:didHash`, `/evidence/:didHash`, `/outcomes`, `/badge/:address.svg`, `/jobs/:address`, `/epoch`, and `/divergence`. Numeric settings and `ORACLE_MODE` are validated before anything else starts, and a request target must be a path in canonical form or the answer is `400 bad request target`. An error a route does not handle itself is logged and answered `500 internal error`.
- Authentication: Bearer tokens are loaded from `ORACLE_ADMIN_TOKEN` and named `ORACLE_TOKEN_<NAME>` values. Tokens are compared using constant-time comparison, and callers are attributed by name. `ORACLE_SCOPES_<NAME>` can limit a credential to some of `attest`, `flag`, `link` and `epoch`, and `ORACLE_AGENTS_<NAME>` to the agents it lists.
- Rate limiting: A fixed-window limiter (60 requests per caller per minute) protects write endpoints and the expensive read endpoints, with a separate bucket for each kind of route: writes, `/evidence`, `/divergence`, and the other reads. The caller is the socket address, or an address read from the right of `X-Forwarded-For` when the connection arrives from loopback or from a proxy listed in `TRUSTED_PROXIES`.
- Persistence: Attestation counts, flag timestamps and the credential that raised each flag, agent links, cooldowns, payment events, deduplication keys, divergences, and scan checkpoints are persisted to a mounted volume, together with a `schemaVersion` and the `chainId` the state belongs to. `schemaVersion` is the lowest format that holds the state: 6 for a file holding a payment a reorganization removed (ADR 0012), 5 once the replay set has lost the key of a payment a cap dropped, 4 once pruning has dropped a payment's replay key, 3 for a file holding a payer's "not delivered", 2 for one holding anything from a payment chain, and 1 otherwise. The names of the credentials that raised flags need no format of their own: a build from before them drops them on its next save, and a flag that has lost its name can be cleared only by `admin` ([store.js:40-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L40-L48)). A build refuses a file of a later format than it reads, so a rollback stays possible until the state needs a later one; a chain in shadow does not count as used ([store.js:267-306](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L267-L306), [store.js:695](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L695-L695)). A build from before `6c37c31` also needs the state saved before that deploy, or a registry scan from `FROM_BLOCK` ([0013-evidence-starts-at-the-first-bond.md:193-194](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#L193-L194)). Writes go to a temp file in pieces, are flushed with fsync and renamed into place, and the file being replaced is kept as `<state>.bak`.
- Metrics: Prometheus-format exposition includes epoch lifecycle, proposal/finalization outcomes, attestations, flags, links, badges, jobs, payment scans, payment chain scans and the epochs they held ([metrics.js:384-397](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L384-L397)), throttling, refused or unconfirmed transactions, epoch-fee charges, stranded proposals, refused HTTP requests, evidence cache statistics, and the import of payer-signed outcomes from other operators.

**Section sources**
- [index.js:88-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L88-L318)
- [http-helpers.js:100-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L100-L152)
- [http-helpers.js:184-441](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L184-L441)
- [store.js:687-732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L687-L732)
- [metrics.js:8-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L139)
- [config.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/config.js)
- [state-serialize.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/state-serialize.js)

## Architecture Overview
Sigvara sits on top of ERC-8004 identity and feedback. The oracle consumes multiple signals:

- Payment-backed attestations: Success or failure tied to an on-chain settlement, reported by a token holder.
- Payer-signed outcomes: The payer's own EIP-712 signature that the work was delivered, which needs no token and which each operator imports from the others (ADR 0006).
- On-chain payment scanning: Optional pull-based discovery of transfers to registered agents that have bonded (ADR 0013).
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
- [architecture.md:12-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L42)
- [index.js:1053-1125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L1125)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [architecture.md:44-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L44-L100)
- [index.js:1053-1125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L1125)

## Detailed Component Analysis

### REST API Endpoints

#### Health and Diagnostics
- `GET /health`: Operational status including epoch timing, uptime, store writability, persistence result, where the state was loaded from (`stateSource`: `file`, `fresh` or `backup`), the chain the RPC was last seen on beside the one configured (`chainId`, `expectedChainId`), the commit the deployment reports, external feed reachability, payment scan progress, job registry status, the agents the registry scan holds, each from its first bond (`agents`, [index.js:3528-3530](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3528-L3530)), on a checker `watcherSeenMs` (when the divergence watcher last read its `/divergence`, `null` since a restart), and, with a payment chain configured, `paymentChains` and `paymentChainHold` ([index.js:3564-3570](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3564-L3570)). Where the state file is, and what went wrong writing it, are in the log and not in this answer. Returns 503 when the state path is not writable, state persistence is failing, or scoring is stale: no successful epoch for two epoch intervals, counted from process start until the first success.
- `GET /metrics`: Prometheus exposition for monitoring and alerting.

**Section sources**
- [README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [metrics.js:173-492](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L492)

#### Attestation Submission
- `POST /attest`: Submits work-outcome attestations. With payment verification required, a positive attestation needs no token because the verified payment is the credential for the payment, but without a token it is stored with no outcome (`outcomeRecorded: false`); recording an outcome takes a bearer token or the payer's signature, and a negative attestation requires a token unless the payer signed it. An outcome the payer signed goes in `payerOutcome` instead of `success` and needs no token, where `PAYER_OUTCOMES` is on; a "not delivered" needs `both`, which the testnet operators have run since 11 November 2026, and is held 7 days under ADR 0011. The endpoint verifies the settlement against the chain, credits the payer from transfer logs, enforces cooldowns, and returns standardized error codes for rejected payments, already-credited settlements, cooldowns, and RPC failures. While the oracle cannot write its state file it answers 202 with `durable: false` instead of 200. Attestations that arrive within 100 ms of each other share one save, and each is answered after a save that holds it. A body over 32 KB is refused with 413, and one still arriving 10 seconds after the oracle starts to read it is dropped with its connection; a settlement already credited, sent again with no outcome to add, is refused with 409 `replayed` before any chain read ([index.js:2581-2600](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2581-L2600), [index.js:3744-3754](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3744-L3754)).

Request/response patterns:
- Positive verified payment: minimal request with settlement transaction hash; response includes credited payer, amount, updated tally, and whether an outcome was recorded.
- Negative or unverified: requires auth; returns appropriate rejection code when credentials or payment checks fail.
- Payer-signed outcome: `payment.txHash` plus `payerOutcome`, no token. The response carries `outcomeHash`, and a second outcome for the same leg gets 409 `outcome_recorded` with `heldOutcomeHash` and `sameOutcome`. For a payment on a payment chain the request adds `payment.chainId`, the signature is in that chain's domain, and the answer is a 503 until the payment is finalized there.

**Section sources**
- [README.md:247-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L247-L384)
- [http-helpers.js:154-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L154-L174)
- [store.js:758-1112](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L758-L1112)

#### Reputation Retrieval
- `GET /score/:didHash`: Computes and returns the current score without writing to chain. Uses chain clock for deterministic time-dependent factors and reads agent info, counterparty standing, flags, external score, and payment-derived factors, the same inputs the epoch uses. When the node cannot answer for the chain or the ERC-8004 registry, after retries, the route answers `502` with `code: "rpc_error"`; any other failure is a generic `500`, because the route is public and does not echo error text. Between epochs it reads at most ten of the payers' standings it needs itself, no faster in all than the epoch reads them; while more remain unread, or an epoch is running, it answers `503` with `code: "standings_pending"` and a `Retry-After` header ([index.js:839-872](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L839-L872), [index.js:4421-4426](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4421-L4426)).

**Section sources**
- [README.md:458-494](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L458-L494)
- [index.js:2006-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2006-L2075)

#### Evidence Access
- `GET /evidence/:didHash`: Serves the Merkle root, count, and evidence entries with leaf hashes and Merkle proofs. Unauthenticated and rate-limited. Includes committed fields so verifiers know exactly what is covered. Each entry names its `outcomeSource` (`payer_signed` or `credentialed`, this oracle's label and not part of the leaf), and where `PAYER_OUTCOMES_PUBLISH=on` a payer-signed entry carries the signed payload, with the signing domain served as `payerOutcomeDomain`. A payer's "not delivered" carries `payerNegative` (when it counts from, whether this oracle's refund read is settled, and the refund that cancelled it); until it counts its `success` reads `null`. `counterauditPacketId` is listed under `unverifiedFields`: a pointer this oracle checks only for shape. `?offset=&limit=` (a limit of 1 to 1,000) serves one page: the same fields, then `offset`, `next` (where the next page starts, or `null` at the end) and those payments. Without them the whole list comes in one body, built a slice at a time so other requests are answered meanwhile, and kept until the agent's payments change, except for an agent with no payments ([index.js:4134-4153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4134-L4153), [README.md:499-503](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L499-L503)).

**Section sources**
- [README.md:491-590](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L491-L590)

#### Payer-Signed Outcome Exchange
- `GET /outcomes?since=<ms>`: The payer-signed outcomes this oracle has taken, oldest first, 500 to a page, with the signing `domain` and a `next` cursor (`acceptedAt`, this oracle's own time of taking each). Unauthenticated, because each outcome verifies on its own. Served only with `PAYER_OUTCOMES` on and `PAYER_OUTCOMES_PUBLISH=on`, and 404 otherwise.
- Import: an oracle with `PAYER_OUTCOMES_PEERS` set reads each listed operator's `/outcomes` at the start of every epoch, before scoring, and puts each outcome through the same checks as a `POST /attest`, at the block the peer recorded (`checkedAtBlock`). An outcome must reach it within `PAYER_OUTCOMES_IMPORT_GRACE_HOURS` (6 by default) of its deadline. One it already holds is kept, and a different one served for the same payment is counted as a conflict. When the peer took the same "not delivered" at an earlier block, this oracle checks it at that block as an import is checked and moves its hold to start there, keeping the hold's length; a refund found after the new end no longer cancels it and is read again, and the log says `its hold now runs from there` ([index.js:3024-3032](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3024-L3032), [index.js:3081-3126](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3081-L3126)). When an outcome cannot be checked for an RPC error and this node's RPC for the payment's chain does not answer its block number in time, the run stops (`stopped early (rpc_down)`) without counting a stall against the outcome. Any other retry counts as a stall, and the third in a row passes the outcome over ([index.js:3128-3142](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3128-L3142), [index.js:3189-3206](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3189-L3206)). Imported outcomes are served on at this oracle's own `/outcomes`.

**Section sources**
- [README.md:591-651](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L591-L651)
- [index.js:4078-4101](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4078-L4101)

#### Operator Controls
- `POST /flag`: Raises community flags; each flag costs points in the community factor.
- `POST /flag/resolve`: Clears flags raised previously, newest first; clamps to zero and reports before/after counts. A credential clears only the flags it raised, and `admin` clears any ([index.js:4226-4228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4226-L4228)).
- `POST /link`: Links an agent to an ERC-8004 identity for cross-protocol scoring. When the node cannot answer for the agent or the identity's owner it answers `502` with `code: "rpc_error"`, and does not call the identity unowned ([index.js:4261-4279](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4261-L4279)). A link the agent makes on chain, with the identity's `sigvara` metadata key, applies over this one ([index.js:995-1006](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L995-L1006)).
- `POST /epoch`: Manually triggers an epoch run; answers `202`, or `409` if one is already running.

All require bearer tokens unless explicitly exempted. A credential restricted with `ORACLE_SCOPES_<NAME>` gets `403` on a write outside its scopes, and one confined with `ORACLE_AGENTS_<NAME>` gets `403` on `/attest`, `/flag`, `/flag/resolve` and `/link` for any agent it does not list.

**Section sources**
- [README.md:386-453](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L386-L453)
- [http-helpers.js:115-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L115-L152)

#### Badge Endpoint
- `GET /badge/:address.svg`: Embeddable SVG badge showing finalized on-chain score bands. Caches responses and sets CORS headers for embedding.

**Section sources**
- [README.md:653-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L653-L712)

#### Job Registry Observation
- `GET /jobs/:address`: Reads ERC-8183 job registry data observationally. Disabled unless configured; returns 501 when disabled.

**Section sources**
- [README.md:713-772](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L713-L772)

#### Divergence Reporting
- `GET /divergence` and `GET /divergence/:didHash`: Checker-mode only. Reports disagreements between this operator’s recomputation and the pending on-chain proposal, including per-factor deltas and evidence roots. Each record also says whether this operator's evidence as it stood at the proposal matched the root the proposal committed to (`evidenceMatchesProposal`) and gives that root (`ownEvidenceRootAtProposal`). The collection holds the 100 most recent, one per disputed proposal and newest first, with `total` and `truncated`, and reports `seesProposals` so an empty list cannot be mistaken for "checked, found nothing". A primary answers 404. Each checker epoch that still disagrees with a proposal replaces its record, so `at` is the newest sighting and `firstAt` the first ([store.js:1502-1518](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1502-L1518)).

**Section sources**
- [README.md:777-820](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L777-L820)
- [store.js:1479-1542](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1479-L1542)

### Authentication Methods
- Bearer token authentication uses constant-time comparison across all configured tokens.
- Named credentials allow revocation and attribution without rotating all secrets.
- `ORACLE_SCOPES_<NAME>` restricts a credential to some of `attest`, `flag`, `link` and `epoch`. An unknown scope, or a restriction naming a credential that does not exist, stops the process at startup, and `admin` is never restricted. A token shorter than 32 characters works but is named in a startup warning.
- `ORACLE_AGENTS_<NAME>` confines a credential to a comma-separated list of didHashes on `/attest`, `/flag`, `/flag/resolve` and `/link`. With no variable, or a blank one, a credential may write about every agent, and `admin` is never confined. One that lists no didHash, such as `,`, confines the credential to no agent. An entry that is not a didHash, or a variable naming a credential that does not exist, stops the process at startup, and the startup log names each confined credential with the number of agents it may write about ([http-helpers.js:396-435](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L396-L435), [index.js:4524-4526](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4524-L4526)).
- A non-loopback bind with no configured credential is refused at startup to prevent exposing write endpoints. A loopback bind may run without one for local testing.

**Section sources**
- [http-helpers.js:115-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L115-L152)
- [http-helpers.js:443-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L443-L456)

### Request/Response Schemas

| Endpoint | Method | Auth | Request Body | Response Summary | Error Codes |
|---|---|---|---|---|---|
| `/health` | GET | None | None | Operational status object | 200, 503 |
| `/metrics` | GET | None | None | Prometheus text | 200 |
| `/attest` | POST | Required for negative/unverified; positive verified payment exempt (recorded with no outcome unless a token is sent), and a payer-signed outcome needs none | `didHash`, `success` or `payerOutcome`, optional `payment.txHash`, optional `packetId` | Credited payer, amount, updated tally, and `outcomeHash` for a payer-signed outcome | 200, 202, 400, 401, 402, 403, 408, 409, 413, 429, 502, 503 |
| `/flag` | POST | Required | `didHash`, optional `requestId` | Updated flag count; the same request sent again with its `requestId` within a day gets the first reply, with `replayed: true` | 200, 202, 400, 401, 403, 429 |
| `/flag/resolve` | POST | Required | `didHash`, optional `count`, optional `requestId` | Before/after/resolved counts; the same request sent again with its `requestId` within a day gets the first reply, with `replayed: true` | 200, 202, 400, 401, 403, 429 |
| `/link` | POST | Required | `didHash`, `agentId` | Link confirmation | 200, 202, 400, 401, 403, 429, 502 |
| `/score/:didHash` | GET | None | Path parameter | Computed score object | 200, 429, 500, 502, 503 |
| `/evidence/:didHash` | GET | None | Path parameter, optional `offset` and `limit` | Root, count, evidence array with proofs, or one page of it | 200, 400, 429 |
| `/outcomes` | GET | None | Optional `since` query (ms) | Payer-signed outcomes, oldest first, with the signing domain and a `next` cursor | 200, 400, 404, 429 |
| `/badge/:address.svg` | GET | None | Address path | SVG image | 200, 404 |
| `/jobs/:address` | GET | None | Address path | Job registry summary | 200, 429, 501, 502 |
| `/epoch` | POST | Required | None | Epoch trigger result | 202, 401, 403, 409, 429 |
| `/divergence` | GET | None | Optional `:didHash` path parameter | Divergence records | 200, 400, 404, 429 |

**Section sources**
- [README.md:102-820](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L820)

### Error Handling Patterns
- HTTP helpers enforce maximum body size and return structured errors for invalid JSON.
- Attestation endpoint distinguishes RPC failures from business rejections (cooldown, self-payment, already credited).
- A request target that is not a canonical path is refused with `400 bad request target` before routing, and a handler that throws costs one request (`500 internal error`), not the process.
- Epoch execution wraps chain reads and writes in guards; transient RPC failures increment metrics and skip rather than crash the process. An agent whose reads the node still refuses after every retry is read once more, at least 10 seconds later, before it waits for the next epoch.
- A transaction whose fee would exceed `MAX_FEE_GWEI`, or whose worst-case cost would exceed `MAX_TX_COST`, is refused before it is signed. One not mined within `TX_WAIT_SECONDS` is replaced once, at the same nonce and twice the fee, and is counted as unconfirmed if that does not land either.
- Health endpoint returns 503 when the state path is not writable, state persistence fails, or epochs are stale.
- Metrics track propose/finalize attempts, successes, errors, throttling, and slot-taken outcomes separately.

**Section sources**
- [http-helpers.js:62-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L62-L98)
- [index.js:1053-1125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L1125)
- [index.js:1771-1831](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1771-L1831)
- [metrics.js:187-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L187-L267)

### Epoch Processing Pipeline
The epoch pipeline transforms raw attestations and chain observations into normalized reputation scores:

1. Check that the RPC is on the expected chain and that the chain's clock is within `MAX_CLOCK_SKEW_SECONDS` of the host's (an epoch that fails either check does not run), import payer-signed outcomes from the operators in `PAYER_OUTCOMES_PEERS` if set, then acquire the agents that have bonded, each held from its first bond (ADR 0013), and scan recent payments to them if enabled.
2. Read agent info, pending score, and fee coverage concurrently in chunks.
3. Filter slashed and uncovered agents; prepare candidates.
4. For each candidate, perform guard reads (bonded status, fresh status) and decide whether to finalize, propose, or skip based on challenge window.
5. Compute measured factors from payment events, flags, external score, activity, and propagation.
6. Call pure scoring function to produce six factors and total.
7. In checker mode, re-read the pending slot, score the proposal at its own timestamp over the evidence as it stood then (the payments settled by `proposedAt`, with an outcome a payer signed later read as unreported when that makes the root match the one the proposal committed to; with a payment chain `on`, what counted by each whole-minute cut-off in the half hour before it, [evidence-as-of.js:32-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L32-L40)), and compare. Record a divergence when the total or a single factor differs by more than the tolerance, and leave both the finalize and any empty slot to the primary until it is `CHECKER_GRACE_MINUTES` late: finalize an agreed score once its window has passed by that long, and propose through `proposeIfEmpty` only into a slot empty that long (counted from the latest of the last finalized score, registration and the first epoch this checker found it empty and due, a sighting held in memory that a restart, an epoch that did not judge the agent or one that found nothing due on the slot forgets), or one whose proposer lost its authority or that it emptied itself for a late primary, both covered at once.
8. Propose or finalize on chain, waiting a bounded time for each transaction; update metrics and persist state.

```mermaid
flowchart TD
Start(["Epoch Start"]) --> Checks["Check Chain ID and Clock"]
Checks --> Agents["Fetch Registered Agents"]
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
Record --> |"No, slot empty"| Propose["Propose New Score"]
Record --> |"No, proposal pending"| Agreed["Skip, or Finalize After Window"]
Checker --> |No| Propose
Propose --> Persist["Persist State"]
Divergence --> Persist
Agreed --> Persist
Persist --> End(["Epoch Complete"])
```

**Diagram sources**
- [index.js:1544-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1544-L2075)
- [epoch-policy.js:16-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L21)
- [epoch-policy.js:160-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L160-L228)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [index.js:1544-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1544-L2075)
- [epoch-policy.js:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L1-L21)
- [epoch-policy.js:139-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L139-L228)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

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
- [scoring.js:11-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:35-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:57-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L98)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [scoring.js:11-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:35-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:57-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L98)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

### Chain Interaction, Payment Scanning, and External Integrations
- Chain interaction: Initializes provider, reads agent info, pending scores, challenge windows, latest block timestamp, fee gating, and performs propose/finalize transactions. Each is simulated first, through the read retries, so a node refusing a call once does not end the attempt ([chain.js:1104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1104), [chain.js:1162](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1162)). Reads are retried with backoff, four tries for most failures and seven for a refusal for the node's rate limit, and a request gives up after 30 seconds without ethers trying it again ([read-retry.js:85-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/read-retry.js#L85-L109), [rpc-provider.js:9-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/rpc-provider.js#L9-L29)); writes are not resent blindly, and are checked for throttling, signed only under the fee caps, and waited for a bounded time (one same-nonce replacement at twice the fee).
- Payment scanning: Optionally scans ERC-20 Transfer logs to agent addresses, plans credits, judging each payment by the operator at its own block, validates with a canary over the newest payment of any agent, persists checkpoints, and avoids losing evidence during RPC refusals ([payment-scan.js:307-332](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L307-L332), [payment-scan.js:398-408](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L398-L408)).
- External integrations: ERC-8004 external score for linked identities, read only from addresses that paid the agent, at most the 100 most paid and the newest 10 rows of each, kept per snapshot unless the evidence changes, with a node failure thrown rather than read as 0 ([external.js:45-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L45-L49), [external.js:195-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L195-L245), [index.js:874-891](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L874-L891)); ERC-8183 job registry observation.

**Section sources**
- [index.js:318-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L318-L323)
- [index.js:1200-1370](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1200-L1370)
- [README.md:972-1265](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1266)

### Metrics Collection
Prometheus-style metrics cover epoch lifecycle, proposal/finalization outcomes, attestations, flags, links, badges, jobs, payment scans, throttling, evidence cache, and checker comparisons. Others cover `sigvara_oracle_tx_refused_total{reason}` (a transaction refused for its fee, or sent and never seen mined), `sigvara_oracle_fee_charges_total{result}`, `sigvara_oracle_proposals_stranded_total`, `sigvara_oracle_http_refused_total{reason}`, and the payer-outcome import (`sigvara_oracle_payer_outcomes_imported_total`, `sigvara_oracle_payer_outcome_import_refused_total`, `sigvara_oracle_payer_outcome_import_errors_total` and `sigvara_oracle_payer_outcome_conflicts_total`). All are exposed at `/metrics` and should be scraped by Prometheus or compatible tools.

**Section sources**
- [metrics.js:8-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L8-L139)
- [metrics.js:173-492](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L173-L492)
- [README.md:206-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L206-L245)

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
- [index.js:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L77)

**Section sources**
- [package.json:1-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L22)

## Performance Considerations
- Concurrency control: Epoch phase one batches independent reads in chunks to avoid overwhelming RPC providers while still benefiting from ethers batched JSON-RPC calls. A chunk is sized in calls to fit one batch of at most 20 (`chunkForReads`, `MAX_BATCH_CALLS`), and the epoch waits 1.5 seconds between chunks (`READ_PACE_MS`) ([epoch-policy.js:366-379](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L366-L379)).
- Guard batching: Pre-write guards are issued in parallel per chunk to reduce round trips, with the same wait before every chunk, since the first follows phase one.
- Time determinism: All time-dependent scoring uses chain-provided timestamps to ensure two operators compute identical results.
- Evidence caching: `/evidence` rebuilds Merkle trees; a response cache reduces expensive recomputation. A body is built 256 payments at a time with other requests answered in between, a request that arrives during a build waits for it, and an agent with no payments is not cached ([index.js:3346-3376](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3346-L3376), [index.js:4134-4153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4134-L4153)).
- Merkle caching: Stored payment events are frozen, and `merkle.js` caches each leaf and each agent's root by identity, so an epoch in which an agent's evidence has not changed reuses its root instead of hashing every payment again.
- Payment scan pacing: Configurable pace between `getLogs` calls prevents provider refusal during long catch-ups. A log read a node refuses for its size is asked for in halves (`log-spans.js`), and payers' standing is read 10 at a time, 1.5 seconds apart (`PAYER_READ_CHUNK`, `PAYER_READ_PACE_MS`).
- Flag and event pruning: Decay-based pruning keeps state bounded.
- State saves: The state file is written in pieces, so the memory peak of a save is the live state plus one piece rather than several copies of the whole file.
## Troubleshooting Guide
Common issues and diagnostics:

- Missing or unusable settings: Startup exits when required variables are absent, when a numeric setting is set to something that is not a plain number in range (a blank value counts as unset), or when both `ORACLE_PRIVATE_KEY` and `ORACLE_PRIVATE_KEY_FILE` are set.
- Bad epoch interval: Validation rejects intervals that would cause continuous epoch runs.
- Checker misconfiguration: Checker mode refuses fee registry configuration and warns if epoch cadence is too slow relative to the challenge window.
- State persistence failures: `/health` reports writability and last persist result, and the log says where the state file is and what went wrong writing it; investigate volume mounts and disk space. A state file that exists but cannot be read falls back to the `.bak` of the previous save (the bad file is kept as `<state>.corrupt-<time>`) and `stateSource` reads `backup`; the process stops if there is no usable backup. A file written by a newer version, or saved on another chain than the RPC reports, also stops it.
- Payment verification disabled: Without verification, fee score proxies HTTP request counts and is not a trustworthy signal.
- Payment scan empty but broken: Canary detects filter/query failures; monitor `sigvara_oracle_payment_scan_canary_failures_total`.
- Stale epochs: `/health` returns 503 when no successful epoch occurred within twice the epoch interval, counted from process start until the first success.
- Rate limiting: Requests exceeding 60 per caller per minute in a route's bucket receive 429; if every visitor behind a proxy is limited together, set `TRUSTED_PROXIES` to the proxy network.
- Throttled writes: Separate metrics distinguish provider throttling from proposal/finalization errors.
- Payer-signed outcome on one operator only: the other normally imports it at its next epoch, within about an hour. After two hours, read the `payer outcomes from` log line and the import counters and run `node scripts/check-live.mjs outcomes`; `docs/operations-runbook.md`, section 2, says what each refusal and stall means.

**Section sources**
- [index.js:179-289](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L179-L289)
- [README.md:134-179](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L134-L179)
- [README.md:1031-1265](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1032-L1266)
- [metrics.js:238-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L238-L267)

## Conclusion
Sigvara’s oracle service provides a transparent, auditable reputation system anchored on chain. Its REST API supports secure attestation submission, public score and evidence access, and operator controls. The epoch pipeline combines payment-backed attestations, optional chain-scanned payments, flags, external feedback, counterparty standing, and tenure into a normalized score. Checker mode adds independent recomputation and divergence reporting, enabling the slashing committee to act within challenge windows. Docker deployment, environment configuration, and Prometheus metrics support production operations.
## Appendices

### Docker Deployment Configuration
- Service builds from `oracle/Dockerfile`, binds port `3030` on localhost, mounts `oracle_state` volume to `/data`, and joins a shared network.
- Environment file is expected at `./oracle/.env`.
- `docker-compose.mainnet.yml` builds the primary, checker and watcher from one pinned commit (`SIGVARA_REF`), reads the signing key from a file secret, and runs the container as an unprivileged user on a read-only root filesystem.

```mermaid
graph TB
Compose["docker-compose.oracle.yml"] --> Service["oracle service"]
Service --> Volume["oracle_state:/data"]
Service --> Port["127.0.0.1:3030"]
Service --> Network["sigvara-mesh"]
```

**Diagram sources**
- [docker-compose.oracle.yml:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml#L1-L25)

**Section sources**
- [docker-compose.oracle.yml:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml#L1-L25)
- [docker-compose.mainnet.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.mainnet.yml)
- [README.md:33-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L33-L46)

### Environment Variables Summary
- Required: RPC URL, oracle private key (or `ORACLE_PRIVATE_KEY_FILE`, naming a file that holds it), identity address, reputation address.
- Recommended: Admin token, `EXPECTED_CHAIN_ID`, state path, attestation cooldown, and `TRUSTED_PROXIES` behind a reverse proxy.
- Optional: Epoch interval, host/port, scan ranges, fee registry, external ERC-8004 settings, payment verification and scanning parameters, job registry settings, transaction wait and fee caps (`TX_WAIT_SECONDS`, `MAX_FEE_GWEI`, `MAX_TX_COST`), the clock-skew limit (`MAX_CLOCK_SKEW_SECONDS`), and payer-signed outcomes (`PAYER_OUTCOMES`, `PAYER_OUTCOMES_PUBLISH`, `PAYER_OUTCOMES_PEERS`, `PAYER_OUTCOMES_IMPORT_GRACE_HOURS`, `PAYER_OUTCOME_WINDOW_DAYS`, `PAYER_NEGATIVE_MIN_AMOUNT`). Set the payer-outcome settings the same on every operator.

**Section sources**
- [README.md:972-1265](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1266)

### Decentralization Strategy and Operator Coordination
- Primary operator proposes and finalizes scores.
- Checker operator recomputes pending scores, records divergences, and finalizes an agreed score, or proposes into an empty slot through `proposeIfEmpty`, only once the primary is `CHECKER_GRACE_MINUTES` late, which is what covering a silent primary needs. Before that rule went live on 3 November 2026 it also filled the hour after a finalization, usually its own: the checker sent 35 of the first 262 score proposals, and nothing recomputed those, since a primary never compares ([divergence-log.md:333-392](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/divergence-log.md#L333-L392)). `proposeIfEmpty` also replaces, at once, a pending proposal whose proposer has lost its authority, on the Arc testnet since 26 October 2026 (the September contract reverted for any pending proposal).
- Watcher monitors checker availability and divergence alerts, re-checking live chain state before escalation. It also alerts when the checker is unreachable, cannot be read, is not a checker, or has not completed an epoch within `MAX_SILENCE_MINUTES` (counted from its start if it never has), and when its own polls keep failing. It names itself when it polls, so the checker's `/health` reports when it last did (`watcherSeenMs`), and it reads at most 1 MiB of the checker's or a webhook's answer ([watcher.js:42-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L42-L45), [watcher.js:101-112](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L101-L112)). Its alerts and logs carry the node's own words with any URL removed, and do not repeat what a checker sent instead of JSON ([watcher.js:82-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L82-L85), [watcher.js:107-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L107-L117)).
- Separation of hosts and RPC providers reduces shared failure modes.
- Each operator lists the other in `PAYER_OUTCOMES_PEERS` and imports its payer-signed outcomes, so an outcome posted to one reaches both. A token holder's outcome stays with the operator it was posted to.

**Section sources**
- [README.md:822-910](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L822-L910)
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)
