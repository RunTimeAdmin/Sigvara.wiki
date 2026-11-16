# Evidence Verification and Merkle Proofs

<cite>
**Referenced Files in This Document**
- [merkle.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [payment-backed-attestations.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [check-evidence-fixture.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-evidence-fixture.mjs)
- [SigvaraReputation.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol)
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
This document explains the evidence verification system that uses Merkle proofs to make oracle-computed agent scores auditable without requiring trust in the oracle’s internal records. Each finalized score is backed by a Merkle root stored on-chain. The oracle serves the leaves, per-leaf hashes, and sibling paths for each payment behind an agent’s score. Verifiers independently rebuild leaf hashes from on-chain payment data and verify them against the stored root using `verifyEvidence`.

The design ensures:
- Leaves commit to the transaction hash, payer, amount and settlement time, all of which can be read off the chain, and to the outcome. The outcome is the word of the payer who signed it or of a credentialed service: nothing on chain can confirm it, and a payment found by the scan or attested with neither an oracle token nor the payer's signature carries none.
- Roots are reproducible from chain data; a dropped or invented payment changes the root. The root does not show that the oracle counted every payment it should have, so catching an omission takes someone watching the chain independently.
- Oracle computations can be checked without trusting the oracle’s JSON state file.

## Project Structure
The evidence system spans three layers:
- On-chain commitment and verification in the reputation contract.
- Off-chain Merkle tree construction and proof generation in the oracle.
- Documentation and fixtures ensuring both implementations agree.

```mermaid
graph TB
subgraph "On-chain"
Rep["SigvaraReputation.sol<br/>Stores evidenceRoots and verifyEvidence"]
end
subgraph "Off-chain Oracle"
Index["index.js<br/>buildEvidenceBody and /evidence response"]
Merkle["merkle.js<br/>leafFor, buildTree, proofFor, verifyProof"]
end
subgraph "Verification and Fixtures"
Docs["payment-backed-attestations.md<br/>Leaf encoding and verifier procedure"]
Fixture["check-evidence-fixture.mjs<br/>Cross-check JS vs Solidity"]
Test["SigvaraReputation.t.sol<br/>On-chain proof tests"]
end
Index --> Merkle
Rep --> Test
Docs --> Rep
Docs --> Merkle
Fixture --> Merkle
Fixture --> Test
```

**Diagram sources**
- [SigvaraReputation.sol:202-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L202-L223)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)
- [merkle.js:1-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L304)
- [payment-backed-attestations.md:248-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L318)
- [check-evidence-fixture.mjs:1-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-evidence-fixture.mjs#L1-L82)
- [SigvaraReputation.t.sol:1455-1478](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L1455-L1478)

**Section sources**
- [SigvaraReputation.sol:202-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L202-L223)
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)
- [merkle.js:1-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L304)
- [payment-backed-attestations.md:248-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L318)

## Core Components
- **Merkle utilities**: Build leaves, trees, sibling proofs, and local verification.
- **Oracle evidence builder**: Convert payment events into a JSON body containing the root, count, committed fields, and per-leaf evidence with proofs.
- **On-chain storage and verification**: Store the Merkle root alongside each finalized score and expose `verifyEvidence` for public checks.
- **Documentation and fixtures**: Define the exact leaf encoding and ensure the JavaScript and Solidity implementations stay in sync.

Key responsibilities:
- `merkle.js`: Encodes leaves, builds Merkle trees, generates proofs, and validates them locally.
- `index.js`: Builds the `/evidence` payload once per agent and payment set, including the root and per-leaf proofs. It builds 256 payments at a time with other requests answered in between, serves one page with `?offset=&limit=` (at most 1,000 payments), and does not cache an agent with no payments ([index.js:3304-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3304-L3344), [index.js:4073-4092](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4073-L4092)).
- `SigvaraReputation.sol`: Stores `evidenceRoots`, proposes/finalizes scores with roots, and verifies individual leaves against those roots.
- `payment-backed-attestations.md`: Documents the leaf format, verifier workflow, and security properties.
- `check-evidence-fixture.mjs` and `SigvaraReputation.t.sol`: Cross-validate that the off-chain tree matches on-chain expectations.

**Section sources**
- [merkle.js:20-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L20-L304)
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)
- [SigvaraReputation.sol:202-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L202-L223)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)
- [payment-backed-attestations.md:248-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L318)
- [check-evidence-fixture.mjs:1-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-evidence-fixture.mjs#L1-L82)
- [SigvaraReputation.t.sol:1455-1478](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L1455-L1478)

## Architecture Overview
The system ties on-chain payment attestations to off-chain scoring through a Merkle commitment.

```mermaid
sequenceDiagram
participant Verifier as "Verifier"
participant Chain as "Blockchain"
participant Oracle as "Oracle index.js"
participant Merkle as "merkle.js"
participant Contract as "SigvaraReputation.sol"
Verifier->>Chain : Read payment receipt and block timestamp
Verifier->>Verifier : Rebuild leaf from txHash, payer, amount, settledAt and the outcome the oracle reports
Verifier->>Oracle : GET /evidence/{didHash}
Oracle-->>Verifier : { evidenceRoot, count, evidence[i].leaf, proof }
Verifier->>Contract : verifyEvidence(didHash, leaf, proof)
Contract-->>Verifier : bool (root exists and proof verifies)
```

**Diagram sources**
- [payment-backed-attestations.md:264-270](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L264-L270)
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)
- [merkle.js:78-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L300)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)

