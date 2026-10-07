# Payment-Backed Attestations

<cite>
**Referenced Files in This Document**
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md)
- [payments.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js)
- [payment-scan.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js)
- [payments.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js)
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
This document explains how Sigvara’s reputation system turns real on-chain payments into trustworthy attestations. Instead of accepting a caller-chosen attester name, the oracle requires a settlement transaction that moved an accepted ERC-20 token to the agent’s own address. The payer is extracted from the blockchain transfer log, not from the request. Verified payments then contribute to fee volume, success ratios, tenure, and related reputation factors while being protected by anti-fraud rules such as self-payment rejection and per-payer diversity caps.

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
- [payments.js:142-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L142-L237)
- [payment-scan.js:174-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L174-L232)
- [payment-backed-attestations.md:73-103](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L73-L103)

**Section sources**
- [payment-backed-attestations.md:1-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L1-L72)
- [payments.js:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L1-L27)
- [payment-scan.js:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L1-L40)

## Core Components
- **Settlement verification**: reads a transaction receipt, confirms it succeeded, checks block confirmations, finds ERC-20 `Transfer` logs to the agent, sums partial credits, enforces minimum amount, and derives the payer from the chain.
- **Identity extraction**: the attester is the largest contributing sender in the settlement; this is taken from indexed topics, never from user input.
- **Anti-fraud controls**:
  - Self-payment refusal for both the operator and the agent address.
  - Per-payer contribution cap limiting how much one counterparty can influence `feeScore` and attestation weight.
  - Optional trust weighting based on the payer’s external standing.
- **Decay**: each payment carries its block timestamp; older events are weighted by `0.5^(age/half-life)` so reputation reflects recent activity.
- **Pull-based scanning**: operators independently scan confirmed blocks for eligible transfers, applying the same anti-fraud and diversity logic so two honest operators converge.

**Section sources**
- [payments.js:44-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L44-L98)
- [payments.js:111-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L111-L237)
- [payments.js:322-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L322-L327)
- [payments.js:438-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L438-L470)
- [payment-scan.js:174-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L174-L232)
- [payment-backed-attestations.md:118-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L118-L174)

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
Oracle-->>Client : 200 verified payer and amount
end
end
```

**Diagram sources**
- [payments.js:142-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L142-L237)
- [payments.test.js:113-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L113-L184)

## Detailed Component Analysis

### Settlement Transaction Verification
Verification begins with strict input validation: the settlement hash must be a 64-character hex string. If verification mode is required, an ERC-20 asset address must also be configured. The oracle then fetches the transaction receipt and rejects:

- Missing receipts (unmined or unknown).
- Reverted transactions.
- Transactions without enough confirmations.
- Transfers that do not credit the agent’s registered address.
- Total credited amount below `PAYMENT_MIN_AMOUNT`.

When multiple `Transfer` logs credit the agent in one transaction, they are summed as one payment. The payer identity is derived from the largest contributor because routers or aggregators may split a single economic payment across several logs.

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
HasTransfer --> SumAmounts["Sum all matching transfer values"]
SumAmounts --> MinAmount{"amount >= minAmount?"}
MinAmount --> |No| BelowMinimum["Return below_minimum"]
MinAmount --> GroupBySender["Group by sender and pick largest contributor"]
GroupBySender --> ReadBlock["Read block for timestamp"]
ReadBlock --> TimestampValid{"timestamp finite?"}
TimestampValid --> |No| RPCError["Return rpc_error"]
TimestampValid --> ReturnVerified["Return verified payer, amount, legs, settledAt, txHash"]
```

**Diagram sources**
- [payments.js:142-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L142-L237)
- [payments.test.js:143-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L143-L184)

**Section sources**
- [payments.js:142-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L142-L237)
- [payments.test.js:113-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L113-L184)

### ERC-20 Transfer Log Parsing
The parser filters logs by:

- Token contract address matching the configured asset.
- Event signature matching `Transfer(address,address,uint256)`.
- Exactly three topics, indicating indexed `from` and `to`.
- Indexed `to` matching the agent’s registered address.

