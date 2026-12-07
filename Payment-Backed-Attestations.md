# Payment-Backed Attestations

<cite>
**Referenced Files in This Document**
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js)
- [payment-scan.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js)
- [payments.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js)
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
This document explains how Sigvara’s reputation system turns real on-chain payments into trustworthy attestations. Instead of accepting a caller-chosen attester name, the oracle requires a settlement transaction that moved an accepted ERC-20 token to the agent’s own address. The payer is extracted from the blockchain transfer log, not from the request. Verified payments then contribute to fee volume and tenure, and to the success ratio when the payer signs an outcome or a credentialed caller reports one, while being protected by anti-fraud rules such as self-payment rejection and per-payer diversity caps.

The design intentionally verifies the settled outcome rather than re-executing any payment facilitator protocol. Whether the client paid through x402, EIP-3009, or a direct transfer, the oracle trusts only what can be independently audited: the `Transfer` event recorded on chain.

## Project Structure
Payment-backed attestations are implemented primarily in the oracle layer:

- **Documentation**: describes the policy, configuration, decay, Merkle evidence, and relationship to x402.
- **Payments module**: parses receipts, extracts ERC-20 transfers, validates confirmations, timestamps, amounts, and identity.
- **Payment scanner**: implements ADR 0003 pull-based scanning so operators converge even when no one submits a settlement hash.
- **Tests**: assert verification behavior, error codes, self-payment detection, diversity capping, decay, and multi-sender consistency.

```mermaid
graph TB
Client["Client / x402 Facilitator"] --> OracleAPI["Oracle API"]
OracleAPI --> Payments["payments.js<br/>verifyPayment()"]
OracleAPI --> Scanner["payment-scan.js<br/>planCredits()"]
Payments --> Chain["Ethereum Provider<br/>getTransactionReceipt / getBlock"]
Scanner --> Chain
Payments --> Evidence["Merkle Evidence<br/>txHash, payer, amount, settledAt, outcome"]
Scanner --> Evidence
```

**Diagram sources**
- [payments.js:167-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L285)
- [payment-scan.js:195-271](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L195-L271)
- [payment-backed-attestations.md:92-122](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L92-L122)

**Section sources**
- [payment-backed-attestations.md:1-91](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L1-L91)
- [payments.js:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L1-L27)
- [payment-scan.js:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L1-L40)

## Core Components
- **Settlement verification**: reads a transaction receipt, confirms it succeeded, checks block confirmations, finds ERC-20 `Transfer` logs to the agent, groups them by sender, holds each sender to the minimum amount on its own (a zero-value transfer never counts), and derives the payers from the chain.
- **Identity extraction**: the attester is the largest contributing sender in the settlement, and every qualifying sender is credited as its own payer; this is taken from indexed topics, never from user input.
- **Anti-fraud controls**:
  - Self-payment refusal for both the operator and the agent address.
  - Per-payer contribution cap limiting how much one counterparty can influence `feeScore` and attestation weight (4 points by default, so five payers with no standing of their own fill the factor).
  - Optional trust weighting based on the payer’s external standing.
- **Decay**: each payment carries its block timestamp; older events are weighted by `0.5^(age/half-life)` so reputation reflects recent activity.
- **Pull-based scanning**: operators independently scan confirmed blocks for eligible transfers, applying the same anti-fraud and diversity logic so two honest operators converge.

**Section sources**
- [payments.js:46-103](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L46-L103)
- [payments.js:136-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L136-L285)
- [payments.js:370-375](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L370-L375)
- [payments.js:486-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L486-L518)
- [payment-scan.js:195-271](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L195-L271)
- [payment-backed-attestations.md:165-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L165-L239)

## Architecture Overview
The settlement verification flow proceeds entirely off the oracle’s local opinion and onto the blockchain:

```mermaid
sequenceDiagram
participant Client as "Client"
participant Oracle as "Oracle API"
participant Payments as "payments.verifyPayment"
participant Provider as "Chain Provider"
participant Block as "Block Timestamp"
Client->>Oracle : POST { didHash, success, payment.txHash }
Oracle->>Payments : verifyPayment(provider, cfg, txHash, agentAddress)
Payments->>Provider : getTransactionReceipt(txHash)
Provider-->>Payments : receipt or null
alt Receipt missing or reverted
Payments-->>Oracle : PaymentError(code)
Oracle-->>Client : 402 or 502
else Valid receipt
Payments->>Provider : getBlockNumber()
Provider-->>Payments : head block
Payments->>Payments : check confirmations >= minConfirmations
Payments->>Payments : parse Transfer logs to agent
alt No matching transfer or below minimum
Payments-->>Oracle : PaymentError(code)
Oracle-->>Client : 402
else Valid payment
Payments->>Provider : getBlock(blockNumber)
Provider-->>Block : block with timestamp
Block-->>Payments : settledAt (seconds → milliseconds)
Payments-->>Oracle : { payer, amount, legs, blockNumber, settledAt, txHash }
Oracle-->>Client : 200 verified payer and amount, or 202 with durable false if the state could not be saved
end
end
```

**Diagram sources**
- [payments.js:167-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L285)
- [payments.test.js:122-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L122-L205)

## Detailed Component Analysis

### Settlement Transaction Verification
Verification begins with strict input validation: the settlement hash must be a 64-character hex string. If verification mode is required, an ERC-20 asset address must also be configured. The oracle then fetches the transaction receipt and rejects:

- Missing receipts (unmined or unknown).
- Reverted transactions.
- Transactions without enough confirmations.
- Transfers that do not credit the agent’s registered address.
- Transactions in which no sender paid at least `PAYMENT_MIN_AMOUNT`, or in which every transfer to the agent has a value of zero.