## Detailed Component Analysis

### Merkle Tree Construction and Proof Generation
The oracle constructs a Merkle tree over verified payment events, in one fixed order: by settlement time, then chain, transaction and payer, with a payment chain's after the scored chain's. Two operators credit the same payments in different orders and the order of the leaves can change the root, so the order they were credited in does not count ([payment-chains.js:353-362](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L353-L362), [README.md:485-488](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L485-L488)). Each event becomes a double-hashed leaf. Internal nodes are computed by hashing sorted pairs, matching OpenZeppelin’s `MerkleProof`. Odd nodes are promoted rather than duplicated to prevent malleability.

```mermaid
flowchart TD
Start(["Start buildTree(events)"]) --> MapLeaves["Map events to leaves via leafFor"]
MapLeaves --> EmptyCheck{"Any leaves?"}
EmptyCheck --> |No| ZeroRoot["Return zero root, empty layers"]
EmptyCheck --> |Yes| InitLayers["Initialize layers with leaves"]
InitLayers --> LoopLevels{"More than one node at level?"}
LoopLevels --> |Yes| PairHash["Hash sorted pairs<br/>hashPair(a,b)"]
PairHash --> NextLevel["Push next level"]
NextLevel --> LoopLevels
LoopLevels --> |No| ReturnTree["Return root, leaves, layers"]
```

**Diagram sources**
- [merkle.js:185-229](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L185-L229)
- [merkle.js:178-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L178-L183)

**Section sources**
- [merkle.js:1-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L304)

### Leaf Encoding and Settlement Time Semantics
A leaf for a payment on the scored chain commits to exactly five fields:
- `txHash`: bytes32
- `payer`: address
- `amount`: uint256
- `settledAt`: uint256 seconds
- `outcome`: uint8 (0 failed, 1 succeeded, 2 not reported)

The leaf is double-hashed to prevent a leaf from being mistaken for an internal node. Settlement time is converted from milliseconds to seconds before encoding so verifiers reading block timestamps off-chain compute identical leaves.

A payment that settled on a payment chain ([ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md)) puts its chain first, as a uint256: `abi.encode(chainId, txHash, payer, amount, settledAt, outcome)`. Six words rather than five, so it cannot be mistaken for a scored-chain leaf, and every scored-chain leaf keeps the bytes the published roots were made with ([merkle.js:102-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L102-L109)). Payment chains are off by default. Base Sepolia has counted on both operators since 7 November 2026, and the first proposal holding such a leaf came at 07:25 UTC that day. It finalized at 14:25 UTC, and the reputation contract's `verifyEvidence` confirms that leaf against the root ([simulation.md:82-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#L82-L150), [payment-chains.js:43-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L43-L45), [payment-chains.js:675](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L675-L675), [0009-payments-on-base.md:253-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L253-L254)).

`leafFor` writes the five 32-byte words into a buffer by hand and caches the result against each frozen event; `leafByAbi` is the ABI-coder definition it falls back to for anything it does not recognise, and both produce the same bytes. A payment chain's leaf always takes the ABI path ([merkle.js:143-144](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L143-L144)). The store freezes every event and replaces the array instead of editing it, which is what makes the leaf cache, and the root cache in `rootFor`, safe.

