# API Reference

<cite>
**Referenced Files in This Document**   
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [http-helpers.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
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
This document describes Sigvara’s oracle REST API endpoints relevant to attestation submission, reputation scoring, and evidence access. It covers:

- `/attest` — submit an attestation for a Sigvara agent.
- `/score/:didHash` — preview the computed score for an agent without writing to chain.
- `/evidence/:didHash` — retrieve the payments behind an agent’s score with Merkle proofs.

It also documents authentication, rate limiting, error handling, security considerations, input validation, practical request/response examples, and the routes of the event index, a separate service.

## Project Structure
The oracle is implemented as a Node.js HTTP server that routes requests directly in its main handler. Authentication, body parsing, credential loading, and rate limiting are shared helpers.

```mermaid
graph TB
Client["API Consumer"] --> Server["Oracle HTTP Server<br/>index.js"]
Server --> Helpers["HTTP Helpers<br/>http-helpers.js"]
Server --> Chain["Chain Layer"]
Server --> Payments["Payments Verification"]
Server --> Scoring["Scoring Logic"]
Server --> Store["Persistent State"]
Server --> Merkle["Merkle Utilities"]
Server --> Cache["Response Cache"]
```

**Diagram sources**
- [index.js:1-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L48)
- [http-helpers.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L1-L31)

**Section sources**
- [index.js:1-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L48)
- [http-helpers.js:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L1-L31)

## Core Components
- **Request router**: Centralized HTTP handler dispatches paths such as `/health`, `/attest`, `/score/:didHash`, `/evidence/:didHash`, `/outcomes`, `/flag`, `/flag/resolve`, `/link`, `/jobs/<address>`, `/badge/<address>.svg`, `/metrics`, `/epoch`, and divergence endpoints. A request target must be a path in canonical form: `//evidence/metrics`, `/evidence/../metrics`, absolute-form targets and anything the URL parser would rewrite get `400 bad request target`, and an error a route does not handle itself is logged and answered `500 internal error`.
- **Authentication**: Bearer tokens loaded from environment variables; supports a legacy admin token and named per-service tokens, optionally restricted to a list of scopes.
- **Rate limiting**: In-memory fixed-window limiter keyed by client address and by kind of route, with `X-Forwarded-For` believed only from loopback and from the proxies listed in `TRUSTED_PROXIES`.
- **Payment verification**: Optional verified-payment path where a transaction hash proves payment to the agent’s own address, read from the identity registry.
- **Scoring inputs**: Attestations, flags, external ERC-8004 feedback, measured fee volume, activity, and propagation factors.
- **Evidence and Merkle proofs**: Payment events are exposed with a Merkle root and leaf structure suitable for on-chain verification.

**Section sources**
- [index.js:3609-4018](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3609-L4018)
- [index.js:4390-4472](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4390-L4472)
- [index.js:4104-4159](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4104-L4159)
- [http-helpers.js:100-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L100-L152)
- [http-helpers.js:184-231](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L184-L231)

## Architecture Overview
The oracle exposes read-only and write endpoints. Read endpoints (`/score`, `/evidence`, `/outcomes`) are intentionally unauthenticated but rate-limited. Write endpoints require bearer-token authorization and additional validation, with one exception: `POST /attest` accepts a positive attestation backed by a verified payment without a token, and then records the payment and no outcome. It also takes an outcome the payer signed (`payerOutcome`) without a token, because the signature is the credential.

```mermaid
sequenceDiagram
participant C as "Client"
participant S as "Server index.js"
participant H as "Helpers http-helpers.js"
participant P as "Payments"
participant CH as "Chain"
C->>S : POST /attest { didHash, success, payment, packetId }
S->>H : identifyCaller(headers, credentials)
alt Payments required and success is true
S->>S : no token needed, the payment is the credential for the payment
else Negative, success omitted, or payments off
S->>S : require bearer token
end
alt Payments required
S->>CH : getAgentInfo(didHash)
CH-->>S : agent info
S->>P : verifyPayment(txHash, agentAddress)
P-->>S : credited payer, amount, settledAt
end
S->>S : check cooldown, credit the payment, record the outcome for a token holder
S-->>C : 200 { didHash, attester, totals, payment?, outcomeRecorded? }, or 202 with durable false when the state could not be saved
```

**Diagram sources**
- [index.js:3609-4018](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3609-L4018)
- [http-helpers.js:100-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L100-L152)

## Detailed Component Analysis

### Endpoint: POST /attest
Submits an attestation for a Sigvara agent. The endpoint supports two modes:

- **Verified-payment mode** (`PAYMENT_VERIFICATION=required`): Every attestation carries `payment.txHash`, the settlement of a real payment to the agent’s own address. A positive attestation (`success: true`) can be submitted without a bearer token: the verified payment is the credential for the *payment*, and the payer is read from the transfer log. Without a token it is recorded with no outcome (the response says `"outcomeRecorded": false`), because a settlement hash is public and does not show that the caller paid or saw the work. With a token the outcome is recorded: `true`, `false`, or left out for none. Negative attestations, and any whose `success` is missing or not a boolean, still require a bearer token, unless the request carries the payer's signed outcome in `payerOutcome` instead of `success` (below).
- **Token-only mode** (`PAYMENT_VERIFICATION=off`, the default): A bearer token is always required, and the caller must provide an `attester` identifier.

A browser that posts to `/attest` from another origin sends an `OPTIONS` preflight first. The oracle answers it with 204 and no body, and the proxy adds the CORS headers for the site's origin ([index.js:3600-3607](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3600-L3607)).

#### Request
- Method: `POST`
- Path: `/attest`
- Headers:
  - `Authorization`: `Bearer <token>` (required unless positive + verified-payment mode)
  - `Content-Type`: `application/json`
- Body fields:
  - `didHash` (string, required): 32-byte hex identity hash of the agent. Any casing is accepted and it is stored in lowercase.
  - `success` (boolean): Whether the work was successful. Exactly `true` is what lets a caller without a token through. A token holder may send `true`, `false`, or leave it out for no outcome, and any other value is a `400`.
  - `payerOutcome` (object, optional): An outcome the payer signed, in place of `success`, taken only where `PAYER_OUTCOMES` is on. It holds `payer`, `outcome` (`1` delivered, `2` not delivered), an optional `evidence` (32 bytes, zero when left out), `signedAt` and `deadline` (seconds) and `signature`, at most 1,024 bytes, EIP-712 over `PaymentOutcome(bytes32 didHash, bytes32 txHash, address payer, uint8 outcome, bytes32 evidence, uint64 signedAt, uint64 deadline)` in the domain `Sigvara`, version `1`, on `EXPECTED_CHAIN_ID` (or the payment chain `payment.chainId` names) with `REPUTATION_ADDRESS` as the verifying contract. It needs no token. Sending both `success` and `payerOutcome` is a `400`.
  - `packetId` (string, optional): An optional UUID-like identifier used as corroboration when payment verification is enabled. It is kept only from a token holder, or from whoever carries a payer-signed outcome (where it names the CounterAudit packet that sealed that outcome); a stranger's is ignored, as their `success` is. When a token holder gives an outcome to a payment credited without one, their `packetId` goes on with it unless the payment already has one. It is stored beside the payment and served from `/evidence`, and it is never part of the Merkle leaf. A value that is not 36 hex-or-dash characters is ignored.
  - `payment.txHash` (string, required when payment verification is enabled): Transaction hash used to prove payment to the agent’s own address. A missing or malformed value is a `402` with code `bad_tx_hash`.
  - `payment.chainId` (number, optional): The payment chain the payment settled on, only beside `payerOutcome` and only a chain that is `on`. Naming the scored chain is the same as leaving it out. Anything else is a `400`: `bad_chain_id`, or `payment_chain_off` for a chain this oracle does not count.
  - `attester` (string, optional): Unique ID for the attestation source; required when payment verification is disabled, and ignored when it is enabled, because the attester is then the payer taken from the transfer log.

#### Response
- Success: `200 OK`, the attestation was accepted and saved
  - Fields include `didHash`, `attester`, updated attestation totals (`successful`, `total`), and, when a payment was credited, `payment.txHash`, `payment.amount` (the total of the qualifying senders, in the asset’s base units), `payment.chainId` for a payment chain's payment, and `outcomeRecorded`. The response to a payer-signed outcome also carries `outcomeHash`, the EIP-712 hash of what was recorded.
- Accepted but not saved: `202 Accepted`, with the same fields and `durable: false`. The oracle could not write its state file, so a restart before its next good save would lose what it just recorded, and `/health` answers 503 until a save works. Do not resend: the attestation is recorded in memory and the next save that works keeps it, and a resend is refused (`409` for a settlement already credited, `429` inside the cooldown). The count is `sigvara_oracle_attest_total{result="accepted_not_durable"}`.
- Errors:
  - `400 Bad Request`: Missing or invalid fields, `success` that is not a boolean for a token holder, an unreadable body, or an unknown `didHash`. An error the route's own checks did not expect is answered `bad request`, with its message only in the log ([http-helpers.js:49-56](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L49-L56)). For a payer-signed outcome also `bad_payer_outcome` (malformed, or sent with `success`), `payer_outcomes_off`, `negative_not_accepted` (a "not delivered" where only "delivered" is taken), `outcome_window` (timing) and `bad_signature` (a signature that recovers to someone else, from a payer with no code, is refused after one chain read, before the payment is read); after five bad signatures from one client for one leg in an hour, counted only when the payer is a contract account, the answer is `429` with `bad_signature_throttled` ([index.js:2828-2833](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2828-L2833), [index.js:2902-2905](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2902-L2905), [payer-outcome.js:64-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payer-outcome.js#L64-L70)).
  - `401 Unauthorized`: Missing or invalid bearer token when required.
  - `402 Payment Required`: Invalid payment, self-payment, or other payment-related failure. The `code` field says which (`bad_tx_hash`, `not_found`, `reverted`, `no_transfer`, `below_minimum`, `self_payment`, `before_registration`, `before_bond`), and for a payer-signed outcome `payer_mismatch` when the signer has no leg of its own in the transaction. `before_registration` means the payment settled in a block before the one the agent registered in; the registration's own block counts ([index.js:3848-3851](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3848-L3851), [payment-backed-attestations.md:219-222](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L219-L222)). `before_bond`, since 16 November 2026, means it settled before the agent's first bond, where its evidence starts ([ADR 0013](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md)); the bond's own block counts ([index.js:3860-3863](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3860-L3863), [payment-backed-attestations.md:224-229](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L224-L229)).
  - `403 Forbidden`: The credential is restricted by `ORACLE_SCOPES_<NAME>` to scopes that do not include `attest`, or confined by `ORACLE_AGENTS_<NAME>` to other agents ([index.js:3728-3732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3728-L3732)).
  - `408 Request Timeout`: The request did not arrive in time. The server's `headersTimeout` is 10 seconds and its `requestTimeout` 15, past which Node answers `408` and closes the connection, and a body still arriving 10 seconds after the oracle starts to read it is dropped with its connection, unanswered. `/flag`, `/flag/resolve` and `/link` are held to the same limits ([index.js:4486-4490](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4486-L4490), [http-helpers.js:16-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L16-L19)).
  - `409 Conflict`: Settlement already credited (`replayed`, refused before any chain read when the request carries no outcome to add, [index.js:3744-3754](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3744-L3754)), or the credited payment already has an outcome, which is final (`outcome_recorded`), except that a payer's signed outcome can replace a token holder's inside `PAYER_OUTCOME_WINDOW_DAYS` (14 by default). For a payer-signed outcome both carry `sameOutcome`, and `outcome_recorded` also carries `heldOutcomeHash` when the outcome held is one the payer signed (a token holder's held outcome gives only `sameOutcome: false`), so a carrier sending an outcome again can tell its own from a different one.
  - `413 Payload Too Large`: The body is over 32 KB. `/flag`, `/flag/resolve` and `/link` take up to 1 MB and answer the same way past it. A client still sending has the rest read and dropped, up to eight times the limit, so it can read the answer; past that the oracle cuts the connection ([http-helpers.js:9-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L9-L24)).
  - `429 Too Many Requests`: Rate limited or attestation cooldown active.
  - `502 Bad Gateway`: Upstream RPC failure while reading agent info or verifying payment. The body is `{ error: "could not read the chain", code: "rpc_error" }`, and the provider’s own message is logged and never sent.
  - `503 Service Unavailable`: Not a verdict: the payment's block is not final yet (`unconfirmed`), on either chain since 15 November 2026 ([index.js:3826-3830](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3826-L3830)), or, for a payment chain's payment, it is not found yet or the agent was slashed and this operator does not hold it (`agent_not_seen`). An agent the registry scan does not hold yet goes to the bond check instead, which answers 402 `before_bond` or 503 `bond_not_seen` ([index.js:2739-2758](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2739-L2758)). Since 16 November 2026 it is also `bond_not_seen`, on either chain, while this operator has not read far enough to know whether the agent had bonded by the payment ([index.js:2684-2707](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2684-L2707)). Send it again.

#### Authentication Rules
- If payment verification is enabled and `success === true` (exactly `true`, so `"yes"` is not a positive), no bearer token is required because the verified payment is the credential for the payment. Without a token the payment is recorded and the outcome is not.
- Negative attestations (`success === false`), a missing `success` and any non-boolean value always require a bearer token.
- A token holder reporting an outcome on a verified payment gets that outcome recorded, and can also give a payment credited without one (by the scan, or by a request with no token) its outcome afterwards, once. An outcome that is already recorded is final, except that the payer's own signed outcome can replace a token holder's within `PAYER_OUTCOME_WINDOW_DAYS` of the payment when the payer's is the transaction's only paying leg. A token holder's outcome never replaces a payer's.
- An outcome the payer signed (`payerOutcome`) needs no token, whoever carries it: the signature is the credential. It goes on the signer's own leg and is final for that leg.
- When payment verification is disabled, a bearer token is always required and `attester` must be provided.
- A credential restricted with `ORACLE_SCOPES_<NAME>` that does not include `attest` is refused with `403` even for a positive, payment-backed attestation, because it presented a token. The same holds for a credential confined by `ORACLE_AGENTS_<NAME>`, on an agent it does not list. Sent without a token, the same request is handled as anyone's ([index.js:3728-3732](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3728-L3732)).

#### Input Validation
- `didHash` must be present and must be a 32-byte hex string.
- `attester` is required when payment verification is disabled.
- With payment verification enabled, `txHash` is validated against the chain and linked to the agent’s own address, which is read from the identity registry. The payer is taken from the transfer log, and each sender is held to `PAYMENT_MIN_AMOUNT` on its own.
- Self-payments (from the agent’s own address, or from its operator at the payment’s own block) are rejected ([index.js:2672-2682](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2672-L2682)).
- Cooldown prevents repeated attestations from the same `attester` to the same agent within a configured window. It applies to every attestation except a token holder's report on a payment the oracle has just verified; with verification off, token holders are throttled too. With verification on the cooldown keys on the verified payer.

#### Practical Example
- Request:
  ```
  POST /attest
  Authorization: Bearer <token>
  Content-Type: application/json

  {
    "didHash": "0x...64-hex...",
    "success": true,
    "packetId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "payment": {
      "txHash": "0x..."
    }
  }
  ```
- Response:
  ```json
  {
    "didHash": "0x...64-hex...",
    "attester": "0x...",
    "successful": 1,
    "total": 1,
    "payment": {
      "txHash": "0x...",
      "amount": "1000000000000000000"
    },
    "outcomeRecorded": true
  }
  ```

**Section sources**
- [index.js:3609-4018](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3609-L4018)
- [http-helpers.js:154-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L154-L174)
- [index.js:2739-2758](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2739-L2758)

---

### Endpoint: GET /score/:didHash
Returns a preview of the computed score for an agent without writing to chain. This endpoint is unauthenticated but rate-limited.

#### Request
- Method: `GET`
- Path: `/score/:didHash`
- Query parameters: None defined for this endpoint.
- Path parameter:
  - `didHash` (string, required): 32-byte hex identity hash of the agent.

#### Response
- Success: `200 OK`
  - Fields include:
    - `didHash`
    - `status`: the identity registry’s `AgentStatus` as a number (0 Active, 1 Suspended, 2 Slashed, 3 PendingBond)
    - `scores`
    - `attestations`: the raw tally
    - `weighted` (present only when payment verification is enabled), including weighted attestations, distinct payers, activity (an object with the first and last activity time and a recency weight), trust weight, half-life days, and max per payer. It is what the score was computed from.
    - `flags` (the raw count) and `flagWeight` (the age-weighted one the score charges for)
    - `erc8004AgentId` (when linked)
- The preview uses the same inputs as the epoch, including counterparty standing and the chain’s clock, so two operators’ answers can be compared by hand.
- Errors:
  - `404 Not Found`: The path is not `/score/` followed by a 32-byte hex `didHash`.
  - `429 Too Many Requests`: Rate limited.
  - `502 Bad Gateway`: Upstream RPC failure reading agent info, or a node that could not answer for a payer or the ERC-8004 registry after retries. The body carries `code: "rpc_error"`.
  - `500 Internal Server Error`: Unexpected computation failure.
  - `503 Service Unavailable`: The payers' standings this score needs have not all been read yet (`code: "standings_pending"`), with a `Retry-After` header: 60 seconds while an epoch is running, 2 otherwise. Between epochs a request reads up to ten of them itself, and all requests together no faster than the epoch reads them, so asking again moves the reads on. Counted in `sigvara_oracle_score_standings_pending_total` ([index.js:839-872](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L839-L872), [index.js:4421-4426](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4421-L4426)).

#### Practical Example
- Request:
  ```
  GET /score/0x...64-hex...
  ```
- Response:
  ```json
  {
    "didHash": "0x...64-hex...",
    "status": 0,
    "scores": { ... },
    "attestations": { "successful": 10, "total": 12 },
    "weighted": {
      "attestations": { "successful": 8, "total": 10 },
      "distinctPayers": 5,
      "activity": { "firstActivitySec": 1789734970, "lastActivitySec": 1789944267, "recency": 0.78 },
      "trustWeight": 1,
      "halfLifeDays": 90,
      "maxPerPayer": 4
    },
    "flags": 1,
    "flagWeight": 0.0012,
    "erc8004AgentId": "123"
  }
  ```

**Section sources**
- [index.js:4390-4472](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4390-L4472)

---

### Endpoint: GET /evidence/:didHash
Retrieves the payments behind an agent’s score, including Merkle proofs. This endpoint is deliberately unauthenticated so anyone can audit the evidence.

#### Request
- Method: `GET`
- Path: `/evidence/:didHash`
- Query parameters (optional): `offset`, a whole number from 0, and `limit`, from 1 to 1,000. With either, the answer is one page: the same fields, then `offset`, `next` (where the next page starts, or `null` at the end) and those payments with their proofs. Without them the whole list comes in one body, about 32 MB for an agent at the cap of 25,000 payments ([index.js:4134-4146](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4134-L4146), [README.md:499-503](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L499-L503)).
- Path parameter:
  - `didHash` (string, required): 32-byte hex identity hash of the agent.

#### Response
- Success: `200 OK`
  - Returns JSON containing the agent’s payment events (`evidence`, with `count`) and the Merkle root over them (`evidenceRoot`). Each entry carries its `leaf` and `proof`. The list is in the fixed order the root is built over: by settlement time, then transaction and payer, with a payment chain's after the scored chain's ([README.md:505-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L505-L506)). With no payment chain `on`, it holds every payment of the scored chain; with one `on`, what counted by a whole-minute cut-off before this host's clock ([index.js:4124-4132](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4124-L4132), [payment-chains.js:372-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L372-L386)).
- Errors:
  - `400 Bad Request`: Malformed `didHash`, or an `offset` that is not a whole number or a `limit` outside 1 to 1,000.
  - `429 Too Many Requests`: Rate limited.

#### Merkle Proof Verification
- The response includes a Merkle root and leaf structure committed to by the oracle.
- Consumers can independently recompute the root over the payment events and compare it with the value stored on-chain (`evidenceRoots(didHash)` on `SigvaraReputation`), or check one leaf with `verifyEvidence(didHash, leaf, proof)`. The served `leaf` is a convenience: a verifier should derive it from the payment rather than trust it. Recompute the root in the order served. A root committed before that order was fixed, over payments stored in another order, cannot be rebuilt from what is served; the agent's next proposal can ([README.md:505-511](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L505-L511)).
- The response names the committed fields and leaf order so verifiers do not need to infer them from implementation details.
- `success` is served as `true`, `false` or `null` and enters the leaf as a uint8: 0 failed, 1 succeeded, 2 not reported. A payment found by the scan, or credited without a token, carries no outcome and so reads `null`.
- `counterauditPacketId` appears on an event when the attestation carried a `packetId` that was kept (a token holder's, or one beside a payer-signed outcome), and the response lists it under `unverifiedFields`. It is corroboration, not evidence: the oracle checks only that it is UUID-shaped and never fetches the packet, and it is deliberately not in the leaf. For a payer-signed outcome the packet's public proof names the EIP-712 hash of what the payer signed, so the link can be checked.
- `outcomeSource` says whose word each outcome is: `payer_signed`, `credentialed`, or `null` for none. It is this oracle's label and not part of the leaf. Where `PAYER_OUTCOMES_PUBLISH=on`, a payer-signed entry also carries the signed `payerOutcome`, and the response gives the signing domain as `payerOutcomeDomain`, so a verifier can check that the committed outcome is one the payer signed. A payer's "not delivered" also carries `payerNegative`: `countsFrom` (when it starts to count, or `null`), `settled` (whether this oracle has finished reading the agent's refunds) and `refundTx` (the refund that cancelled it, or `null`). Until it counts, its `success`, and so its leaf, reads `null`. For an agent holding one, `/evidence` judges this by the chain's latest block time, the clock a score uses, and falls back to this host's clock when the chain cannot answer. `countsFrom` is `null` only for a negative recorded without its checked block's time, until an epoch's refund read dates it from `checkedAtBlock` ([index.js:4124-4132](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4124-L4132), [index.js:554-561](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L554-L561)). `payerNegative` is not part of the leaf.
- On an oracle with a payment chain configured ([ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md)), the response also carries `paymentChainCommittedFields` (the committed fields with `chainId` first) and `paymentChains` (each chain's `chainId` and `delaySeconds`), and `evidenceCut` (`quantumSeconds`, `windowSeconds`) once a chain is `on` ([index.js:3284-3295](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3284-L3295)). A payment that settled on a payment chain carries `chainId`, and its leaf has that id first ([index.js:3316](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3316-L3316), [merkle.js:102-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L102-L109)). Payment chains are off by default ([payment-chains.js:43-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L43-L45)), and the one running on 4 November 2026, Elysium testnet on the checker, was in shadow, which credits nothing ([0009-payments-on-base.md:253-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L253-L254)), so no live entry carried a `chainId`.

#### Practical Example
- Request:
  ```
  GET /evidence/0x...64-hex...
  ```
- Response:
  ```json
  {
    "didHash": "0x...64-hex...",
    "evidenceRoot": "0x...",
    "count": 1,
    "committedFields": ["txHash","payer","amount","settledAt","success"],
    "evidence": [
      {
        "txHash": "0x...",
        "payer": "0x...",
        "amount": "1000000000000000000",
        "settledAt": 1700000000,
        "success": true,
        "leaf": "0x...",
        "proof": ["0x..."]
      }
    ]
  }
  ```

**Section sources**
- [index.js:4104-4159](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4104-L4159)
- [README.md:458-497](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L458-L497)

---

### Additional Endpoints Referenced
- `/health`: Health check with operational signals for alerting. It answers `200` when healthy and `503` when not, including while the last state save has failed (`statePersisted: false`). Where the state file is, and what went wrong writing it, are in the log and not in this answer ([index.js:3514-3525](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3514-L3525), [README.md:133-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L133-L136)). `agents` is `{ bonded }`: the agents the registry scan holds, each from its first bond, the only ones read and scanned for (ADR 0013, section 8); two operators that have read the same blocks report the same ([index.js:3528-3530](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3528-L3530)). A checker's also carries `watcherSeenMs`, when the divergence watcher last read its `/divergence` (`null` since a restart), which `scripts/check-live.mjs services` reads to notice a stopped watcher ([index.js:3533-3534](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3533-L3534)). With a payment chain configured it also reports `paymentChains`, each chain's `mode`, `asset`, `fromBlock`, `feeUnit`, `minAmount`, `delaySeconds`, `lastBlock`, `lastBlockTs` and `lastScan` but never its RPC URL, and `paymentChainHold`, what held back the last epoch or `null`. Both are absent otherwise ([index.js:3564-3570](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3564-L3570), [payment-chains.js:461-479](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L461-L479)). `lastScan` says `wouldCredit` for a chain in shadow and `credited` for one that is `on`, and carries `readLimited` when a step stopped at `MAX_READS` ([index.js:1434-1443](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1434-L1443)).
- `/outcomes?since=<ms>`: The payer-signed outcomes this oracle has taken, oldest first, 500 to a page, for other operators to import and anyone to check. Unauthenticated; `404` unless `PAYER_OUTCOMES` and `PAYER_OUTCOMES_PUBLISH` are on, and `400` for a `since` that is not a time in milliseconds.
- `/flag` and `/flag/resolve`: Token-gated flag management affecting scores (scope `flag`). A credential clears only the flags it raised, newest first, so `resolved` can be less than `count` while `after` is above zero. `admin` clears any flag, and is the only credential that can clear one with no recorded raiser: one raised before flags recorded who raised them, or one whose name a rollback to an older build dropped. With no credentials configured, every caller clears any flag ([index.js:4226-4228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4226-L4228), [store.js:163-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L163-L193)). While a save is failing they answer 202 with `durable: false`, as `/attest` and `/link` do. Neither is idempotent: a flag sent twice is two flags, and a resolve sent twice clears another one, so resend one only with the `requestId` it was first sent with. Both take an optional `requestId`, a string of 1 to 128 characters (`null` counts as none), and answer 400 to any other value. The reply to a request that carried one is kept for a day, keyed on the credential, the route, the agent and the id, at most 1,000 per credential, in memory only, so a restart forgets it. The same request again is answered with that reply and `"replayed": true` and changes nothing: 200, or 202 with `durable: false` while saves still fail ([index.js:3434-3465](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3434-L3465), [index.js:4176-4180](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4176-L4180), [index.js:4220-4224](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4220-L4224)).
- `/link`: Link a Sigvara agent to an ERC-8004 identity (token-gated, scope `link`). A `didHash` nobody registered answers `403` with `didHash is not a registered Sigvara agent; refusing to link`, before the ERC-8004 registry is read, and an identity the agent's operator does not own answers `403` with `ERC-8004 agent is not owned by this agent's Sigvara operator; refusing to link` ([index.js:4268-4282](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4268-L4282)). When the node cannot answer for the agent or the identity's owner it answers `502` with `code: "rpc_error"`, and does not call the identity unowned ([index.js:4261-4279](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4261-L4279)). An agent can also link itself on chain with the identity's `sigvara` metadata key, which needs no credential and applies over a `/link` link on an oracle that reads such links ([integration.md:176-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/integration.md#L176-L205), [index.js:995-1006](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L995-L1006)).
- `/jobs/<address>` — Observation-only ERC-8183 jobs data. It answers `501` with code `jobs_disabled` when no registry is configured.
- `/badge/<address>.svg` — Embeddable SVG badge showing finalized score state.
- `/metrics` — Prometheus metrics.
- `/epoch` — Manual epoch trigger (token-gated, scope `epoch`).
- `/divergence` and `/divergence/:didHash`: Checker-mode disagreement records. A primary answers `404` with the error `not_a_checker`. A record holds `at`, `firstAt`, `proposedAt`, `pendingTotal`, `ownTotal`, `factors` and `evidence`, and `/divergence` adds each one's `didHash`. There is one record per disputed proposal: each checker epoch that still disagrees replaces it, so `at` is the newest sighting and `firstAt` the first (absent on a record saved before the field existed). `/divergence` returns the 100 newest by `at`, and its `total` counts records, one per disputed proposal however many epochs found it ([store.js:1502-1518](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1502-L1518), [index.js:4037-4062](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4037-L4062)).

These endpoints share the same authentication and rate-limiting patterns described below.

**Section sources**
- [index.js:4161-4290](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4161-L4290)
- [index.js:4292-4349](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4292-L4349)
- [index.js:4351-4388](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4351-L4388)
- [index.js:3580-3598](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3580-L3598)
- [index.js:4021-4076](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4021-L4076)

---

### Event index: GET /events and GET /health
The event index is a separate service at `https://index.sigvara.xyz`, not a route of the oracle ([operations-runbook.md:393-398](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L393-L398)). It serves public chain data, takes no token, and answers only `GET`, `HEAD` and `OPTIONS` ([indexer.js:306-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L306-L312), [indexer.js:367-372](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L367-L372), [event-index.md:58-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L58-L59)). The one request limit it sets itself is on building a new `/events` answer: 120 a minute per client, with the client read through `TRUSTED_PROXIES`. Past that, a question whose answer is not in its cache gets `429` with `Retry-After: 60` ([indexer.js:325-328](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L325-L328), [indexer.js:333-350](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L333-L350), [indexer.js:384](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L384-L384)).

`GET /events` returns logs of the indexed contracts in chain order, in a body holding `chainId`, `fromBlock`, `toBlock`, `toBlockTime`, `logs` and `next` ([event-index.js:225-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L225-L232)). Every parameter is optional. One it cannot use answers `400`, and the route answers `503` until something is indexed ([event-index.js:134-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L134-L139), [indexer.js:379-382](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L379-L382)).

| Parameter | Meaning |
|---|---|
| `address` | One or more of the indexed contracts, comma separated |
| `topic0` | Up to 20 event topics, comma separated |
| `topic1` | One 32-byte value, such as an agent's didHash |
| `fromBlock` | Leave out older blocks |
| `limit` | At most this many logs, from 1 to 5,000, which is the default |
| `after` | The `next` cursor of an earlier answer: the logs after it |

One answer holds at most 5,000 logs and 4 MiB of them as JSON, though always one log when one matches ([event-index.js:18-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L18-L23), [event-index.js:211-224](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L211-L224)). When more match, `next` is a cursor, the block and log index of the answer's last log in decimal (`<block>-<logIndex>`), and otherwise it is `null` ([event-index.js:24-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L24-L25), [event-index.js:167-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L167-L168)). A reader asks again with `after` set to `next` until it is `null`, then reads the blocks after that last answer's `toBlock` from the chain. `toBlock` says the history is whole only on the answer whose `next` is `null`, so a reader that stops at an earlier page and reads the chain from its `toBlock` misses logs ([event-index.md:50](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L50-L50)). The whole testnet history, about 750 logs and 400 KB on 4 November 2026, fits in one answer, so `next` is `null` today unless `limit` asks for less ([event-index.md:50](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L50-L50)).

The index holds at most `INDEX_MAX_LOGS` logs, 100,000 by default. At the limit it stops reading on and keeps answering with what it has, so `toBlock` stops moving and a reader takes the later blocks from the chain. A node's answer past 8 MiB is asked for in pieces, each added as it arrives, a save writes in pieces, and the answer cache holds at most 32 MiB ([indexer.js:81-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L81-L83), [indexer.js:97-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L97-L100), [indexer.js:211-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L211-L245), [indexer.js:320-324](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L320-L324), [event-index.md:56](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L56-L56)). `scripts/check-live.mjs` fails from 80% full ([check-live.mjs:225-226](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L225-L226)).

`GET /health` answers `200` while the index has polled in the last few minutes and is at most 3,600 blocks behind the finalized head, and `503` otherwise, or once the index is full (`full: true`). It reports `ok`, `chainId`, `fromBlock`, `toBlock`, `toBlockTime`, `head`, `behind`, `logs`, `maxLogs`, `full`, `lastPollAt`, `lastOkAt`, `lastError` and `commit` ([indexer.js:91](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L91-L91), [indexer.js:286-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L286-L304), [event-index.md:63](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L63-L63)).

**Section sources**
- [event-index.md:31-63](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L31-L63)
- [event-index.js:134-233](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L134-L233)
- [indexer.js:320-388](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L320-L388)

## Dependency Analysis
The following diagram shows how the core endpoints depend on shared modules.

```mermaid
graph LR
A["/attest"] --> H["identifyCaller()"]
A --> R["rateLimited()"]
A --> V["verifyPayment()"]
A --> S["store attestations"]
B["/score/:didHash"] --> H
B --> R
B --> M["measuredFactorsFor()"]
B --> C["computeScore()"]
E["/evidence/:didHash"] --> R
E --> ME["getPaymentEvents()"]
E --> MR["buildEvidenceBody()"]
```

**Diagram sources**
- [index.js:3609-4018](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3609-L4018)
- [index.js:4390-4472](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4390-L4472)
- [index.js:4104-4159](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4104-L4159)
- [http-helpers.js:100-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L100-L152)
- [http-helpers.js:184-231](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L184-L231)

**Section sources**
- [index.js:3609-4018](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3609-L4018)
- [index.js:4390-4472](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4390-L4472)
- [index.js:4104-4159](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4104-L4159)
- [http-helpers.js:100-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L100-L152)
- [http-helpers.js:184-231](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L184-L231)

## Performance Considerations
- `/score` performs multiple chain reads (agent info, payer standing, external score when linked). It is rate-limited even though it is public.
- `/evidence` may rebuild a Merkle tree over payment events on cache misses; it is rate-limited to bound first-request cost.
- `/attest` validates payments and updates persistent state; it is rate-limited and uses a per-attester cooldown.
- Metrics expose counters for rate limits, RPC errors, attestations accepted/rejected, and more.
## Troubleshooting Guide

### Authentication Failures
- `401 Unauthorized` on `/attest` occurs when:
  - A negative attestation is submitted without a bearer token.
  - `success` is missing or is not exactly `true`, with no bearer token.
  - Payment verification is disabled and no bearer token is provided.
  - The bearer token does not match any configured credential, and the request needed one.

- `403 Forbidden` on a write route occurs when the credential is restricted by `ORACLE_SCOPES_<NAME>` to scopes that do not include the one the route needs (`attest`, `flag`, `link` or `epoch`). It also occurs on `/attest`, `/flag`, `/flag/resolve` and `/link` when `ORACLE_AGENTS_<NAME>` confines the credential to other agents.

- Credentials are loaded from:
  - `ORACLE_ADMIN_TOKEN` (legacy admin token).
  - `ORACLE_TOKEN_<NAME>` variables (per-service tokens).

- `ORACLE_SCOPES_<NAME>` takes a comma-separated list of scopes for the credential `ORACLE_TOKEN_<NAME>`. A credential with no such variable keeps every scope, and `admin` is never restricted. An unknown scope, or a restriction naming a credential that does not exist, stops the process at startup.
- `ORACLE_AGENTS_<NAME>` takes a comma-separated list of didHashes and confines the credential `ORACLE_TOKEN_<NAME>` to those agents on `/attest`, `/flag`, `/flag/resolve` and `/link`. A credential with no such variable, or a blank one, may write about every agent, and `admin` is never confined. A variable that lists no didHash, such as `,`, confines the credential to no agent at all, which the startup line shows as `<name>=0`. An entry that is not a didHash, or a variable naming a credential that does not exist, stops the process at startup ([http-helpers.js:396-435](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L396-L435), [index.js:4524-4526](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4524-L4526)).

- Tokens are matched using constant-time comparison against `Authorization: Bearer <token>`. A token shorter than 32 characters still works but is named in a startup warning.

**Section sources**
- [index.js:3679-3690](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3679-L3690)
- [http-helpers.js:100-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L100-L152)

### Rate Limiting
- Fixed-window rate limiter:
  - Window: 60 seconds.
  - Max: 60 requests per key per window.
  - Key: the caller and the kind of route. Writes, `/evidence`, `/divergence` and the other reads each have their own bucket, so a flood against one cannot use up another’s allowance (the watcher polls `/divergence`). The write routes are metered before they are authorised, so guessing at a token is throttled too. The badge route limits only a cache miss.
  - Caller: the socket address, or the address in `X-Forwarded-For` when the connection arrives from loopback or from a proxy listed in `TRUSTED_PROXIES`. Behind a reverse proxy the socket address is the proxy’s, so without `TRUSTED_PROXIES` every visitor shares one bucket.

- Responses:
  - `429 Too Many Requests` with `{ error: "Rate limited" }`.

**Section sources**
- [http-helpers.js:184-231](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L184-L231)
- [http-helpers.js:233-441](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L233-L441)

### Attestation-Specific Errors
- `400 Bad Request`:
  - Missing `didHash`, or a `didHash` that is not a 32-byte hex string.
  - Missing `attester` when payment verification is disabled.
  - Unknown `didHash`.
  - `success` that is not `true`, `false` or omitted, from a token holder.
  - A body that is not valid JSON.
  - An error the route's own checks did not expect, answered `bad request` with its message only in the log.
  - A payer-signed outcome that is malformed, a signature over 1,024 bytes included, or sent with `success` (`bad_payer_outcome`), a "not delivered" where only "delivered" is taken (`negative_not_accepted`), timing outside its window (`outcome_window`), or a signature that is not the payer's (`bad_signature`).

- `402 Payment Required`:
  - Invalid payment (`code` is `bad_tx_hash`, `not_found`, `reverted`, `no_transfer` or `below_minimum`), or a settlement older than the oldest payment the oracle still keeps, or than it keeps for that agent once the caps have forgotten its oldest dropped payments (`settlement_too_old`).
  - Self-payment detected (`code` is `self_payment`).
  - A payment in a block before the one the agent registered in (`code` is `before_registration`, [index.js:3848-3851](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3848-L3851)).
  - A payment made before the agent's first bond (`code` is `before_bond`, [index.js:3860-3863](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3860-L3863)); the bond's own block counts.
  - A payer-signed outcome whose signer has no leg of its own in the transaction (`code` is `payer_mismatch`).

- `403 Forbidden`:
  - The credential is restricted to scopes that do not include `attest`.

- `408 Request Timeout`:
  - The headers took more than 10 seconds, or the whole request more than 15. A body still arriving 10 seconds after the oracle starts to read it is dropped with its connection instead, unanswered. The same applies to `/flag`, `/flag/resolve` and `/link`.

- `409 Conflict`:
  - Settlement already credited (`replayed`), refused before any chain read when the request carries no outcome to add.
  - The credited payment already has an outcome (`outcome_recorded`). For a payer-signed outcome the body carries `heldOutcomeHash` and `sameOutcome`; `sameOutcome: true` means the outcome sent is the one already held.

- `413 Payload Too Large`:
  - The body is over 32 KB. `/flag`, `/flag/resolve` and `/link` take up to 1 MB.

- `429 Too Many Requests`:
  - Rate limited.
  - Attestation cooldown active (includes `remainingSeconds` and `cooldownMs`). It does not apply to a token holder reporting on a verified payment.

- `502 Bad Gateway`:
  - RPC failure reading agent info or verifying payment. It is counted separately from rejected attestations, because a node having a bad minute must not read as a caller trying it on. Retry.

**Section sources**
- [index.js:3718-4018](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3718-L4018)

### Score Endpoint Errors
- `502 Bad Gateway`:
  - Upstream RPC failure reading agent info, or a node that could not answer for a payer or the ERC-8004 registry after its retries (`code: "rpc_error"`). A payer the node could not answer for is never read as having no standing, and a registry never as having no feedback, because that would serve a lower score than the oracle would propose.
- `500 Internal Server Error`:
  - Unexpected computation failure; generic message returned to avoid leaking upstream details.
- `503 Service Unavailable`:
  - The payers' standings the score needs have not all been read yet (`code: "standings_pending"`); ask again after the `Retry-After` seconds.

**Section sources**
- [index.js:4397-4472](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4397-L4472)

### Evidence Endpoint Errors
- `400 Bad Request`:
  - Malformed `didHash`.
  - An `offset` that is not a whole number, or a `limit` outside 1 to 1,000.
- `429 Too Many Requests`:
  - Rate limited.

**Section sources**
- [index.js:4111-4159](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4111-L4159)

## Conclusion
Sigvara’s oracle API provides secure attestation submission, transparent reputation scoring, and auditable evidence with Merkle proofs. Authentication is flexible, supporting both legacy admin tokens and per-service bearer tokens. Public read endpoints are intentionally open but rate-limited. Consumers should handle `429`, `401`, `402`, `403`, `409`, `502`, and `500` responses appropriately, validate inputs, and use `/evidence` for independent verification of the oracle’s claims.
## Appendices

### Authentication Methods
- **Admin token**: `ORACLE_ADMIN_TOKEN` maps to the `admin` credential name.
- **Named tokens**: `ORACLE_TOKEN_<NAME>` variables define per-service credentials; names are lowercased. The name is logged when a flag is raised or cleared and when a credential records an outcome, and the startup line lists the credential names, so deleting one variable revokes exactly that caller.
- **Scopes**: `ORACLE_SCOPES_<NAME>` restricts a credential to some of `attest`, `flag`, `link` and `epoch`. With no variable a credential keeps every scope, and `admin` is never restricted.
- **Agents**: `ORACLE_AGENTS_<NAME>` confines a credential to the didHashes it lists on `/attest`, `/flag`, `/flag/resolve` and `/link`. With no variable a credential may write about every agent, and `admin` is never confined. Besides `admin`, give `attest` to one unconfined service at most: the first outcome a credential records on a payment is final, so a second unconfined service with `attest` could file ahead of the auditor. Only the payer's own signed outcome can replace it, inside `PAYER_OUTCOME_WINDOW_DAYS`. A confined service with `attest` can still file first on the agents it lists ([README.md:79-92](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L79-L92), [index.js:3965-3979](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3965-L3979)).
- **Header format**: `Authorization: Bearer <token>`.
- **Policy enforcement**: Non-loopback binds require at least one configured credential; otherwise startup fails.

**Section sources**
- [http-helpers.js:100-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L100-L152)
- [http-helpers.js:443-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L443-L456)
- [http-helpers.js:352-394](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L352-L394)

### Rate Limiting Policy
- Fixed window: 60 seconds.
- Maximum: 60 requests per key per window.
- Key derivation:
  - Direct socket address for connections that do not come from loopback or a listed proxy.
  - For loopback connections and for proxies listed in `TRUSTED_PROXIES` (comma-separated addresses or CIDR ranges), `X-Forwarded-For` is read from the right: hops that are trusted proxies are skipped and the first address that is not one is the client, so a client that sends a forged prefix gains nothing. An entry that is not an IP address is never used as a key.
  - The key also carries the kind of route (writes, `/evidence`, `/divergence`, other reads), so each kind has its own 60 a minute.

**Section sources**
- [http-helpers.js:184-231](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L184-L231)
- [http-helpers.js:233-441](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js#L233-L441)

### Security Considerations and Best Practices
- Always set bearer tokens before exposing the oracle publicly.
- Prefer per-service tokens for better revocation granularity, and restrict each to the scopes it needs.
- Do not proxy the whole service. The deployment publishes `/health`, `/score/*`, `/evidence/*`, `/badge/*`, `/outcomes` and `POST /attest`, and answers 404 for everything else, so `/flag`, `/flag/resolve`, `/link`, `/epoch` and `/metrics` are reachable only from the host.
- Use `/evidence` to independently verify Merkle roots and payment events.
- Treat `502` as upstream failures and retry with backoff.
- Respect `429` responses and implement exponential backoff.
- Validate all inputs on the client side to reduce unnecessary retries.
- Avoid sending sensitive data in logs or error messages.
