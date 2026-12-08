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
- [index.js:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L76)
- [epoch-policy.js:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L1-L21)
- [chain.js:1-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1-L213)
- [scoring.js:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L1-L8)
- [payments.js:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L1-L27)
- [payment-scan.js:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L1-L40)
- [store.js:1-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1-L11)
- [merkle.js:1-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L16)
- [external.js:1-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L18)
- [jobs.js:1-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L1-L33)
- [response-cache.js:1-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L1-L34)

**Section sources**
- [index.js:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L76)

## Core Components
- Epoch orchestrator (`index.js`)
  - Loads configuration, initializes chain and external modules, runs periodic epochs, exposes HTTP endpoints for attestations, evidence, divergence, jobs, badges, and scoring previews.
  - Refuses to start on a numeric setting that is set but unusable, and on an `ORACLE_MODE` other than unset, `primary` or `checker`, since a misspelt mode would otherwise run a primary.
  - Coordinates payment scanning before scoring to ensure both operators converge on the same evidence set. Before that, where `PAYER_OUTCOMES_PEERS` is set, it imports the payer-signed outcomes the other operators hold, so each epoch scores every outcome a payer signed, not only those posted to this operator.
- Epoch policy (`epoch-policy.js`)
  - Pure functions for deciding whether to propose, finalize, skip, or flag divergence.
  - Validates epoch interval and divergence tolerance to prevent misconfiguration from silently breaking checks.
  - Holds the clock-skew check that stops an epoch when the chain's clock and the host's disagree, and the rule `/health` uses to call scoring stale.
  - Decides when a pending proposal can be finalized in one place, `finalizableAtOf`: the contract's stored `finalizableAt`, or `proposedAt` plus the live window for a proposal made before that field existed (it reads zero), as the contract judges it. The primary, the checker, the divergence log and the watcher all use it, so a window changed after a proposal neither delays its finalization nor makes the oracle send a transaction the contract refuses with `ChallengeWindowActive`.
- Chain layer (`chain.js`)
  - Wraps RPC calls with exponential backoff and transient error detection (`read-retry.js`), and asks for a log read the node refuses for its size in halves (`log-spans.js`).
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
  - Provides pruning and cooldown mechanisms, and keeps the previous save as a backup it falls back to.
- Evidence commitment (`merkle.js`)
  - Builds Merkle trees over payment events and generates proofs for auditors.