```mermaid
flowchart TD
Event(["Payment event"]) --> CheckTx["Validate txHash present"]
CheckTx --> Encode["ABI encode bytes32,address,uint256,uint256,uint8"]
Encode --> Seconds["Convert ts to settledAt seconds"]
Seconds --> Outcome["Map success to uint8 outcome"]
Outcome --> DoubleHash["keccak256(keccak256(encoded))"]
DoubleHash --> Leaf(["Leaf hash"])
```

**Diagram sources**
- [merkle.js:34-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L34-L40)
- [merkle.js:72-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L72-L111)
- [payment-backed-attestations.md:272-308](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L272-L308)

**Section sources**
- [merkle.js:34-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L34-L111)
- [payment-backed-attestations.md:272-308](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L272-L308)

### Oracle Evidence Payload
The oracle builds a single JSON payload per agent and payment set. It includes:
- `didHash`
- `evidenceRoot`
- `count`
- `committedFields`
- `unverifiedFields`, naming `counterauditPacketId`, and, where `PAYER_OUTCOMES_PUBLISH=on`, `payerOutcomeDomain`, the EIP-712 domain payers sign in
- With a payment chain configured, `paymentChainCommittedFields`, `paymentChains` (each chain's `chainId` and `delaySeconds`) and, once a chain is `on`, `evidenceCut` (`quantumSeconds`, `windowSeconds`) ([index.js:3242-3253](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3242-L3253))
- `evidence[i]` with `chainId` on a payment that settled on a payment chain ([index.js:3274](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3274-L3274)), `txHash`, `payer`, `amount`, `settledAt`, `success`, `outcomeSource` (`payer_signed`, `credentialed` or `null`), on a payer's "not delivered" `payerNegative` (`countsFrom`, `settled`, `refundTx`; [index.js:3283-3292](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3283-L3292)), `leaf`, `proof`, optional corroboration metadata such as `counterauditPacketId`, and, where publishing is on, the payer's signed `payerOutcome`

Corroboration identifiers, `outcomeSource`, `payerNegative` and the signed payload are served but deliberately excluded from the leaf and root. A payer's "not delivered" that has not started to count is committed with `success` `null`.

```mermaid
classDiagram
class EvidenceBody {
+string didHash
+bytes32 evidenceRoot
+uint256 count
+string[] committedFields
+EvidenceItem[] evidence
}
class EvidenceItem {
+bytes32 txHash
+address payer
+uint256 amount
+uint256 settledAt
+bool|null success
+bytes32 leaf
+bytes32[] proof
+string? counterauditPacketId
}
EvidenceBody "1" o-- "*" EvidenceItem
```

**Diagram sources**
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)

**Section sources**
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)