From the second topic, the `from` address is recovered by zero-padding and extracting the lower 20 bytes. The third topic identifies the payee. The raw `data` field holds the transferred value as a BigInt.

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
- [payments.js:111-128](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L111-L128)
- [payment-scan.js:141-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L141-L152)

**Section sources**
- [payments.js:111-128](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L111-L128)
- [payment-scan.js:141-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L141-L152)
- [payments.test.js:89-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L89-L109)

### Anti-Fraud Mechanisms

#### Self-Payment Detection
A payment is rejected as a self-payment when the payer matches either:

- The agent’s operator address.
- The agent’s own address.

This prevents an operator from paying itself for only gas cost and treating the result as indistinguishable from a customer attestation. It raises the floor from free to deliberate but does not fully prevent an attacker from funding a separate wallet.

```mermaid
flowchart TD
Payer["Payer address"] --> CompareOperator{"payer == operator?"}
CompareOperator --> |Yes| RejectSelf["Reject as self_payment"]
CompareOperator --> |No| CompareAgent{"payer == agentAddress?"}
CompareAgent --> |Yes| RejectSelf
CompareAgent --> |No| Accept["Allow arm's-length payment"]
```

**Diagram sources**
- [payments.js:322-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L322-L327)
- [payment-scan.js:215-219](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L215-L219)

**Section sources**
- [payments.js:322-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L322-L327)
- [payment-scan.js:215-219](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L215-L219)
- [payments.test.js:299-322](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L299-L322)
- [payment-backed-attestations.md:156-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L156-L174)

#### Diversity Requirements and Per-Payer Caps
Without a cap, one wallet making many payments would look identical to many wallets making one payment. The system limits each counterparty’s contribution to `maxPerPayer` points of `feeScore` and the equivalent attestation weight. The default configuration requires multiple distinct payers to saturate the factor, reducing the effectiveness of small rings.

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
- [payments.js:438-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L438-L470)
- [payments.js:368-372](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L368-L372)

**Section sources**
- [payments.js:438-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L438-L470)
- [payments.test.js:324-396](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L324-L396)
- [payment-backed-attestations.md:156-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L156-L174)

### Valid Attestation Formats and Transaction Hash Validation
A valid positive attestation includes:

- `didHash`: the agent’s DID hash.
- `success: true`.
- `payment.txHash`: a 32-byte hexadecimal transaction hash.

The oracle does not accept a caller-supplied attester identity; the payer comes from the transfer log. Negative attestations still require administrative authority because they directly reduce the score, whereas positive attestations carry their own economic cost through the verified payment.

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
- [payment-backed-attestations.md:24-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L24-L44)
- [payments.js:142-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L142-L148)

**Section sources**
- [payment-backed-attestations.md:24-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L24-L71)
- [payments.js:142-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L142-L148)
- [payments.test.js:161-166](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L161-L166)

### Block Confirmation Requirements
The oracle computes confirmations as `head - receipt.blockNumber + 1` and compares them against `PAYMENT_MIN_CONFIRMATIONS`. The pull scanner uses a higher floor for unattended scanning to avoid crediting potentially reorganized blocks.

- Attested path: configurable confirmation threshold, defaulting to one.
- Scanned path: at least six confirmations unless explicitly raised.

**Section sources**
- [payments.js:161-173](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L161-L173)
- [payment-scan.js:100-113](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L100-L113)
- [payments.test.js:149-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L149-L153)

### Edge Cases

#### Partial Payments and Multi-Token Settlements
- **Partial payments**: Multiple `Transfer` logs in one transaction are summed as one payment. The total must meet `PAYMENT_MIN_AMOUNT`.
- **Multi-sender settlements**: When several senders credit the agent in one transaction, each leg is preserved. The largest contributor names the attestation identity, cooldown key, and self-payment check.
- **Multi-token settlements**: Only transfers of the configured `PAYMENT_ASSET` are considered. Other tokens are ignored.

```mermaid
flowchart TD
Receipt["Transaction receipt"] --> Logs["All Transfer logs"]
Logs --> AssetFilter["Keep only configured asset"]
AssetFilter --> ToFilter["Keep only logs where to == agent"]
ToFilter --> SumTotal["Sum values for total payment"]
ToFilter --> GroupSenders["Group by sender"]
GroupSenders --> LargestPayer["Largest sender = attester identity"]
SumTotal --> MinimumCheck["Total >= minimum?"]
```