When multiple `Transfer` logs from one sender credit the agent in one transaction, they are summed as that sender’s payment. Each sender is held to the minimum on its own, and a zero-value transfer never counts, because on a standard ERC-20 anyone can emit one naming any sender. Every qualifying sender is credited as its own payer, so the per-payer cap sees who actually paid. The largest contributor names the attestation: it decides the attester identity, the cooldown key and the request-level self-payment refusal.

```mermaid
flowchart TD
Start(["verifyPayment Entry"]) --> ValidateHash["Validate txHash format"]
ValidateHash --> CheckAsset["Check PAYMENT_ASSET configured"]
CheckAsset --> FetchReceipt["Fetch transaction receipt"]
FetchReceipt --> ReceiptValid{"Receipt exists and status = 1?"}
ReceiptValid --> |No| RPCOrRevert["Return rpc_error or reverted"]
ReceiptValid --> HeadBlock["Read current block number"]
HeadBlock --> Confirmations["Compute confirmations"]
Confirmations --> Confirmed{"confirmations >= minConfirmations?"}
Confirmed --> |No| Unconfirmed["Return unconfirmed"]
Confirmed --> ParseLogs["Parse ERC-20 Transfer logs to agent"]
ParseLogs --> HasTransfer{"Any matching transfer?"}
HasTransfer --> |No| NoTransfer["Return no_transfer"]
HasTransfer --> GroupBySender["Group matching transfers by sender"]
GroupBySender --> MinAmount{"Any sender above zero and >= minAmount?"}
MinAmount --> |No| BelowMinimum["Return below_minimum, or no_transfer if every value is zero"]
MinAmount --> ReadBlock["Read block for timestamp"]
ReadBlock --> TimestampValid{"timestamp finite?"}
TimestampValid --> |No| RPCError["Return rpc_error"]
TimestampValid --> ReturnVerified["Return verified payer, amount, legs, settledAt, txHash"]
```

**Diagram sources**
- [payments.js:167-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L285)
- [payments.test.js:152-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L152-L205)

**Section sources**
- [payments.js:167-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L285)
- [payments.test.js:122-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L122-L205)

### ERC-20 Transfer Log Parsing
The parser filters logs by:

- Token contract address matching the configured asset.
- Event signature matching `Transfer(address,address,uint256)`.
- Exactly three topics, indicating indexed `from` and `to`.
- Indexed `to` matching the agent’s registered address.

From the second topic, the `from` address is recovered by zero-padding and extracting the lower 20 bytes. The third topic identifies the payee. The raw `data` field holds the transferred value as a BigInt.

The scan applies the same checks to the logs it fetches (`decodeTransfer`): the emitter must be the configured asset, there must be exactly three topics (a log with four is an ERC-721 `Transfer`), a log flagged `removed` was reorganised away and is dropped, and `data` that is not a single word cannot be an amount.

```mermaid
flowchart TD
Logs["Receipt.logs[]"] --> FilterToken["Match token address"]
FilterToken --> FilterTopic["Match Transfer event signature"]
FilterTopic --> TopicCount{"topics.length === 3?"}
TopicCount --> |No| Skip["Skip non-standard log"]
TopicCount --> |Yes| MatchTo["Match indexed to == agent address"]
MatchTo --> |No| Skip
MatchTo --> ExtractFrom["Extract from from topics[1]"]
ExtractFrom --> ExtractValue["Extract value from data"]
ExtractValue --> PushLeg["Push {from, value}"]
```

**Diagram sources**
- [payments.js:136-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L136-L153)
- [payment-scan.js:153-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L153-L169)

**Section sources**
- [payments.js:136-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L136-L153)
- [payment-scan.js:153-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L153-L169)
- [payments.test.js:98-118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L98-L118)

### Anti-Fraud Mechanisms

#### Self-Payment Detection
A payment is rejected as a self-payment when the payer matches either:

- The address that was the agent’s operator at the payment’s own block.
- The agent’s own address.

This prevents an operator from paying itself for only gas cost and treating the result as indistinguishable from a customer attestation. It raises the floor from free to deliberate but does not fully prevent an attacker from funding a separate wallet.

The check is made for each sender. On the scan, a self-paying sender group is skipped as `self_payment` and the rest of the transaction is credited. On `/attest`, the request is refused with `self_payment` when the largest sender is the operator or the agent address, and any other self-paying leg is skipped, so an operator cannot slip its own leg into a transaction a real customer also paid into.

The operator is the one at the payment's own block on every path, so whether a payment counts does not depend on when it is looked at: a former operator's earlier payment was its own, and a new operator's earlier payment was a customer's. The scan builds that from the operator the identity registry held at the agent's first bond and each `OperatorTransferred` after it (`paymentScan.operatorAt`), and `/attest`, signed outcomes and imports ask the chain at the payment's block (`agentAtPayment`) ([chain.js:279-293](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L279-L293), [chain.js:295-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L295-L318), [payment-scan.js:398-408](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L398-L408), [index.js:2652-2662](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2652-L2662)).

```mermaid
flowchart TD
Payer["Payer address"] --> CompareOperator{"payer == operator at the payment block?"}
CompareOperator --> |Yes| RejectSelf["Reject as self_payment"]
CompareOperator --> |No| CompareAgent{"payer == agentAddress?"}
CompareAgent --> |Yes| RejectSelf
CompareAgent --> |No| Accept["Allow arm's-length payment"]
```

**Diagram sources**
- [payments.js:370-375](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L370-L375)
- [payment-scan.js:245-249](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L245-L249)

**Section sources**
- [payments.js:370-375](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L370-L375)
- [payment-scan.js:245-249](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L245-L249)
- [payments.test.js:345-368](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L345-L368)
- [payment-backed-attestations.md:203-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L203-L239)
- [chain.js:279-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L279-L318)