### On-chain Storage and Verification
Each finalized score stores its associated Merkle root in `evidenceRoots`. The contract exposes `verifyEvidence(didHash, leaf, proof)` which returns false if no root exists for the agent and otherwise delegates to OpenZeppelin’s `MerkleProof.verifyCalldata`, which reads the proof where it lies in calldata and gives the answer `MerkleProof.verify` gave (on the Arc testnet proxy since 16 November 2026). The root held is the one from the proposal that was last finalized, so a check applies to the payments as they stood then; a payment credited, given an outcome or pruned afterwards changes what `/evidence` serves, not what was committed.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Contract as "SigvaraReputation.sol"
participant OZ as "OpenZeppelin MerkleProof"
Caller->>Contract : verifyEvidence(didHash, leaf, proof)
Contract->>Contract : Load evidenceRoots[didHash]
alt No root stored
Contract-->>Caller : false
else Root exists
Contract->>OZ : verify(proof, root, leaf)
OZ-->>Contract : bool
Contract-->>Caller : bool
end
```

**Diagram sources**
- [SigvaraReputation.sol:202-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L202-L223)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)

**Section sources**
- [SigvaraReputation.sol:202-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L202-L223)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)

### Proof Generation and Verification Workflow Examples

#### Example: Generating a Proof for a Payment
1. Collect verified payment events for an agent.
2. Compute leaves with `leafFor`.
3. Build the tree with `buildTree`.
4. For each payment index, call `proofFor(tree, i)`.
5. Serve `evidenceRoot`, `leaf`, and `proof` in the `/evidence` response.

```mermaid
flowchart TD
A["Verified events for agent"] --> B["Compute leaves"]
B --> C["Build Merkle tree"]
C --> D["Select leaf index i"]
D --> E["Generate proofFor(tree,i)"]
E --> F["Include leaf and proof in /evidence"]
```

**Diagram sources**
- [merkle.js:78-293](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L293)
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)

#### Example: Verifying a Payment Against the Stored Root
1. Read the payment receipt and block timestamp from the chain it settled on: the chain an entry's `chainId` names, or the scored chain when it has none ([store.js:842-844](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L842-L844)).
2. Fetch the `/evidence` response for the agent. The outcome in each leaf (0 failed, 1 succeeded, 2 not reported) is not on the chain, so it comes from here. Where the oracle publishes a payer-signed outcome's payload, check its signature under `payerOutcomeDomain` as well: that shows the committed outcome is one the payer signed.
3. Rebuild the leaf using the documented ABI encoding, with `chainId` first when the entry has one ([merkle.js:105-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L105-L109)).
4. Call `verifyEvidence(didHash, leaf, proof)` on-chain or validate locally.

The site's Agents page (sigvara.xyz/agents) does this for any agent on Arc testnet without a wallet: it rebuilds every leaf and the root from the payments `/evidence` lists, compares the root with the one the contract holds, and asks `verifyEvidence` about each payment the finalized root covers. It can also check each payment against its transaction, except that a payment chain's payment is rebuilt with its chain id and listed as not checked, since it is not on this chain ([explorer.js:620-638](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L620-L638), [agents.js:344-348](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/agents.js#L344-L348)). The SDK rebuilds roots the same way from 1.0.0-alpha.15 (`evidenceLeaf`, `evidenceRoot`, `matchEvidenceRoot`), and `sigvara-mcp`'s `sigvara_verify_evidence` runs the same root check for an agent's MCP host, confirming up to the last 100 covered payments with `verifyEvidence`. From 1.0.0-alpha.17 both put a payment chain's chain id first, as the six-word leaf, so they rebuild a root that holds one ([evidence.ts:67-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/evidence.ts#L67-L74), [mcp.ts:30](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/mcp.ts#L30-L30)).

```mermaid
flowchart TD
VStart(["Verifier start"]) --> ReadChain["Read txHash, payer, amount, settledAt"]
ReadChain --> FetchEvidence["GET /evidence/{didHash}, take the outcome code"]
FetchEvidence --> RebuildLeaf["Rebuild keccak256(keccak256(encode(...)))"]
RebuildLeaf --> VerifyCall["verifyEvidence(didHash, leaf, proof)"]
VerifyCall --> Result{"Verifies?"}
Result --> |Yes| Trust["Accept payment as part of scored evidence"]
Result --> |No| Reject["Reject or investigate mismatch"]
```

**Diagram sources**
- [payment-backed-attestations.md:264-270](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L264-L270)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)

**Section sources**
- [merkle.js:78-293](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L78-L293)
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)
- [payment-backed-attestations.md:264-270](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L264-L270)
- [SigvaraReputation.sol:814-824](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L814-L824)

### Security Properties and External Trust Integration
Security benefits:
- **Auditable inputs**: The root commits to the exact set of payments used in scoring. Dropping or inventing a payment changes the root.
- **Chain-verifiable leaves**: The transaction hash, payer, amount and settlement time of every leaf can be rebuilt from on-chain data; no hidden oracle-only fields enter the commitment. The outcome is the one field that cannot be checked against the chain. It is committed, so it cannot change once the root is on chain, but it is the word of the payer who signed it or of a credentialed service. `outcomeSource` on `/evidence` says which.
- **Settlement-time correctness**: Using seconds prevents self-refuting commitments caused by unit mismatches.
- **Outcome clarity**: Three-state outcome avoids collisions between unreported and failed outcomes.
- **Set-based commitment**: Sorted-pair hashing commits to membership, not ordering within pairs. Leaves are paired by position, so their order can still change the root, which is why the root is built over one fixed order ([merkle.js:209-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L209-L228), [README.md:486-488](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L486-L488)).

External trust integration:
- Corroboration metadata such as CounterAudit packet IDs can accompany evidence but is intentionally excluded from the leaf and root. Verifiers fetch and check these records independently. The response lists `counterauditPacketId` under `unverifiedFields`. For a payer-signed outcome the packet's public proof names the EIP-712 hash of what the payer signed (`outcome_claim.signed_outcome_hash`), so the link can be checked exactly.
- ERC-8004 external feedback contributes to other score factors but is separate from the payment-backed evidence root.

**Section sources**
- [payment-backed-attestations.md:264-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L264-L318)
- [index.js:3230-3301](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3230-L3301)

## Dependency Analysis
The components depend on each other as follows:

```mermaid
graph LR
Merkle["oracle/merkle.js"] --> Index["oracle/index.js"]
Index --> Docs["docs/payment-backed-attestations.md"]
Docs --> Contract["src/SigvaraReputation.sol"]
Merkle --> Contract
Fixture["scripts/check-evidence-fixture.mjs"] --> Merkle
Fixture --> Contract
Test["test/SigvaraReputation.t.sol"] --> Contract
```

**Diagram sources**
- [merkle.js:1-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L304)
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)
- [payment-backed-attestations.md:248-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L318)
- [SigvaraReputation.sol:202-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L202-L223)
- [check-evidence-fixture.mjs:1-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-evidence-fixture.mjs#L1-L82)
- [SigvaraReputation.t.sol:1455-1478](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L1455-L1478)

**Section sources**
- [merkle.js:1-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L1-L304)
- [index.js:3224-3344](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3224-L3344)
- [payment-backed-attestations.md:248-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L248-L318)
- [SigvaraReputation.sol:202-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L202-L223)
- [check-evidence-fixture.mjs:1-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-evidence-fixture.mjs#L1-L82)
- [SigvaraReputation.t.sol:1455-1478](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L1455-L1478)

## Performance Considerations
- Building the tree and generating all proofs is performed once per agent and payment set. The documentation notes this is efficient enough to cache cleanly because it is a pure function of the events.
- The oracle serves precomputed proofs alongside leaves, reducing client-side computation.
- Leaves and roots are cached against frozen evidence, so an epoch in which an agent’s payments have not changed reuses its root.
- On-chain verification uses OpenZeppelin’s `MerkleProof.verifyCalldata`, which reads the proof from calldata without copying it into memory first.
## Troubleshooting Guide
Common issues and resolutions:
- **Leaf does not verify**: Ensure the leaf was rebuilt using seconds for `settledAt`, not milliseconds. The leaf must match the documented ABI encoding. An entry with a `chainId` has six words, not five.
- **Root changed unexpectedly**: Any change in `txHash`, `payer`, `amount`, `settledAt`, or `outcome` changes the root. A payment credited with no outcome (`2`) that a token holder or the payer's signature later gives one (`0` or `1`), or a token holder's outcome that the payer's signed one replaces, changes its leaf, so the root served by `/evidence` moves while the one on chain stays at the last finalized proposal’s. Also confirm that extra fields like `packetId` or `blockNumber` were not included in the leaf.
- **Root order**: A root is over the payments in the fixed order `/evidence` serves them, so rebuild it in that order. A root committed before this order was fixed, over payments stored in another order, cannot be rebuilt from what is served; the agent's next proposal can ([README.md:485-491](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L485-L491), [payment-chains.js:353-362](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L353-L362)).
- **Odd-node behavior**: The implementation promotes odd nodes rather than duplicating them. Do not assume duplication preserves the root.
- **Outcome mismatch**: Unreported outcomes are encoded as `uint8` value 2, distinct from failed (`0`) and succeeded (`1`).
- **Fixture drift**: Use the fixture script to regenerate and compare constants between the JavaScript Merkle implementation and the Solidity test fixtures.

**Section sources**
- [merkle.js:34-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L34-L40)
- [merkle.js:72-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L72-L111)
- [merkle.js:185-229](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/merkle.js#L185-L229)
- [payment-backed-attestations.md:272-318](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/payment-backed-attestations.md#L272-L318)
- [check-evidence-fixture.mjs:1-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-evidence-fixture.mjs#L1-L82)

## Conclusion
The evidence verification system anchors agent scores to on-chain payment attestations through a reproducible Merkle commitment. By committing to the payment fields a verifier can read from the chain, plus the outcome the oracle reports, and exposing `verifyEvidence`, the protocol allows third parties to audit oracle computations without trusting the oracle’s internal state. The combination of careful leaf encoding, sorted-pair hashing, odd-node promotion, and cross-implementation fixtures ensures that the root remains a reliable, tamper-evident summary of the payments counted toward each agent’s score.