**Diagram sources**
- [payments.js:175-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L175-L205)
- [payment-scan.js:174-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L174-L204)

**Section sources**
- [payments.js:175-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L175-L205)
- [payment-scan.js:174-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L174-L204)
- [payments.test.js:186-192](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L186-L192)
- [payments.test.js:627-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L627-L667)

#### Cross-Chain Considerations
The implementation assumes a single Ethereum-compatible provider and ERC-20 `Transfer` event. There is no cross-chain bridge logic in these modules. For cross-chain use:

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
- [payments.js:44-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L44-L98)
- [payments.js:111-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L111-L237)
- [payments.js:322-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L322-L470)
- [payment-scan.js:174-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L174-L232)

**Section sources**
- [payments.js:44-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L44-L98)
- [payments.js:111-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L111-L470)
- [payment-scan.js:174-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L174-L232)

## Performance Considerations
- **BigInt arithmetic**: Amounts and scaled weights use BigInt to preserve precision for high-decimal tokens and large volumes.
- **Scaled integer weights**: Decay weights are multiplied by a scale factor before rounding to avoid floating-point drift.
- **Event pruning**: Events whose decay weight falls below a small threshold are pruned once per epoch to prevent unbounded state growth.
- **RPC resilience**: Provider failures return explicit `rpc_error` codes instead of silently rejecting valid payments.
- **Scan pacing**: Pull scans pace `getLogs` calls to avoid rate-limiting during catch-up runs.

**Section sources**
- [payments.js:240-268](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L240-L268)
- [payments.js:219-226](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L219-L226)
- [payment-backed-attestations.md:150-154](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/payment-backed-attestations.md#L150-L154)
- [payment-scan.js:61-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L61-L79)

## Troubleshooting Guide
Common verification errors and their meanings:

| Error Code | Meaning | Likely Cause | Recommended Action |
|---|---|---|---|
| `bad_tx_hash` | Settlement hash is not a 32-byte hex string | Malformed request | Ensure `payment.txHash` is exactly 64 hex characters after `0x`. |
| `not_configured` | Verification mode is required but no asset is set | Missing `PAYMENT_ASSET` | Configure the ERC-20 token used for payments. |
| `rpc_error` | Provider call failed | Node down, network issue, or unreadable block timestamp | Retry; do not treat as a rejected payment. |
| `not_found` | Transaction not found | Unmined or unknown hash | Wait for mining or verify the correct chain and hash. |
| `reverted` | Transaction status is not successful | Reverted execution | Check the transaction on a block explorer. |
| `unconfirmed` | Not enough confirmations | Submitted too early | Wait until `head - blockNumber + 1 >= minConfirmations`. |
| `no_transfer` | No matching ERC-20 transfer to the agent | Wrong token, wrong recipient, or wrong agent address | Confirm `PAYMENT_ASSET`, agent registry address, and token decimals. |
| `below_minimum` | Total credited amount is too low | Payment under `PAYMENT_MIN_AMOUNT` | Increase the settlement amount. |
| `self_payment` | Payer is operator or agent address | Self-dealing attempt | Use a genuine counterparty wallet. |
| `already_credited` | Same settlement already counted for this agent | Duplicate submission | Do not resubmit the same `txHash` for the same agent. |

**Section sources**
- [payments.js:142-186](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.js#L142-L186)
- [payment-scan.js:206-229](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payment-scan.js#L206-L229)
- [payments.test.js:155-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L155-L184)
- [payments.test.js:299-322](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/oracle/payments.test.js#L299-L322)

## Conclusion
Payment-backed attestations replace anonymous HTTP claims with verifiable on-chain settlement. The oracle reads the payer from ERC-20 transfer logs, refuses self-payments, caps per-payer influence, timestamps payments by block time, and decays old evidence. Pull-based scanning ensures operators converge even when no one submits a settlement hash. While payments prove money moved and establish who paid, they do not prove the quality of work; negative outcomes remain gated, and diversity controls exist to make manipulation more expensive and less effective.