#### Payments Before Registration
A payment in a block before the one the agent registered in does not count, so whether it counts cannot depend on who reported it or when an operator scanned its block. The registration's own block counts ([payment-backed-attestations.md:219-222](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L219-L222)).

- **On the scan**: It is skipped as `before_bond`, since the scan holds every agent from its first bond and no agent bonds before it registers ([payment-scan.js:255-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L255-L258), [index.js:1258-1259](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1258-L1259)).
- **On `/attest`**: It answers 402 with `before_registration`. The chain is asked about the agent at the payment's own block, so a report and a scan draw the line in the same place, and a read that fails answers 502 with `rpc_error` ([index.js:2652-2661](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2652-L2661), [index.js:3816-3826](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3816-L3826)).
- **On a peer's payer-signed outcome**: The import refuses it with the same code, and tries again later when the chain cannot be read ([index.js:3045-3054](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3045-L3054)).
- **On a payment chain**: The two chains' blocks are unrelated, so the same rule goes by the block's time ([payment-chains.js:20-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L20-L23), [payment-chains.js:671-672](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L671-L672)).

#### Payments Before the First Bond
Under [ADR 0013](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md), live on the Arc testnet operators since 16 November 2026, an agent's evidence starts at its first bond: the block of its first `AgentStatusUpdated` to `Active`, which the identity registry allows only with the minimum stake. A payment before it does not count, and the bond's own block does ([payment-backed-attestations.md:224-229](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L224-L229)). The scan skips it as `before_bond`, `/attest` answers 402 with `before_bond`, the import of a peer's payer-signed outcome refuses it with that code, and on a payment chain the bond block's time decides ([payment-scan.js:255-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L255-L258), [index.js:3827-3839](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3827-L3839), [index.js:3048-3050](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3048-L3050), [payment-chains.js:673-675](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L673-L675)). While this operator has not read far enough to tell whether the agent had bonded by the payment, `/attest` answers 503 with `bond_not_seen` and the import tries again later ([index.js:2664-2687](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2664-L2687)). The registry scan holds an agent only from its first bond (ADR 0013, section 8, on the Arc testnet operators since 29 November 2026), and the epoch and the payment scans read only the agents it holds, so a registration that never bonds is neither held, read nor scanned for ([0013-evidence-starts-at-the-first-bond.md:167-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#L167-L174), [index.js:1595-1597](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1595-L1597)). On Arc testnet an agent registered before block 62914014, when the identity proxy still started agents `Active`, counts from its registration ([chain.js:74-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L74-L79)).

#### Diversity Requirements and Per-Payer Caps
Without a cap, one wallet making many payments would look identical to many wallets making one payment. The system limits each counterparty’s contribution to `maxPerPayer` points of `feeScore` and the equivalent attestation weight. The default configuration (4 points per payer against a 20-point factor) requires five distinct payers with no standing of their own to saturate the factor (three if each has full standing), reducing the effectiveness of small rings.

Trust weighting can raise a reputable counterparty’s effective cap proportionally to their external hard standing, while unknown or freshly created wallets receive no boost.

```mermaid
flowchart TD
Events["Age-weighted events"] --> GroupByPayer["Group by payer"]
GroupByPayer --> ComputeCap["Compute cap per payer<br/>base × trustMultiplier"]
ComputeCap --> ApplyVolume["Cap volume contribution"]
ComputeCap --> ApplyAttestations["Cap outcome weight"]
ApplyVolume --> Score["feeScore from diversified volume"]
ApplyAttestations --> SuccessRatio["diversified success ratio"]
```

**Diagram sources**
- [payments.js:486-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L486-L518)
- [payments.js:416-420](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L416-L420)

**Section sources**
- [payments.js:486-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L486-L518)
- [payments.test.js:370-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L370-L442)
- [payment-backed-attestations.md:203-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L203-L239)

### Valid Attestation Formats and Transaction Hash Validation
A valid positive attestation includes:

- `didHash`: the agent’s DID hash.
- `success: true`.
- `payment.txHash`: a 32-byte hexadecimal transaction hash.
- `payment.chainId`: optional, the payment chain the payment settled on, and only with a payer-signed outcome.

The oracle does not accept a caller-supplied attester identity; the payer comes from the transfer log.

A payer-signed outcome replaces `success` with `payerOutcome`: the payer’s address, `outcome` (`1` delivered, `2` not delivered), an optional 32-byte `evidence`, `signedAt`, `deadline` and an EIP-712 `signature` over the payment. It needs no token. A signature that recovers to someone else, from a payer with no code, is refused (`bad_signature`) after one read of the payer's code, before the payment is read; otherwise the oracle checks that the payer has its own leg in the transaction before it checks the signature. A signature is at most 1,024 bytes. Sending `success` and `payerOutcome` together is refused.

A request with no token records the payment, as fee volume and tenure. A settlement hash alone records no outcome: it is public, so whoever submits one has not shown that they paid or that they saw the work, and the first credit for a settlement is final. The response says which happened with `outcomeRecorded`. An outcome needs the payer’s signature or a write credential. The payer can sign, as EIP-712 typed data over that payment, that the work was delivered (ADR 0006), and anyone can carry the signature in `payerOutcome` with no token; the Arc testnet operators have taken these since 31 October 2026, positive ones only. A token holder can also add an outcome. Either can be added to a payment that was credited without one, once: a recorded outcome is final, except that the payer’s own signed outcome can replace a token holder’s within `PAYER_OUTCOME_WINDOW_DAYS` (14 by default) of the payment, when the payer’s is the transaction’s only paying leg. An oracle with no credentials configured at all, which only a loopback bind may run, treats every caller as a token holder.

Negative attestations still require a write credential because they directly reduce the score, and a verified payment proves money moved but never that the work failed. A payer’s signed "not delivered" needs no token, but only an operator running `PAYER_OUTCOMES=both` takes it; under `positive` it is refused (`negative_not_accepted`). Both testnet operators have run `both` since 11 November 2026, so the hold below applies there. Without a token, anything other than `success: true` returns 401. The responses are 200 (accepted and saved), 202 (accepted, but the state file could not be saved: `durable: false`, do not resend), 400 (malformed body or unknown agent), 401, 402 (`code` says why the payment did not check out), 403 (a credential limited to other scopes), 408 (headers that take more than 10 seconds, or a request that takes more than 15), 409 (`replayed`, or `outcome_recorded` when the outcome is already set), 413 (a body over 32 KB), 429 (the cooldown, or the limit of 60 requests a minute per caller; the cooldown applies to every attestation except a token holder's report on a payment the oracle verified in the same request, and is set only after a credit succeeds, so a refused replay does not arm it) and 502 (the RPC failed, which is not a verdict on the payment).

Under [ADR 0011](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0011-who-rules-negative-outcomes.md) the only answer to a payer's "not delivered" is a refund. An oracle that takes one holds it for `PAYER_NEGATIVE_HOLD_DAYS` (7) from the time of the block its signature was checked at, which every operator records with the outcome, so all of them start the hold together. The hold never starts before the payer's `signedAt`, whatever block it was checked at. An operator that took the same negative at a later block than another moves its hold to the earlier block when it imports the outcome, once the outcome checks at that block, so the hold runs from the first acceptance. The hold keeps its length and so ends sooner, and a refund found after the new end no longer cancels it and is read again ([negative-hold.js:48-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/negative-hold.js#L48-L68), [index.js:3061-3106](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3061-L3106)). Each epoch reads the held negatives' refunds for at most ten minutes in all, the most urgent first, and checks the time before each negative and each read; each chain's head is read once an epoch, and what an epoch does not reach is read first in the next ([negative-hold.js:237-266](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/negative-hold.js#L237-L266), [index.js:509-610](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L509-L610)). A negative recorded without its block's time is dated from `checkedAtBlock` on its payment's chain at the next refund read, as an importing operator dates it, and the time is saved ([index.js:547-554](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L547-L554)). Once its refund read is final, a negative keeps the hold end it was read against, so a later change of `PAYER_NEGATIVE_HOLD_DAYS` does not move it ([index.js:586-588](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L586-L588)).

A transfer from the agent to that payer, in the payment's asset and on its chain, of at least the payment's amount, in a block after the payment's and by the hold's end, cancels it for good; a partial refund does not. Blocks share whole-second times, so a refund in the next block counts even in the same second as the payment. A refund is not used up: one that meets the terms of several negatives cancels each of them ([negative-hold.js:1-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/negative-hold.js#L1-L22), [negative-hold.js:200-207](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/negative-hold.js#L200-L207)).

Each epoch reads the agent's transfers to the payer from where the last read stopped, before any evidence is chosen, up to the scored chain's safe head (its head less the payment scan's confirmations) or a payment chain's `finalized` block. Each negative's budget is at least 50 log reads an epoch, and more when that would not reach the hold's end by the time the negative counts, judged by the chain's block rate since the payment; all of them together get at most 10 minutes an epoch. A read stops once it has passed a block at or after the hold's end. A span the node refuses for its size is read in halves; a single block no answer can hold is passed over, read as holding no refund, and named in the log; and the oracle checks each log's sender and recipient itself, whatever the node's filter returned ([negative-hold.js:177-207](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/negative-hold.js#L177-L207)). Reads use the scans' exponential backoff, and on a payment chain each has a 30-second deadline, as the scan's reads do. A read that fails keeps how far it got, and the next epoch goes on from there. A read that has passed the hold's end with no refund is believed only if the same filter, turned round, finds the payment itself, as the payment scan's canary does; otherwise that epoch's read is dropped and done again ([negative-hold.js:123-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/negative-hold.js#L123-L235), [index.js:509-614](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L509-L614)). The log says `not refunded, so it counts` or `refunded, so it does not count` when a read settles, `could not read refunds for` when one fails, and `this epoch's time for reading them is spent` when the 10 minutes ran out first.

The negative counts from an hour after the hold ends, once that read has passed the hold's end with no refund. Until then its `success` reads `null` in the evidence, the score, the root and the checker's audit alike, and an operator whose read is not finished when the negative is due skips the agent for that epoch rather than read it differently from the other operator. Only a negative in the agent's evidence holds it: one on a payment chain this operator has not switched `on` is not in its evidence, and one on a chain it no longer configures is not read. A primary also skips an agent whose negative starts to count after the agent's evidence cut-off and before a proposal could land, since the checker reads the evidence at the proposal's own time ([negative-hold.js:1-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/negative-hold.js#L1-L22), [index.js:2022-2039](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2022-L2039)).

```mermaid
classDiagram
class AttestationRequest {
+string didHash
+boolean success
+Payment payment
}
class Payment {
+string txHash
}
class VerifiedPayment {
+string payer
+bigint amount
+number blockNumber
+number settledAt
+string txHash
}
AttestationRequest --> Payment : "contains"
Payment --> VerifiedPayment : "verified on chain"
```

**Diagram sources**
- [payment-backed-attestations.md:24-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L44)
- [payments.js:167-173](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L173)

**Section sources**
- [payment-backed-attestations.md:24-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L24-L90)
- [payments.js:167-173](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L173)
- [payments.test.js:182-187](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L182-L187)

### Block Confirmation Requirements
The oracle computes confirmations as `head - receipt.blockNumber + 1` and compares them against `PAYMENT_MIN_CONFIRMATIONS`. The pull scanner uses a higher floor for unattended scanning to avoid crediting potentially reorganized blocks. Since 15 November 2026 both also wait until the payment's block is at or below the chain's `finalized` block ([payments.js:199-212](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L199-L212), [index.js:1202-1210](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1202-L1210)); on Arc that is within a block of the head.

- Attested path: configurable confirmation threshold, defaulting to one.
- Scanned path: at least six confirmations unless explicitly raised.

The default of one is a statement about the chain. Arc's documentation says that once its consensus layer commits a block the block is final, with no reorganization risk ([system overview](https://docs.arc.io/arc/concepts/system-overview)), so on Arc a receipt the node serves is already settled. That is the chain operator's statement. We measured it on Arc mainnet for 24 hours from 12 November 2026: a head hash read every minute from three endpoints and read again later never differed, over 4,240 samples, though the three endpoints are not independent views of consensus ([launch-checklist.md:86](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/launch-checklist.md#L86-L86)). A chain without that finality needs a higher `PAYMENT_MIN_CONFIRMATIONS`. The settlement hash stays recorded as used. If a reorganization removed a credited transaction anyway, [ADR 0012](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0012-a-credit-a-reorganization-removed.md) takes the credit back. Each epoch reads every credit once more after its block is final: its receipt, or where the node no longer serves it (Arc's public endpoints keep about 20 days), the block's transactions and logs ([credit-reread.js:72-92](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/credit-reread.js#L72-L92)). One the chain no longer holds gets `removedAt`, the time of the finalized block it was read against, and evidence leaves it out from then on, so every root made before still reproduces. An answer that could be the node's rather than the chain's removes nothing. `/evidence` lists removed credits under `removed` and `/health` counts them as `creditsRemoved` ([index.js:3368-3382](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3368-L3382)). A read-only run over the checker's 1,882 credits on 14 November kept every one.

**Section sources**
- [payments.js:186-198](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L186-L198)
- [payment-scan.js:101-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L101-L117)
- [payments.test.js:158-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L158-L162)

### Pull-Based Scan, Pacing, and Canary
`payment-scan.js` finds payments without waiting for anyone to submit them, so two operators with the same chain view converge. It is off by default (`PAYMENT_SCAN_ENABLED=1` turns it on) because enabling it changes scores, and it must be on for every operator or for none.

- **Credits**: A scanned payment is credited with no outcome. It counts toward fee volume and tenure and stays out of both sides of the success ratio. Every refusal is named: `self_payment`, `below_minimum`, `zero_value`, `already_credited` and `before_bond`, which also covers a payment from before the registration ([0003-evidence-intake.md:110-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L110-L111), [payment-scan.js:255-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L255-L258)).
- **Query shape**: Recipients are batched 50 to a `getLogs` call, over block ranges of `PAYMENT_SCAN_CHUNK` (the log chunk size, 2000 by default). A span the node refuses for its size is asked for in halves, at the same pace ([payment-scan.js:487-490](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L487-L490), [log-spans.js:61-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/log-spans.js#L61-L83)).
- **Pacing**: `PAYMENT_SCAN_PACE_MS` (500 ms by default, 0 to opt out) spaces the calls. Both Arc endpoints limit with a bucket of about 60 requests: back-to-back calls were refused about 60% of the time, 250 ms cleared the first 60 and then failed every call, and 500 ms sustained 72 of 72. It applies only between calls, so a steady scan of one chunk pays nothing. The blocks of the payments it finds are read for their times 10 to a batch, at the same pace ([index.js:1266-1278](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1266-L1278)).
- **Canary**: A `getLogs` that matches nothing looks the same whether nobody was paid or the filter is wrong. When a scan credits nothing, it re-runs the same filter shape for one recipient and one block against the newest settlement the operator holds, of any agent ([payment-scan.js:307-332](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L307-L332)). `passed` means the empty range was empty. `failed` means the range is unverified, so the checkpoint is held and the whole range is scanned again at the next epoch. `unavailable` (no settlement to point at, or the RPC could not answer) never holds the checkpoint.
- **Checkpoint**: It stops one block short of the earliest credit whose block time could not be read, so that payment is retried rather than skipped. It also reads no further than the last block the registry scan has read, as the link scan does, and leaves the rest to the next epoch: transfers are asked for only to the agents whose bond that scan has read, so past it a payment to an agent that bonded since would be passed over for good ([index.js:1200-1210](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1200-L1210)).
- **Order**: Two operators credit the same payments in different orders, so the evidence root is built over one fixed order, by settlement time, then transaction and payer ([payment-chains.js:353-362](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L353-L362), [README.md:485-488](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L485-L488)).

**Section sources**
- [payment-scan.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js)
- [adr/0003-evidence-intake.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md)

### Payment Chains (ADR 0009)
A payment chain is a chain the oracle only reads payments from, by the same pull scan, so a payment an agent receives there can enter its score without anybody reporting it. Identities, bonds, proposals and scores stay on the scored chain ([payment-chains.js:6-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L6-L9), [ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md)).

A payment on a payment chain from an address that had already been named the agent's operator, at its first bond or by a later `OperatorTransferred`, by the time of the payment is refused as `self_payment`, and one from an address named later stops counting from the time it was named. Both read only the scored chain's operator changes up to a time every operator's registry scan has passed, so an ownership change cannot turn a former operator's payment into a customer's ([payment-chains.js:26-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L26-L29)). An address that was the operator only before the first bond is not barred; it can do no more than a wallet that never was the operator ([0013-evidence-starts-at-the-first-bond.md:178-180](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#L178-L180)). Each answer from a payment chain's RPC is read up to 8 MiB, before and after decompression, and up to 10,000 logs; a larger one is asked for in halves without moving the cursor ([payment-chains.js:88-89](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L88-L89)). A single block that stays too large for one address is passed over for that address and logged, and the scan moves on, so such a block costs that agent its payments in that block and nothing else ([payment-chains.js:580-583](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L580-L583), [payment-scan.js:455-459](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L455-L459)).

This is off by default: with `PAYMENT_CHAIN_IDS` unset none of this runs, and only the fixed evidence order applies, which holds with or without a chain ([payment-chains.js:43-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L43-L45)). Base Sepolia (84532) is the first chain the ADR names, on testnet only, and since 7 November 2026 it has counted on both operators, `on` from block 55462500 at about 01:55 UTC ([simulation.md:88-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#L88-L156), [0009-payments-on-base.md:3-6](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L3-L6), [0009-payments-on-base.md:224-229](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L224-L229)). Two plain transfers went through the whole path that day: one from a test wallet whose key signed the outcome, and one from a Base Account whose outcome was checked through ERC-1271. A Wallet MCP x402 payment is still to do. Base mainnet is decided at the mainnet launch ([0009-payments-on-base.md:247](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L247-L247)). Elysium testnet (99801) runs in shadow on the checker only, scanned beside the epoch. In shadow it credits nothing and changes no score ([0009-payments-on-base.md:253-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L253-L254), [operations-runbook.md:706-725](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L707-L726)).

- **Modes**: `PAYMENT_CHAIN_<id>_MODE` defaults to `shadow`, which scans, reports what it would credit and credits nothing ([payment-chains.js:179](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L179-L179), [payment-chains.js:680](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L680-L680)). A shadow scan runs beside the epoch, one run at a time, so the epoch does not wait for a hung endpoint or a flood of payments ([index.js:1459-1470](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1459-L1470), [operations-runbook.md:707-709](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L708-L710)). A flood still spends the scored chain's RPC, one `getCode` for each agent and block with a payment ([payment-chains.js:608-649](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L608-L649)). `on` is scanned inside the epoch, before scoring, and credits ([index.js:1599-1602](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1599-L1602)).
- **Finality**: A payment chain is scanned up to its `finalized` block, because the scored chain's floor of six blocks is 1.2 seconds on Base Sepolia ([payment-chains.js:13-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L13-L14), [payment-chains.js:532-535](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L532-L535)). One scan covers at most `MAX_BLOCKS` blocks and spends at most `MAX_READS` reads on its payments, stopping just before the block that would pass that and saving its place. Those reads go out eight blocks at a time, each block's time and its recipients' code in one batch, paced as the log reads are ([payment-chains.js:72-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L72-L77)). A run keeps stepping until it reaches `finalized` or has spent 10 minutes ([payment-chains.js:481-501](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L481-L501), [payment-chains.js:540-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L540-L541), [index.js:232-234](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L232-L234), [index.js:1384-1386](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1384-L1386)). It also stops before the first block whose time is at or after that of the last block the registry scan has read, found by a binary search only when a step would reach it, and reads the rest at the next epoch. Transfers are asked for only to the agents whose bond that scan has read, and an agent that bonds later counts nothing paid before its bond. Only a chain whose `finalized` block is close to its head reaches that far ([index.js:1388-1394](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1388-L1394), [payment-chains.js:548-565](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L548-L565)).
- **Whose address it is**: A payment counts only when the agent's address has no code, or only an EIP-7702 delegation, on both chains. The code is read at the payment's block there and at the block of the agent's first bond on the scored chain, so the answer does not depend on when an operator scanned ([0013-evidence-starts-at-the-first-bond.md:181-182](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#L181-L182)). Anything else is skipped as `contract_recipient` ([payment-chains.js:15-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L15-L19), [payment-chains.js:288-292](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L288-L292), [payment-chains.js:603-654](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L603-L654)).
- **Registration**: A payment made before the agent registered is skipped as `before_registration`, as `/attest` refuses it on the scored chain, though by the block's time and not its number, since a payment chain's blocks are not the scored chain's ([payment-chains.js:20-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L20-L23), [payment-chains.js:671-672](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L671-L672)). A payment made before the agent's first bond is skipped as `before_bond` the same way, by the bond block's time ([payment-chains.js:24-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L24-L25), [payment-chains.js:673-675](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L673-L675)).
- **Units**: Each chain has its own `MIN_AMOUNT` and `FEE_UNIT`. Amounts are converted into the scored chain's fee units before they are scored, so one cap and one fee unit apply to all of an agent's payments. The stored amount stays the chain's own, because the leaf commits to it ([payment-chains.js:186-188](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L186-L188), [payment-chains.js:422-436](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L422-L436), [index.js:484-486](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L484-L486)).
- **Delay and hold**: A payment counts once it is `DELAY_SECONDS` old, 3600 by default and at least 1800 ([payment-chains.js:57-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L57-L60), [payment-chains.js:294-302](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L294-L302)). An operator whose scan of a chain that is `on` has not passed that far scores and finalizes nothing that epoch, and so does one whose scored-chain scan is too far behind for a proposal to land in time ([payment-chains.js:438-459](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L438-L459), [index.js:1696-1731](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1696-L1731)). A chain in shadow never holds an epoch ([payment-chains.js:450-451](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L450-L451)).
- **One cut-off**: With a chain `on`, a score's evidence is everything that counted by a whole-minute cut-off, one minute before the chain's clock and brought down to where this operator's scans have reached. The payment chains' payments follow the scored chain's, each in the fixed order ([payment-chains.js:314-340](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L314-L340), [payment-chains.js:353-362](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L353-L362), [payment-chains.js:387-420](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L387-L420)). A checker tries every whole minute in the half hour before a proposal, and only once its own scans have passed the proposal's time ([payment-chains.js:342-351](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L342-L351), [evidence-as-of.js:32-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/evidence-as-of.js#L32-L40), [index.js:2134-2141](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2134-L2141)). A proposal is not made when its cut-off is too old to land inside that half hour, nor behind a transaction not seen mined, and a `TX_WAIT_SECONDS` too long for that stops startup ([index.js:2356-2368](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2356-L2368), [index.js:205-211](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L205-L211)).
- **Credits**: A scanned payment is credited with no outcome, as on the scored chain, under a key that carries the chain, so a hash is only compared with hashes from the chain it came from ([index.js:1402-1404](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1402-L1404), [store.js:722-727](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L722-L727)).
- **Reviewers**: The external factor's reviewers are judged on the scored chain's payments only ([index.js:922-946](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L922-L946)).
- **Outcomes**: A payment chain's payment can carry a payer-signed outcome, in the same typed data with that chain's id in the domain. The request names the chain as `payment.chainId`, and only a chain that is `on` may be named ([index.js:3628-3645](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3628-L3645)). The payment is looked up by the rules the scan applies, so whichever of the two reaches it first credits it, once ([payment-chains.js:728-769](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L728-L769)). The signature is checked on that chain at its finalized block, recorded as `checkedAtBlock` so that the other operator reads the same block ([index.js:2776](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2776-L2776)). Until the payment is finalized the answer is a `503` and not a refusal, because finality takes about a quarter of an hour and a carrier should send it again ([index.js:3801-3805](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3801-L3805), [0009-payments-on-base.md:149-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L149-L164)). Every read a payer's outcome costs on a payment chain, its finalized block, block times and the signature check included, has a 30-second deadline, so an endpoint that answers slowly costs a `502` (`rpc_error`), which an import tries again, rather than holding the request, or through the import the epoch ([index.js:2814-2816](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2814-L2816), [payment-chains.js:258-281](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L258-L281)).
- **Before a chain goes `on`**: Both operators need the same values, and switching on or back has an order ([README.md:1187-1196](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1187-L1196)). Still open before Elysium could go `on`: a bound on a flood of payments, which Base Sepolia needs too, whether bridged USDC counts, a provider for each operator, and an endless answer from a hostile endpoint, which might exhaust an operator's memory and has not been tested ([0009-payments-on-base.md:275-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L275-L287)).

**Section sources**
- [payment-chains.js:1-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L1-L46)
- [README.md:1128-1209](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1128-L1209)
- [0009-payments-on-base.md:222-292](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L222-L292)
- [operations-runbook.md:704-765](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L705-L766)
- [0013-evidence-starts-at-the-first-bond.md:178-182](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#L178-L182)

### Edge Cases

#### Partial Payments and Multi-Token Settlements
- **Partial payments**: Multiple `Transfer` logs from one sender in one transaction are summed as one payment. Each sender’s total must be above zero and meet `PAYMENT_MIN_AMOUNT` on its own.
- **Multi-sender settlements**: When several senders credit the agent in one transaction, each qualifying leg is recorded as its own payment from its own payer. The largest contributor names the attestation identity, cooldown key, and request-level self-payment check, and an attested outcome goes on that leg alone; the other legs carry no outcome and count toward fee volume and tenure only. A payer-signed outcome goes on the signer’s own leg instead.
- **Multi-token settlements**: Only transfers of the configured `PAYMENT_ASSET` are considered. Other tokens are ignored.

```mermaid
flowchart TD
Receipt["Transaction receipt"] --> Logs["All Transfer logs"]
Logs --> AssetFilter["Keep only configured asset"]
AssetFilter --> ToFilter["Keep only logs where to == agent"]
ToFilter --> GroupSenders["Group by sender"]
GroupSenders --> MinimumCheck["Each sender above zero and >= minimum?"]
MinimumCheck --> Legs["Qualifying senders become legs"]
Legs --> LargestPayer["Largest leg = attester identity"]
```

**Diagram sources**
- [payments.js:214-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L214-L253)
- [payment-scan.js:195-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L195-L228)

**Section sources**
- [payments.js:214-253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L214-L253)
- [payment-scan.js:195-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L195-L228)
- [payments.test.js:207-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L207-L213)
- [payments.test.js:673-713](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L673-L713)

#### Cross-Chain Considerations
`payments.js` reads one Ethereum-compatible provider, the scored chain's, and the ERC-20 `Transfer` event. A payment chain runs the same scan with a provider of its own ([payment-chains.js:574-595](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L574-L595)), and is described above. There is no cross-chain bridge logic in these modules. For cross-chain use:

- Each chain needs its own oracle instance or provider.
- The configured `PAYMENT_ASSET` must refer to the token contract on that chain.
- Settlement hashes must be valid on the corresponding chain.
- Confirmation depth should account for finality characteristics of the target chain.
## Dependency Analysis
The payment system has clear boundaries between configuration, chain access, verification, and scoring utilities.

```mermaid
graph LR
Config["readConfig()"] --> Verify["verifyPayment()"]
Config --> Diversity["diversifiedVolume() / diversifiedAttestations()"]
Config --> Decay["decayWeight() / decayedVolume()"]
Verify --> Transfers["transfersTo()"]
Verify --> Identity["isSelfPayment()"]
Diversity --> Trust["trustMultiplier()"]
Diversity --> Propagation["propagationScore()"]
Scan["payment-scan.planCredits()"] --> VerifyRules["Same anti-fraud rules"]
```

**Diagram sources**
- [payments.js:46-103](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L46-L103)
- [payments.js:136-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L136-L285)
- [payments.js:370-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L370-L518)
- [payment-scan.js:195-271](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L195-L271)

**Section sources**
- [payments.js:46-103](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L46-L103)
- [payments.js:136-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L136-L518)
- [payment-scan.js:195-271](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L195-L271)

## Performance Considerations
- **BigInt arithmetic**: Amounts and scaled weights use BigInt to preserve precision for high-decimal tokens and large volumes.
- **Scaled integer weights**: Decay weights are multiplied by a scale factor before rounding to avoid floating-point drift.
- **Event pruning**: Events whose decay weight falls below a small threshold are pruned once per epoch to prevent unbounded state growth.
- **RPC resilience**: Provider failures return explicit `rpc_error` codes instead of silently rejecting valid payments.
- **Scan pacing**: Pull scans pace `getLogs` calls (500 ms apart by default) to avoid rate-limiting during catch-up runs.

**Section sources**
- [payments.js:288-316](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L288-L316)
- [payments.js:267-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L267-L274)
- [payment-backed-attestations.md:197-201](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L197-L201)
- [payment-scan.js:62-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L62-L80)

## Troubleshooting Guide
Common verification errors and their meanings:

| Error Code | Meaning | Likely Cause | Recommended Action |
|---|---|---|---|
| `bad_tx_hash` | Settlement hash is not a 32-byte hex string | Malformed request | Ensure `payment.txHash` is exactly 64 hex characters after `0x`. |
| `not_configured` | Verification mode is required but no asset is set | Missing `PAYMENT_ASSET` | Configure the ERC-20 token used for payments. |
| `rpc_error` | Provider call failed | Node down, network issue, or unreadable block timestamp | Retry; do not treat as a rejected payment. |
| `not_found` | Transaction not found | Unmined or unknown hash | Wait for mining or verify the correct chain and hash. |
| `reverted` | Transaction status is not successful | Reverted execution | Check the transaction on a block explorer. |
| `unconfirmed` | Not enough confirmations, or the block is not final yet | Submitted too early | Send it again: the oracle answers 503. On Arc the finalized block is within a block of the head. |
| `no_transfer` | No matching ERC-20 transfer to the agent | Wrong token, wrong recipient, wrong agent address, or only zero-value transfers | Confirm `PAYMENT_ASSET`, agent registry address, and token decimals. |
| `below_minimum` | No sender paid the minimum | Every sender’s payment is under `PAYMENT_MIN_AMOUNT` | Increase the settlement amount. |
| `self_payment` | Payer was the operator at the payment's block, or is the agent address | Self-dealing attempt | Use a genuine counterparty wallet. |
| `before_registration` | The payment settled in a block before the one the agent registered in | Paid before the address was an agent | None; it does not count. The registration's own block does ([payment-backed-attestations.md:219-222](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L219-L222)). |
| `before_bond` | The payment settled before the agent's first bond, where its evidence starts (ADR 0013) | Paid between registering and bonding | None; it does not count. The bond's own block does ([payment-backed-attestations.md:224-229](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L224-L229)). Bond right after registering. |
| `bond_not_seen` | HTTP 503 from `/attest`: this operator has not yet read far enough to know whether the agent had bonded by the payment | Its registry scan has not reached the payment yet | Send it again later; it is not a verdict. |
| `already_credited` | Same settlement already counted for this agent | Duplicate submission | Do not resubmit the same `txHash` for the same agent. |
| `replayed` | HTTP 409 from `/attest`: this settlement was already credited for this agent and payer | Duplicate submission | Do not resubmit it. A token holder, or anyone carrying the payer’s signed outcome, can still add an outcome if the first credit carried none. |
| `outcome_recorded` | HTTP 409 from `/attest`: an outcome is already recorded for this settlement. For a payer-signed outcome the body carries `sameOutcome`, whether the outcome held is the one just sent, and `heldOutcomeHash`, the EIP-712 hash of the one held, when the payer signed that one too; when a token holder’s outcome is held it says only `sameOutcome: false` | A second outcome report | None; a recorded outcome is final, except that the payer’s signed outcome can replace a token holder’s within 14 days of the payment when the payer’s is the transaction’s only paying leg. `sameOutcome: true` means the outcome sent is already held. |
| `durable: false` | HTTP 202 from `/attest`: accepted, but the oracle could not save its state file, so a restart before its next good save loses it | A failing disk, a full volume or an unwritable state path | Do not resend: the payment is credited and the next save that works keeps it, and a resend is refused (409 for a settlement already credited, 429 inside the cooldown). Fix the volume; `/health` is 503 until a save works. |
| `zero_value` | The scan skipped a log whose value is zero | Anyone can emit a zero-value `Transfer` naming any sender | None; it never counts as a payment. |
| `payer_mismatch`, `bad_signature`, `outcome_window`, `negative_not_accepted` | A payer-signed outcome was refused: no leg from that payer in the transaction (402), a signature that is not the payer’s (400), a `signedAt` or `deadline` outside the allowed window (400), or a "not delivered" where only "delivered" is taken (400) | The wrong payer, a signature over other data or another deployment’s domain, a stale signature, or a negative | Sign with the paying wallet, over this payment, under the operator’s domain and before the deadline; send a negative only to an operator running `PAYER_OUTCOMES=both`. |
| `bad_signature_throttled` | HTTP 429 from `/attest`: five bad signatures in an hour from this client for this leg, counted only when the payer is a contract account | Signatures the payer's account keeps refusing | Wait out the hour, then send a signature the account accepts. |

**Section sources**
- [payments.js:167-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.js#L167-L218)
- [payment-scan.js:230-268](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-scan.js#L230-L268)
- [payments.test.js:176-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L176-L205)
- [payments.test.js:345-368](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payments.test.js#L345-L368)

## Conclusion
Payment-backed attestations replace anonymous HTTP claims with verifiable on-chain settlement. The oracle reads the payer from ERC-20 transfer logs, refuses self-payments, caps per-payer influence, timestamps payments by block time, and decays old evidence. Pull-based scanning ensures operators converge even when no one submits a settlement hash. While payments prove money moved and establish who paid, they do not prove the quality of work; outcomes come from the payer’s own signature or from credentialed callers, and diversity controls exist to make manipulation more expensive and less effective.