- External feedback (`external.js`)
  - Reads ERC-8004 feedback (as of the start of the UTC day when the registry is on the oracle's own chain, as on Arc testnet) from the addresses that paid the agent, at most the 100 most paid and the newest 10 rows of each, normalizes recognized tags, counts only reviewers that pass `reviewers.js`, and caps the external score at 25. The factor is kept per snapshot unless the evidence changes, and a node failure is thrown, which skips the agent, rather than read as 0 ([external.js:45-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L45-L49), [external.js:195-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L195-L208), [index.js:872-889](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L872-L889)). A counterparty's standing, as the web of trust reads it, is further limited by its matured total.
- ERC-8004 links (`link-scan.js`, `link-claims.js`)
  - With `EXTERNAL_LINK_FROM_BLOCK` set and the registry on the oracle's own chain, each epoch reads the registry's `sigvara` `MetadataSet` logs since the last scan and keeps the claims the agent's operator made from the agent's first bond on ([index.js:1006-1018](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1006-L1018)). An epoch whose scan has not reached the day's snapshot block skips the agents its unchecked logs name; one that cannot list those logs, or read the registry's chain, scores nothing ([index.js:1701-1767](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1701-L1767)).
- Job registry (`jobs.js`)
  - Observes ERC-8183 escrow lifecycle events and converts them to evidence-compatible records without feeding scores directly.
- Response cache (`response-cache.js`)
  - Byte-bounded LRU cache keyed by revision token to avoid recomputing expensive evidence payloads.

**Section sources**
- [index.js:87-316](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L87-L316)
- [epoch-policy.js:16-69](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L69)
- [chain.js:184-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L184-L213)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [payments.js:46-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L46-L104)
- [payment-scan.js:84-118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L84-L118)
- [store.js:22-127](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L22-L127)
- [merkle.js:18-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L18-L50)
- [external.js:26-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L26-L44)
- [jobs.js:53-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L53-L76)
- [response-cache.js:35-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L43)

## Architecture Overview
The epoch pipeline follows a two-phase design, after a pre-flight check:
- Pre-flight
  - Confirm the RPC serves the chain named by `EXPECTED_CHAIN_ID` (when set) and the chain the state file was saved on, warn about transactions from this wallet still pending from an earlier epoch, and compare the chain's latest block time with the host clock.
  - A gap past `MAX_CLOCK_SKEW_SECONDS` (600 by default) means one of the two clocks is wrong, because every payment is dated and every score aged by the block time the RPC reports. No epoch runs until they agree. A failed pre-flight aborts the epoch, which is logged and counted, and the next tick tries again. The latest block is read with the same backoff as the other chain reads, up to four tries on a timeout or dropped connection, and up to seven on a refusal for the node's rate limit (JSON-RPC `-32005` or HTTP 429), the waits doubling to at most 8 seconds, so one throttled answer does not abort the epoch ([chain.js:1225-1236](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1225-L1236), [read-retry.js:42-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/read-retry.js#L42-L109)).
- Phase 1: Stateless reads
  - Fetch the agents that have bonded, each held from its first bond (ADR 0013), and read their info concurrently in chunks ([index.js:1600-1602](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1600-L1602)).
  - Read pending scores and fee coverage.
  - Run payment scan to backfill historical settlements.
  - Leave agents below the minimum stake out of the per-epoch reads. One is read again when a stake, withdrawal, slash or status event names it or the minimum changes, and everyone is read after a restart and after any failed read. Each agent left out is read again within a day of the epoch that found it unbonded, a share of them each epoch, those left out longest first, so a change no log showed waits a day at most ([bond-watch.js:7-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/bond-watch.js#L7-L16)).
  - Propose only a score that changed, or one whose last write is `SCORE_REFRESH_HOURS` old, and at most `MAX_WRITES_PER_EPOCH` of them; the checker reads a slot left empty that way as not due.
  - Read refunds for payers' held "not delivered" outcomes, from where the last read stopped, before any evidence is chosen ([index.js:1831-1838](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1831-L1838)). Phase 2 skips an agent whose negative is due but whose read is not finished, proposal and audit alike, and only for a negative in the agent's evidence, so one on a payment chain this operator has not switched `on` holds nothing. A primary also skips an agent whose negative starts to count after the agent's evidence cut-off and before a proposal could land ([index.js:2032-2049](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2032-L2049)). Each negative's read stops once past the hold's end, is given enough reads to reach it by the time the negative counts, and keeps its progress when it fails; all of them share 10 minutes an epoch ([index.js:514-619](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L514-L619)). With what is left of those 10 minutes, each scored-chain credit not read again yet whose block is final is read once more, the oldest first, and one the chain no longer holds leaves the evidence from then on ([index.js:640-710](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L640-L710), [ADR 0012](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0012-a-credit-a-reorganization-removed.md)). These agents count in `sigvara_oracle_agents_held_by_payer_negative_total` and as `payer_negative` in `paymentChainHold.reasons`, not as scans behind, and an epoch that held every agent it would have scored, for a scan behind, a payer's negative or a full ledger, counts as failed ([index.js:2532-2573](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2532-L2573)).
- Phase 2: Sequential writes
  - Guard reads per chunk to validate current status and bonding.
  - Decide action based on challenge window and mode (primary vs checker).
  - Compute scores and the evidence root, charge epoch fees (primary only, after a dry run of the proposal), and propose or finalize.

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
Index->>Chain : assertChainId(), clock-skew check
Index->>Chain : getRegisteredAgents()
Index->>Scan : runPaymentScan(agents)
Scan->>Chain : provider.getLogs(...)
Scan-->>Index : payments found
Index->>Store : creditPayment(...)
Index->>Chain : getChallengeWindow(), getLatestBlockTimestamp()
Index->>Policy : decideAction(pending, window, now)
alt Primary proposes
Index->>Contract : proposeReputation(scores, evidenceRoot)
else Checker agrees and the window passed by the grace
Index->>Contract : finalizeReputation(didHash)
end
```

**Diagram sources**
- [index.js:1102-1123](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1102-L1123)
- [index.js:1542-1773](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1542-L1773)
- [index.js:1793-1829](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1793-L1829)
- [index.js:1876-1996](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1876-L1996)
- [index.js:2387-2449](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2387-L2449)
- [payment-scan.js:449-496](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L449-L496)
- [store.js:755-1054](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L755-L1054)
- [epoch-policy.js:16-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L21)
- [chain.js:1075-1087](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1075-L1087)

**Section sources**
- [index.js:1102-1123](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1102-L1123)
- [index.js:1542-1773](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1542-L1773)
- [index.js:1793-1829](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1793-L1829)
- [index.js:1876-1996](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1876-L1996)
- [index.js:2387-2449](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2387-L2449)

## Detailed Component Analysis

### Two-Phase Epoch Processing and Nonce Management
- Concurrency control
  - Phase 1 uses chunked concurrency to avoid RPC bursts while preserving input order. A chunk is sized in calls to fit one JSON-RPC batch of at most 20 (`chunkForReads`), which is 10 agents at two reads each or 6 at three with fee gating active, and the epoch waits `READ_PACE_MS`, 1.5 seconds, between chunks ([epoch-policy.js:366-379](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L366-L379), [index.js:1793-1829](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1793-L1829)). An agent whose reads the node refused through every retry is read once more after `REREAD_PAUSE_MS`, 10 seconds, before anything is written for it; refused again, it waits for the next epoch ([epoch-policy.js:381-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L381-L386)).
  - Phase 2 enforces sequential writes because all proposals share the oracle wallet nonce; concurrent submissions would collide.
- Guard reads
  - Before each write, fresh agent info and bonding status are batched per chunk to minimize stale-state risk. This step waits `READ_PACE_MS` before every chunk, since its first follows phase 1 ([index.js:1871-1889](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1871-L1889)). An agent whose guard reads the node refused through every retry goes back on the end of the queue once, and is read again after the rest and at least 10 seconds after the refusal. Refused again, it waits for the next epoch.
- Fee gating
  - Optional per-epoch fee charging occurs before proposing; checker mode never charges to avoid double-debiting, and startup refuses `ORACLE_MODE=checker` together with a fee registry.
  - A dry run of the proposal comes first, so an agent the contract would refuse is not charged, and one whose dry run cannot be made is skipped uncharged for the epoch. An agent already charged this epoch is not charged again.
- Proposal strategy
  - Primary may overwrite its own stale proposal.
  - Checker uses compare-and-swap (`proposeIfEmpty`) to avoid overwriting another party’s proposal.
  - On main, a pending proposal whose proposer has lost its authority cannot be finalized. The primary replaces it with a fresh proposal, and a checker treats it as an empty slot once a dry run shows the contract would accept its own proposal there. Both are counted as `proposalsStranded`.
- Counterparty standing
  - A payer’s standing is read at the block of the day's snapshot, the start of the UTC day of the score's time, and kept until the snapshot moves, so the epoch, a checker auditing a proposal made that day and `GET /score` read the same one ([index.js:712-754](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L712-L754)). It is retried when the node throttles or drops the read. A read that still fails skips that agent for the epoch rather than scoring it as no standing.

```mermaid
flowchart TD
Start(["Epoch start"]) --> PreFlight["Pre-flight: chain id, clock skew"]
PreFlight --> Scan["Run payment scan<br/>backfill settlements"]
Scan --> Phase1["Phase 1: Concurrent reads<br/>getAgentInfo, getPendingScore, isCovered"]
Phase1 --> Phase2Start["Phase 2: Sequential writes"]
Phase2Start --> Guards["Guard reads per chunk<br/>getAgentInfo, isBonded"]
Guards --> Decision{"Primary or Checker?"}
Decision --> |Primary| Compute["Compute score + evidence root"]
Compute --> Charge["Dry-run the proposal, then charge epoch fee (if configured)"]
Charge --> Propose["proposeReputation"]
Decision --> |Checker| Audit["Audit against proposedAt clock"]
Audit --> Compare{"Agree within tolerance?"}
Compare --> |No| RecordDivergence["Record divergence"]
Compare --> |Yes| FinalizeCheck{"Window passed by the grace?"}
FinalizeCheck --> |Yes| Finalize["finalizeReputation"]
FinalizeCheck --> |No| Skip["Skip, or leave it to the primary"]
Propose --> End(["Epoch done"])
Finalize --> End
RecordDivergence --> End
Skip --> End
```

**Diagram sources**
- [index.js:1775-1829](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1775-L1829)
- [index.js:1861-1996](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1861-L1996)
- [index.js:2353-2449](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2353-L2449)
- [epoch-policy.js:16-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L16-L21)
- [chain.js:1075-1087](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1075-L1087)

**Section sources**
- [index.js:1775-1829](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1775-L1829)
- [index.js:1861-1996](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1861-L1996)
- [index.js:2353-2449](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2353-L2449)

### Payment Scanning and Chain Synchronization
- Backfilling
  - Scans ERC-20 Transfer logs for agent addresses in configurable chunks and recipient batches (50 recipients to a call), with `PAYMENT_SCAN_PACE_MS` (500 ms by default) between calls so a long catch-up finishes instead of looping on refusals. A span the node refuses for its size is asked for in halves, at the same pace ([payment-scan.js:487-490](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L487-L490), [log-spans.js:61-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/log-spans.js#L61-L83)). A single block it still refuses is asked for again in halves of the recipients, and one address that alone has more transfers in that block than one answer takes is passed over and logged, so the scan goes on and only that agent's payments in that block go uncredited ([payment-scan.js:442-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L442-L470)).
  - Plans credits using pure logic, then persists via store with deduplication keyed by transaction, recipient, and payer.
  - Skips a payment from the agent's address, or from its operator at the payment's own block, as `self_payment`. The registry scan knows who that was from the operator the identity registry held at the agent's first bond and each `OperatorTransferred` after it ([chain.js:279-293](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L279-L293), [chain.js:295-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L295-L318), [payment-scan.js:398-408](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L398-L408)).
  - Skips a payment in a block before the agent's first bond as `before_bond`; the bond's own block counts. The scan holds every agent from its first bond, and no agent bonds before it registers, so this also covers a payment from before the registration ([payment-scan.js:255-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L255-L258), [index.js:1263-1264](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1263-L1264)).
  - Off by default (`PAYMENT_SCAN_ENABLED=1`), and it must be on for every operator or for none.
- Safety and canary
  - Stays behind chain head by minimum confirmations (at least 6) to avoid reorg issues, never reads past the chain's finalized block, and reads no further than the last block the registry scan has read. A payment chain's scan stops before the first block dated at or after that block. Both ask for transfers only to the agents whose bond the registry scan has read ([index.js:1207-1215](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1207-L1215), [payment-chains.js:548-565](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L548-L565)).
  - Runs a canary check when no payments are credited to verify the filter shape still finds the newest settlement the operator holds, of any agent. A canary that cannot find it (`failed`) holds the checkpoint, so the whole range is scanned again at the next epoch; one that cannot run (`unavailable`) does not.
- Checkpointing
  - Advances only up to the earliest unresolved block timestamp to avoid losing future credits.
- Payment chains ([ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md))
  - Off by default: with `PAYMENT_CHAIN_IDS` unset none of this runs ([payment-chains.js:43-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L43-L45)).
  - A chain that is `on` is scanned before the scored chain's scan, in steps of at most `MAX_BLOCKS` blocks and `MAX_READS` reads, saved as each completes, until it reaches `finalized` or has spent 10 minutes ([payment-chains.js:481-501](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L481-L501), [index.js:232-234](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L232-L234), [index.js:1389-1391](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1389-L1391), [index.js:1604-1607](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1604-L1607)).
  - A chain in `shadow`, the default mode, is scanned beside the epoch, one run at a time, and credits nothing, so the epoch does not wait for it ([index.js:1464-1475](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1464-L1475), [index.js:1618](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1618-L1618)). On 4 November 2026 Elysium testnet ran this way on the checker only ([0009-payments-on-base.md:253-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L253-L254)).
  - An operator whose scan of an `on` chain has not passed that chain's delay, or whose scored-chain scan is too far behind for a proposal to land in time, scores nothing that epoch and counts it failed. Scans that fall too far behind while the epoch runs leave the remaining agents unscored, and `/health` shows either as `paymentChainHold` ([index.js:1703-1738](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1703-L1738), [index.js:2532-2560](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2532-L2560)).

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
- [payment-scan.js:123-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L123-L137)
- [payment-scan.js:195-272](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L195-L272)
- [payment-scan.js:364-396](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L364-L396)
- [payment-scan.js:449-496](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L449-L496)
- [store.js:722-1054](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L722-L1054)

**Section sources**
- [payment-scan.js:123-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L123-L137)
- [payment-scan.js:195-272](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L195-L272)
- [payment-scan.js:364-396](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L364-L396)
- [payment-scan.js:449-496](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L449-L496)
- [store.js:722-1054](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L722-L1054)
- [chain.js:279-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L279-L318)
- [index.js:1257-1265](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1257-L1265)

### Challenge Window Coordination Between Primary and Checker
- Primary behavior
  - If a proposal exists and its review window has ended (`finalizableAt`), it finalizes the existing proposal and proposes a new one.
  - If finalizing is refused because the proposer has lost its authority (on main), it counts the proposal as stranded and proposes a fresh one in its place.
  - Otherwise, it skips until the window closes.
- Checker behavior
  - Re-reads the pending slot immediately before writing to avoid races.
  - Recomputes the expected score at the proposal’s `proposedAt` time, over the evidence as it stood then, to compare apples-to-apples. A payment that settled after the proposal is one its proposer could not have had, so it is left out, and an outcome a payer signed later reads as unreported when that makes the root match the one the proposal committed to. It reads only the fixed order, which every proposal commits to ([evidence-as-of.js:42](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L42-L42), [index.js:447-461](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L447-L461)). With a payment chain `on`, it also tries each whole-minute cut-off in the half hour before the proposal, and waits until its own scans have passed the proposal's time ([evidence-as-of.js:32-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L32-L40), [index.js:2144-2151](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2144-L2151)).
  - Finalizes an agreed score, or proposes into an empty slot, only once the primary is `CHECKER_GRACE_MINUTES` late: the window past by that long, or the slot empty that long. The first epoch that found the slot empty and due is held in memory only: a restart forgets it, as does an epoch that did not judge the agent or found nothing due on its slot, and the grace then counts afresh ([index.js:766-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L766-L782), [index.js:2192-2206](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2192-L2206), [index.js:2511](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2511-L2511)). On main, a proposal whose proposer has lost its authority counts as an empty slot and is covered at once.
  - When its finalize fails and a re-read finds the slot empty, it reads the live score with `getReputation`. A live score dated the proposal's `proposedAt` and holding the same factors means another party finalized it, which counts as a finalize success. Anything else is logged as `the pending proposal is gone, and the live score is not the one it proposed` and counted as neither a finalize nor a rejection. It is never taken for a committee rejection: the checker finalizes only once `finalizableAt` is a grace past, and `rejectReputation` reverts from `finalizableAt` on ([index.js:2308-2330](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2308-L2330)).
  - Records divergence details including factor deltas and evidence roots for auditability, and whether its evidence as of the proposal matched the proposal's root (`evidenceMatchesProposal`).

```mermaid
sequenceDiagram
participant Checker as "Checker Operator"
participant Chain as "chain.js"
participant Store as "store.js"
participant Policy as "epoch-policy.js"
participant Contract as "SigvaraReputation"
Checker->>Chain : getPendingScore(didHash)
Chain-->>Checker : {exists, proposedAt, finalizableAt, data, evidenceRoot}
Checker->>Policy : decideCheckerAction(pending, own, window, now, tolerance, grace)
alt Agrees and window open
Policy-->>Checker : skip
else Agrees, window passed, primary not yet late
Policy-->>Checker : defer-finalize
else Agrees and window passed by the grace
Policy-->>Checker : finalize
Checker->>Contract : finalizeReputation(didHash)
else Disagrees beyond tolerance
Policy-->>Checker : diverged
Checker->>Store : recordDivergence(...)
end
```

**Diagram sources**
- [index.js:2082-2249](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2082-L2249)
- [epoch-policy.js:160-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L160-L228)
- [chain.js:1167-1208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1167-L1208)

**Section sources**
- [index.js:2082-2249](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2082-L2249)
- [epoch-policy.js:160-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L160-L228)
- [chain.js:1167-1208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1167-L1208)

### Divergence Detection Mechanism
- Factor-level comparison
  - Compares each of the six stored factors and reports deltas where they differ.
  - Uses both total difference and maximum single-factor difference against a bounded tolerance (`DIVERGENCE_TOLERANCE`, 3 by default and at most 10). A factor that cannot be compared counts as a divergence, not as agreement.
- Evidence diagnostics
  - Stores each side’s Merkle evidence root and event counts, under `evidence` (`ownEvidenceRoot`, `proposedEvidenceRoot`, `ownPaymentEvents`, `ownDistinctPayers` and `compareWith`), so auditors can diff evidence sets.
  - Provides a named endpoint for fetching the other side’s evidence.
- Persistence and pruning
  - Divergences are persisted per agent with bounded history and age-based pruning. There is one record per disputed proposal, matched by its `proposedAt`: each checker epoch that still disagrees replaces it, so `at` is the newest sighting and `firstAt` the first, and pruning by age counts from `at` ([store.js:1429-1460](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1429-L1460), [store.js:1471-1480](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1471-L1480)). An agent found slashed, at the batch read or at the guard read before its write, loses its records ([index.js:1847-1852](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1847-L1852), [index.js:1924-1929](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1924-L1929)).

```mermaid
classDiagram
class DivergenceRecord {
+number at
+number proposedAt
+number pendingTotal
+number ownTotal
+object factors
+object? evidence
}
class Store {
+recordDivergence(didHash, divergence, proposedAt, now, evidence)
+getDivergences(didHash)
+pruneDivergences(maxAgeMs, now)
}
Store --> DivergenceRecord : "persists"
```

**Diagram sources**
- [index.js:2217-2249](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2217-L2249)
- [epoch-policy.js:92-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L92-L111)
- [store.js:1444-1480](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1444-L1480)

**Section sources**
- [index.js:2217-2249](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2217-L2249)
- [epoch-policy.js:92-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/epoch-policy.js#L92-L111)
- [store.js:1444-1480](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1444-L1480)

### ERC-8183 Job Registry Integration
- Read-only observation
  - Decodes standardized job lifecycle events and assembles per-job records.
  - Converts terminal jobs into evidence-compatible records without feeding scores directly.
- Safety and rejection rules
  - Refuses self-paid and self-evaluated jobs; expired/refunded jobs produce no evidence.
- Configuration and visibility
  - Disabled unless a registry address is provided; health endpoint reports feed status and chain id. The chain id is asked of the registry's node when a `/jobs/<address>` request is served, and asked again on each one while it is unknown, so `jobsChainId` on `/health` is `null` until a `/jobs` request has had an answer from that node ([index.js:2625-2638](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2625-L2638), [index.js:3569-3571](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3569-L3571)).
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
- [index.js:4279-4331](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4279-L4331)

**Section sources**
- [jobs.js:121-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L121-L137)
- [jobs.js:155-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L155-L170)
- [jobs.js:182-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L182-L253)
- [jobs.js:288-316](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L288-L316)
- [jobs.js:328-343](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L328-L343)
- [index.js:4279-4331](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4279-L4331)

### Scoring Model and Normalized Reputation Scores
- Factors
  - Fee score: measured volume divided by fee unit, capped.
  - Success score: decay-weighted success ratio with pseudo-observations, over the outcomes a payer signed or a token holder recorded.
  - Age score: tenure-based logarithmic curve weighted by recency; 0 for an agent with no payments when verification is on.
  - External score: normalized ERC-8004 feedback, capped at 25.
  - Community score: penalty based on age-weighted flags.
  - Propagation score: inherited trust from counterparties’ hard standing.
- Caps
  - The six factor caps (20, 15, 30, 25, 5 and 5) live in `oracle/score-caps.js`, and a test compares them with the contract’s `MAX_*_SCORE` constants.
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
- [scoring.js:11-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:35-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:57-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L60)
- [scoring.js:90-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L90-L98)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [scoring.js:11-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L11-L19)
- [scoring.js:35-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L35-L38)
- [scoring.js:57-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L57-L60)
- [scoring.js:90-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L90-L98)
- [scoring.js:100-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L100-L110)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

## Dependency Analysis
Key dependencies and relationships:
- `index.js` depends on all core modules to orchestrate the epoch and serve HTTP endpoints.
- `chain.js` depends on ethers and contract ABIs; provides retry wrappers and proposal/finalization methods.
- `payment-scan.js` is pure apart from the log reader `index.js` hands it, which wraps `chain.js`’s backoff. It shares `payments.js`’s transfer topic and `countsAsPayment` rule, and `index.js` does the crediting and checkpointing through `store.js`.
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
Scan --> Payments
Index --> Score["scoring.js"]
```

**Diagram sources**
- [index.js:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L76)
- [chain.js:1-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1-L213)
- [payment-scan.js:42-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L42-L47)
- [store.js:19-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L19-L21)
- [merkle.js:18-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L18-L19)
- [external.js:26-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L26-L44)
- [jobs.js:53-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L53-L76)
- [response-cache.js:35-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L43)

**Section sources**
- [index.js:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L76)
- [chain.js:1-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L1-L213)
- [payment-scan.js:42-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L42-L47)
- [store.js:19-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L19-L21)
- [merkle.js:18-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L18-L19)
- [external.js:26-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L26-L44)
- [jobs.js:53-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/jobs.js#L53-L76)
- [response-cache.js:35-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L43)

## Performance Considerations
- Chunked processing
  - Phase 1 reads use `mapChunked(items, size, mapper, paceMs)` to cap concurrent calls and preserve order. `paceMs` is a wait between chunks, not before the first or after the last.
  - Payment scans split recipients and block ranges to avoid RPC limits. A span a node refuses for its size is read in halves. The blocks of the payments found are then read 10 to a batch on the scored chain, and 8 to a batch on a payment chain together with the recipients' code there, paced as the log reads are ([index.js:1271-1283](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1271-L1283), [payment-chains.js:72-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L72-L77)).
- Concurrent RPC calls
  - Batch independent reads using `Promise.all` within chunks to reduce round trips. The providers in `chain.js` and `external.js` send at most 20 calls in a batch (`MAX_BATCH_CALLS` in `read-retry.js`, `batchMaxCount`).
  - Payer standing lookups are grouped and fetched concurrently, 10 at a time and 1.5 seconds apart (`PAYER_READ_CHUNK`, `PAYER_READ_PACE_MS`).
- Caching strategies
  - Payer standings kept per snapshot block, today's and yesterday's, with a read already in flight shared, so a payer is read once a day rather than every epoch.
  - External factor kept per snapshot, so the epoch, the checker's re-score and every `GET /score` share one reading, unless the evidence changes ([index.js:872-889](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L872-L889)).
  - Byte-bounded LRU response cache for evidence payloads keyed by revision token.
  - Merkle leaves cached against each frozen payment event and roots against each frozen event array, so an agent whose evidence has not changed reuses its root; leaves are also built by hand instead of through the ABI coder (5,000 events took 1,450 ms before and 480 ms after).
  - Badge cache with TTL and short TTL for unavailable states.
- RPC resilience
  - Exponential backoff for view calls and log scans.
  - Distinction between throttling and real errors to avoid resubmitting potentially mempool’d transactions.
  - A sent transaction is waited for `TX_WAIT_SECONDS` (60 by default), replaced once at twice the fee with the same nonce, and then given up on (counted as `txUnconfirmed`). The oracle will not sign a fee above `MAX_FEE_GWEI` or a worst-case cost above `MAX_TX_COST`.

**Section sources**
- [index.js:712-835](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L712-L835)
- [index.js:1775-1829](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1775-L1829)
- [index.js:2609-2616](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2609-L2616)
- [index.js:4333-4370](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4333-L4370)
- [chain.js:239-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L239-L253)
- [read-retry.js:93-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/read-retry.js#L93-L109)
- [response-cache.js:35-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L35-L43)

## Troubleshooting Guide
- Epoch failures
  - Aborted epochs are logged and counted; the guard prevents overlapping runs and protects against nonce collisions.
  - A chain mismatch, or a chain clock more than `MAX_CLOCK_SKEW_SECONDS` from the host’s, aborts the epoch the same way. A payer standing or an ERC-8004 registry the node cannot answer for skips only the agent it belongs to.
  - Payment scan failures do not abort the epoch; they are retried next cycle with checkpoint resume.
- RPC throttling and rate limits
  - Throttled proposals and finalizations are skipped and retried next epoch; metrics distinguish throttling from real errors.
  - View calls retry transient network errors with exponential backoff.
- State persistence
  - Health endpoint probes writability and last persist result; failures surface as unhealthy status. It also answers 503 once two epoch intervals pass with no successful epoch, counted from process start until the first one succeeds.
  - State file writes are atomic (temp + rename + fsync) to avoid corruption. The previous save is kept as `<state>.bak`; an unreadable file falls back to it (`stateSource: backup` on `/health`), and the process stops rather than starting empty when neither is usable.
- Divergence investigation
  - Use `/divergence` endpoints to inspect factor deltas, evidence roots, and recommended comparison endpoint.
  - Ensure checker epoch is shorter than half the challenge window to observe proposals.
  - To follow one agent, the site's Score epochs page (sigvara.xyz/epochs) shows its pending proposal, every past proposal and what became of it, the payments behind its score and whether the checker disagreed, read from the chain, Sigvara's event index (the Arc explorer's when the index does not answer) and both operators' public endpoints. When the checker's latest run recorded nothing for a pending proposal it had disputed, the page says the checker disagreed from the record's `firstAt` until its `at` ([epochs.js:489-496](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/epochs.js#L489-L496)).
- Payment scan canary
  - When no payments are credited, the canary verifies the filter shape; “failed” indicates a broken query, not quietness, and the checkpoint stays where it was so the range is scanned again next epoch.

**Section sources**
- [index.js:1102-1123](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1102-L1123)
- [index.js:1612-1617](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1612-L1617)
- [index.js:2455-2496](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2455-L2496)
- [index.js:3490-3576](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3490-L3576)
- [store.js:630-674](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L630-L674)
- [index.js:4009-4064](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4009-L4064)
- [payment-scan.js:278-354](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L278-L354)

## Conclusion
The oracle’s epoch pipeline ensures deterministic, auditable reputation scoring through:
- Two-phase processing that separates stateless reads from sequential writes.
- Pull-based payment scanning that aligns operator evidence sets.
- Clear primary/checker roles coordinated by challenge windows.
- Robust divergence detection with actionable diagnostics.
- Optional ERC-8183 job observation for future evidence integration.
- Careful performance tuning and resilient error handling to maintain reliability under RPC constraints.
