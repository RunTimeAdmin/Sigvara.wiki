# External Trust Integration

<cite>
**Referenced Files in This Document**
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [link-scan.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-scan.js)
- [link-claims.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-claims.js)
- [publisher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js)
- [signer.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js)
- [ADR 0008](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [scoring.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js)
- [chain.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [erc8004-read.cjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/experiments/erc8004-read.cjs)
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
This document explains how Sigvara integrates external trust through ERC-8004 reputation registries. It covers how linked agent feedback is retrieved from external sources, normalized into a common scale, and converted into Sigvara’s scoring framework. It also documents the scaling algorithm that maps heterogeneous external ratings (the recognized tags use scales of 0 to 100, 0 to 1 and 0 to 5) to Sigvara’s 25-point external factor within the 0 to 100 score, the trust weighting mechanism for external influence, configuration options, fallback behavior when external data is unavailable, caching strategies, and security considerations around trusting external data sources.

## Project Structure
External trust integration spans three layers:
- Oracle orchestration: reads linked agents, calls the external module, and composes the full score.
- External registry client: reads ERC-8004 feedback, verifies ownership, normalizes tags, and returns a bounded factor.
- Scoring and on-chain storage: aggregates factors and stores the finalized score with maturity and challenge windows.

```mermaid
graph TB
OR["Oracle index.js<br/>epoch loop"] --> EXT["external.js<br/>ERC-8004 reader"]
OR --> SC["scoring.js<br/>factor aggregation"]
OR --> CH["chain.js<br/>counterparty standing"]
SC --> REP["SigvaraReputation.sol<br/>store + maturity"]
EXT --> EREP["ERC-8004 Reputation Registry"]
EXT --> EID["ERC-8004 Identity Registry"]
```

**Diagram sources**
- [index.js:103-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L103-L163)
- [external.js:26-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L26-L44)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [chain.js:619-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L619-L628)
- [SigvaraReputation.sol:132-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L132-L137)

**Section sources**
- [index.js:103-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L103-L163)
- [architecture.md:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L8)

## Core Components
- ERC-8004 external reader (`external.js`): fetches signed feedback, verifies ownership and normalizes recognized tags; `reviewers.js` decides which reviewers count and returns the capped external factor.
- Oracle epoch controller (`index.js`, with `link-scan.js` and `link-claims.js` for links made on chain): links Sigvara agents to ERC-8004 identities, retrieves external scores, and feeds them into the scoring function.
- Scoring aggregator (`scoring.js`): combines fee, success, tenure, external trust, community, and propagation factors into a total out of 100.
- Counterparty standing helper (`chain.js`): computes inherited trust using each counterparty’s external standing capped by their matured total.
- On-chain reputation store (`SigvaraReputation.sol`): validates proposed factors, enforces caps, manages proposals, challenges, finalization, and maturity.

**Section sources**
- [external.js:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L1-L44)
- [index.js:2006-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2006-L2075)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [chain.js:619-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L619-L628)
- [SigvaraReputation.sol:375-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L454)

## Architecture Overview
The external trust path begins with a link between a Sigvara agent and an ERC-8004 identity its operator owns. The agent makes it on chain, with no credential, by setting that identity's `sigvara` metadata key to its didHash ([integration.md:176-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/integration.md#L176-L205)). An oracle operator can also make one with `POST /link`, which needs a write credential (scope `link`) and is refused with 403 when the identity is not owned by the agent’s operator. When both exist, the link made on chain applies ([index.js:995-1006](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L995-L1006)). During each oracle epoch, the oracle takes the linked agent’s feedback from the ERC-8004 Reputation Registry, read once per snapshot and only from addresses that paid the agent, normalizes recognized rating dimensions, and converts them into a single external factor. That factor contributes up to 25 points toward the 100-point total. The contract stores and serves the score; computation remains off-chain.

```mermaid
sequenceDiagram
participant Operator as "Operator"
participant Oracle as "Oracle index.js"
participant External as "external.js"
participant ID as "ERC-8004 Identity"
participant Rep as "ERC-8004 Reputation"
participant Scorer as "scoring.js"
participant Store as "SigvaraReputation.sol"
Operator->>ID : setMetadata(agentId, 'sigvara', didHash)
Oracle->>External : link scan (link-scan.js)
External->>ID : MetadataSet logs, getMetadata(agentId, 'sigvara')
Oracle->>External : externalScoreFor(agentId, operator)
External->>ID : ownerOf(agentId)
ID-->>External : owner address
External->>Rep : getClients / getLastIndex / readFeedback
Rep-->>External : raw feedback rows
External-->>Oracle : normalized externalScore (0-25)
Oracle->>Scorer : computeScore(externalScore + other factors)
Scorer-->>Oracle : total score (0-100)
Oracle->>Store : proposeReputation(data, evidenceRoot)
Store-->>Oracle : pending proposal
```

**Diagram sources**
- [index.js:2006-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2006-L2075)
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [SigvaraReputation.sol:375-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L454)

## Detailed Component Analysis

### ERC-8004 Feedback Retrieval and Ownership Verification
- The external module initializes only when all three environment variables are set: RPC URL, identity registry address, and reputation registry address. If any are missing, the module is inert and every external score becomes zero.
- For each linked agent, ownership is verified by checking that the ERC-8004 NFT owner matches the Sigvara operator wallet. A mismatch, or a registry that reverts, yields zero. A node that cannot answer is tried again and then thrown, and the agent is skipped for the epoch ([external.js:195-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L195-L208), [external.js:247-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L258)). Scoring calls `ownerOf(agentId)` on the ERC-8004 Identity Registry, and with links made on chain also `getMetadata(agentId, "sigvara")` and the registry's `MetadataSet` logs ([external.js:262-292](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L262-L292)); the Reputation Registry is read with `getClients`, `getLastIndex` and `readFeedback`.
- Feedback is fetched per client via `getClients`, then `getLastIndex`, then `readFeedback`, and only for addresses that paid the agent on the scored chain: at most the 100 most paid (`MAX_CLIENTS_READ`) and the newest 10 rows of each (`MAX_ROWS_PER_CLIENT`). So a reviewer's older reviews stop counting after ten newer ones. Both operators apply this from the same evidence, so they read the same rows. Revoked feedback is skipped, and index gaps are tolerated ([external.js:20-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L20-L24), [external.js:45-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L45-L49), [external.js:217-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L217-L245), [reviewers.js:61-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L61-L75)).
- Each feedback row contains a value, decimals, and tag(s). The value is scaled by its decimals, and the tag is lowercased before normalization.

```mermaid
flowchart TD
Start(["externalScoreFor"]) --> CheckEnabled{"EXTERNAL_* configured?"}
CheckEnabled --> |No| ReturnZero["Return 0"]
CheckEnabled --> |Yes| VerifyOwner["Verify ERC-8004 NFT owner == operator"]
VerifyOwner --> OwnerOK{"Owner matches?"}
OwnerOK --> |No| ReturnZero
OwnerOK --> |Yes| ReadClients["Read clients for agentId, keep those that paid, at most the 100 most paid"]
ReadClients --> LoopClients{"For each client"}
LoopClients --> GetIndex["Get last feedback index"]
GetIndex --> LoopIndices{"For each of the newest 10 rows"}
LoopIndices --> ReadFB["Read feedback(row)"]
ReadFB --> Revoked{"isRevoked?"}
Revoked --> |Yes| NextIndex["Skip"]
Revoked --> |No| NormalizeRow["Normalize value by decimals + tag"]
NormalizeRow --> Accumulate["Accumulate recognized rows"]
Accumulate --> NextIndex
NextIndex --> LoopIndices
LoopIndices --> ComputeMean["Keep qualifying reviewers (reviewers.js), weighted mean over clusters"]
ComputeMean --> ScaleFactor["Scale to at most 25, in full with five independent reviewers"]
ScaleFactor --> End(["Return externalScore"])
```

**Diagram sources**
- [external.js:124-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L136)
- [external.js:210-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L210-L310)

**Section sources**
- [external.js:124-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L136)
- [external.js:210-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L210-L310)

### Links Made on Chain
The owner of an ERC-8004 agent links it to a Sigvara agent by calling `setMetadata(agentId, "sigvara", didHash)` on the Identity Registry, with the 32-byte didHash as the value. Only that owner, or an address it approved, can set the key, and every operator reads the same logs, so the primary and the checker find the same links ([link-claims.js:3-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-claims.js#L3-L16)).

- **Read only on the oracle's own chain.** An oracle reads these links when `EXTERNAL_LINK_FROM_BLOCK` is set and its ERC-8004 registry is on the chain it scores, as on Arc testnet. Elsewhere `POST /link` is the only way ([index.js:963-981](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L963-L981)).
- **Made by the agent's operator.** Each epoch scans the registry's `MetadataSet` logs for the key since the last scan, and keeps a claim only if the didHash is a Sigvara agent that had bonded by the log's block and, as of that block, the 8004 agent names it and is owned by that agent's operator, as it was in the block before. The second test stops a contract from minting an 8004 agent, naming someone else's didHash and handing the NFT to that agent's operator in one transaction ([link-scan.js:20-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-scan.js#L20-L50), [index.js:1008-1020](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1008-L1020)). Of the logs one 8004 agent emits in one block, only the last is checked, since a claim holds by what that agent names at the block's end, so a burst in one block costs one read and finds the same links ([link-scan.js:83-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-scan.js#L83-L110)).
- **Applied from the next snapshot.** The link that applies is the newest claim made at or before the day's snapshot block that still holds there: the key still returns the didHash, and the operator still owns the NFT. So a link made today applies from the next UTC day, and clearing the key or transferring the NFT undoes it from the next snapshot ([link-scan.js:188-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-scan.js#L188-L206), [reputation-model.md:506-523](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L506-L523)).
- **A scan that falls behind costs scoring, on purpose.** An epoch whose scan has not reached the snapshot block skips the agents named by the logs it has not checked, because it could be missing a link the other operator holds. One that cannot list those logs, or read the registry's chain, scores nothing and counts as failed ([index.js:1703-1769](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1703-L1769), [index.js:2000-2004](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2000-L2004)).

**Section sources**
- [link-claims.js:24-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-claims.js#L24-L66)
- [link-scan.js:20-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-scan.js#L20-L50)
- [link-scan.js:188-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/link-scan.js#L188-L206)
- [index.js:963-981](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L963-L981)
- [index.js:1703-1769](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1703-L1769)
- [integration.md:176-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/integration.md#L176-L205)
- [operations-runbook.md:362-381](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L362-L381)

### Normalization Algorithm and Scaling to Sigvara’s 0-100 System
- Thirteen tags are recognized and mapped to a rating from 0 to 1 ([external.js:51-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L77)): `starred`, `successrate`, `uptime`, `quality`, `trustscore`, `reliability`, `accuracy` and `credit` are divided by 100, `reachable` and `win-rate` are used as is, and `rating`, `e2e-test` and `stars` are divided by 5, each clamped to 0 to 1. `starred`, `successrate`, `uptime` and `reachable` are the examples the ERC-8004 spec and its guide give ([external.js:56-61](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L56-L61)); the guide's `ownerVerified`, `responseTime`, `blocktimeFreshness`, `revenues` and `tradingYield` are ignored ([reputation-model.md:524-531](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L524-L531)).
- Unrecognized tags are excluded rather than guessed, preserving meaningfulness. A tag is matched against the normalizer table by its own key only, because the tag is text chosen by whoever posts the feedback and a plain object also answers to `constructor` and `__proto__`.
- The registry takes feedback from any address, so until 3 November 2026 one fresh wallet posting `quality=100` could carry a linked agent to 25. Feedback now counts only from a reviewer that paid the agent in a payment the oracle verified, is an Active, bonded Sigvara agent registered for 30 days with a matured score of at least 40, and was not funded by the agent's side ([reviewers.js:132-179](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L132-L179)).
- A reviewer is matched to its Sigvara agent by the address it posts from, so it must post from its Sigvara agent address. One that follows the ERC-8004 guide and posts from its `agentWallet` should make that wallet its Sigvara agent address, or its feedback is not matched to it ([reputation-model.md:532-536](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L532-L536)).
- One rating per reviewer, the mean of its recognized ratings. Reviewers sharing an operator, or a funder within two hops of them or their operator, are one cluster; a funder is the sender of the first transfer into the wallet that reaches 1 USDC by itself (the largest, where one block holds several), since a smaller one only topped the wallet up. The oracle reads each new reviewer's transfers in from block 0, a few thousand reads spread over epochs and kept in its state file, and until a reviewer has been read that far the agent it reviews is neither proposed nor audited, so two operators never count it differently. The oracle keeps at most 10,000 fully read wallets, never dropping one asked about in the last 7 days, and a dropped wallet reads as not yet read until it is read again ([funder-scan.js:41-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/funder-scan.js#L41-L46)) ([funder-scan.js:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/funder-scan.js#L1-L21)). A reviewer with no funder is not counted ( [reviewers.js:168-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L168-L170)). The zero address and `EXTERNAL_PUBLIC_FUNDERS` end a trace.
- The factor is the recency-weighted mean over clusters, each reviewer weighted by `0.5^(days since it last paid / 90)`, times `min(1, total weight / 5)`, rounded and scaled to a maximum of 25 points, the external cap kept in `oracle/score-caps.js` ([reviewers.js:211-250](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L211-L250)). One independent reviewer who paid recently is worth at most 5.
- Everything is read as of the start of the UTC day (the feedback too when the ERC-8004 registry is on the oracle's own chain, as on Arc testnet; otherwise at its latest block), so a checker re-running the filter for a proposal reads what its primary read ([index.js:893-1025](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L893-L1025)). A payment or review made today counts from tomorrow. A registry or reviewer read the node cannot answer skips the agent for the epoch. A factor that was read is kept for the rest of the snapshot unless the evidence changes (a registry on another chain, read at its latest block, for a few minutes), and a failed read is not kept ([index.js:874-891](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L874-L891), [index.js:924-928](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L924-L928)).
- In the overall scoring model, this external factor contributes up to 25 of the 100 total points. Other factors contribute fee activity (up to 20), success rate (up to 15), tenure (up to 30), community (up to 5), and propagation (up to 5).

```mermaid
flowchart TD
Rows["Raw feedback rows"] --> Filter["Filter recognized tags"]
Filter --> MapNorm["Map each value to 0-1 via TAG_NORMALIZERS"]
MapNorm --> Mean["Per reviewer mean; keep qualifying reviewers; recency-weighted mean over clusters"]
Mean --> Clamp["Scale by min(1, weight / 5), at most 25"]
Clamp --> Factor["externalScore factor (0-25)"]
Factor --> Total["Sum with other factors to get total (0-100)"]
```

**Diagram sources**
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)

**Section sources**
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [reputation-model.md:151-210](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L151-L210)
- [reviewers.js:3-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L3-L54)
- [reviewers.js:211-250](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/reviewers.js#L211-L250)

### Trust Weighting Mechanism and Propagation
- External trust influences two parts of the score:
  - Direct external factor: normalized ERC-8004 feedback contributes up to 25 points.
  - Propagation factor: counterparties’ external standing raises the value of their evidence and contributes up to 5 points.
- Counterparty standing is computed as the minimum of the counterparty’s external score and their matured total. This prevents laundering a farmed total into another agent’s trust and ensures only external standing propagates. Each counterparty's standing is read at the block of the scoring day's snapshot (the start of the UTC day of the score's time), as the external factor's reviewers are, and kept for that day ([index.js:714-756](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L714-L756)).
- An unregistered or slashed counterparty has none. A counterparty the node could not answer for is not read as having none: the read is retried, and if it still fails the agent is skipped for that epoch, because scoring on a missing standing would lower the proposal for the wrong reason.

```mermaid
flowchart TD
Payer["Counterparty"] --> ExtStanding["Counterparty.externalScore"]
Payer --> MaturedTotal["Counterparty.maturedTotal"]
ExtStanding --> Cap["min(externalScore, maturedTotal)"]
MaturedTotal --> Cap
Cap --> EvidenceCap["Raise per-payer evidence cap"]
Cap --> Propagation["Add up to 5 propagation points"]
```

**Diagram sources**
- [chain.js:619-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L619-L628)
- [reputation-model.md:227-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L227-L285)

**Section sources**
- [chain.js:619-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L619-L628)
- [reputation-model.md:227-285](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L227-L285)

### Configuration Options for External Providers
- Environment variables:
  - `EXTERNAL_RPC`: RPC endpoint for the ERC-8004 chain.
  - `EXTERNAL_IDENTITY_ADDRESS`: ERC-8004 Identity Registry address.
  - `EXTERNAL_REPUTATION_ADDRESS`: ERC-8004 Reputation Registry address.
  - `EXTERNAL_LINK_FROM_BLOCK`: the block to read links made on chain from ([index.js:126-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L126-L130)). Unset, links come only from `POST /link`. Both operators must use the same block, and while it is set a registry whose chain cannot be read stops all scoring.
- When all three are set, the external module is enabled. Otherwise, it is disabled and external scores default to zero.
- Chain health reporting:
  - `configured()` indicates whether the three values are present.
  - `refreshChainId()` resolves and caches the actual chain ID.
  - `chainState()` reports one of: disabled, configured, or unreachable.

```mermaid
classDiagram
class ExternalModule {
+init(cfg)
+configured() bool
+refreshChainId() number|null
+chainState() object
+externalScoreFor(agentId, expectedOwner) number
+verifyOwnership(agentId, expectedOwner) bool
+computeExternalScore(rows) number
}
class Config {
+externalRpc string
+externalIdentity string
+externalReputation string
}
ExternalModule --> Config : "reads"
```

**Diagram sources**
- [external.js:124-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L181)
- [index.js:120-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L120-L125)

**Section sources**
- [external.js:124-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L181)
- [index.js:120-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L120-L125)

### Fallback Mechanisms When External Data Is Unavailable
- Disabled feed: if `EXTERNAL_*` is unset, `externalScoreFor` returns zero without throwing.
- Unreachable RPC: chain state reports “unreachable,” and a read the node cannot answer is retried and then thrown, never read as zero. Only a revert is the registry's own answer: no such agent reads as not owned, and a missing row is skipped ([external.js:195-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L195-L208), [external.js:294-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L294-L312)).
- Epoch resilience: a failed external read does not abort the epoch. It skips that agent, because scoring it with a 0 would lower the proposal and make a checker whose read succeeded record a divergence against an honest primary. `GET /score` and `POST /link` answer `502` with `code: "rpc_error"` for the same failure, and `POST /link` does not call the identity unowned ([index.js:2064-2073](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2064-L2073), [index.js:4273-4279](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4273-L4279), [index.js:4452-4459](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4452-L4459)). Links made on chain go further: with `EXTERNAL_LINK_FROM_BLOCK` set, an epoch that cannot read the registry's chain, or list the link logs its scan has not checked, scores nothing, and a link check the node cannot answer skips the agent ([index.js:1742-1769](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1742-L1769), [index.js:995-1006](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L995-L1006)). The epoch reads the registry's chain once, at that check, and scores every agent with that answer, so a check failing later in the epoch, which a `GET /health` can start, does not turn the links made on chain into no links ([index.js:958-967](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L958-L967), [index.js:1749-1750](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1749-L1750)).
- On Sigvara's own chain the rule is the same: a read the node could not get an answer to (throttled, timed out or dropped) is retried and, if it still fails, skips the agent for that epoch; a read that reverts counts as no standing.

```mermaid
flowchart TD
Enabled{"EXTERNAL_* configured?"}
Enabled --> |No| Zero["externalScore = 0"]
Enabled --> |Yes| Reachable{"RPC reachable?"}
Reachable --> |No| Skip["Thrown: the epoch skips the agent, /score and /link answer 502"]
Reachable --> |Yes| Ownership{"NFT owner == operator?"}
Ownership --> |No| Zero
Ownership --> |Yes| Fetch["Fetch + normalize feedback"]
Fetch --> Result["externalScore (0-25)"]
```

**Diagram sources**
- [external.js:124-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L136)
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)
- [index.js:2006-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2006-L2075)

**Section sources**
- [external.js:124-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L136)
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)
- [index.js:2006-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2006-L2075)

### Caching Strategies for Performance Optimization
- Chain ID caching: `refreshChainId()` caches the chain ID, and a caller that arrives while a check is in flight waits for that one. Given a maximum age, it asks the node again only once the last check is that old, and, while the id is `null`, once the last check is 30 seconds old if that is sooner: `/health` passes five minutes and does not wait for the answer, and an epoch that reads links made on chain (`EXTERNAL_LINK_FROM_BLOCK` set) asks again while it is `null`. A check that fails drops the id, so the feed reads as `unreachable` until one succeeds ([external.js:138-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L138-L170), [index.js:324-326](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L324-L326), [index.js:1623-1624](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1623-L1624), [index.js:3495-3496](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3495-L3496)).
- Per-snapshot payer standings: the oracle keeps each counterparty's standing, read at the snapshot's block, until the snapshot moves, shares a read already in flight between the epoch and every `GET /score`, and reads the misses 10 at a time, 1.5 seconds apart (`PAYER_READ_CHUNK`, `PAYER_READ_PACE_MS`) ([index.js:786-792](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L786-L792), [index.js:818-835](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L818-L835)).
- Per-snapshot external factor: the epoch, the checker's re-score and every `GET /score` share one reading, keyed on the agent, its link, the operator, the snapshot and a digest of the evidence ([index.js:874-891](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L874-L891), [index.js:924-928](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L924-L928)).
- Concurrency batching: ethers batches independent JSON-RPC calls issued in the same tick, reducing round trips during phase-one reads. The providers in `chain.js` and `external.js` each keep a batch to 20 calls ([external.js:128](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L128-L128), [read-retry.js:8-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/read-retry.js#L8-L12)).
- Timeouts: external reads use a timeout wrapper to prevent long stalls from blocking the epoch.

```mermaid
flowchart TD
Init["external.init()"] --> CacheCID["Cache chainId"]
Snapshot["Snapshot block of the score's day"] --> KeepStandings["Standings kept per snapshot block"]
PayerLookup["Resolve counterparty standings"] --> BatchCalls["Promise.allSettled, 10 at a time, 1.5 s apart"]
BatchCalls --> StoreCache["Keep until the snapshot moves"]
ExternalReads["External feedback reads"] --> Timeout["withTimeout(promise)"]
```

**Diagram sources**
- [external.js:151-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L151-L170)
- [index.js:714-837](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L714-L837)
- [index.js:1777-1831](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1777-L1831)
- [external.js:185-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L185-L193)

**Section sources**
- [external.js:151-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L151-L170)
- [index.js:714-837](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L714-L837)
- [index.js:1777-1831](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1777-L1831)
- [external.js:185-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L185-L193)

### Security Considerations Around External Data Sources
- Ownership verification: before trusting ERC-8004 feedback, the module checks that the ERC-8004 NFT owner matches the Sigvara operator. This prevents claiming another agent’s reputation.
- Opt-in design: external integration is disabled unless explicitly configured, ensuring no accidental reliance on untrusted data.
- Avoiding double-counted signals: CounterAudit publishes under its own `counteraudit` tag, which the normalizer does not recognise, so the same signal is not counted twice.
- Sigvara's own posts never feed back: its publisher posts under `sigvara`/`score`, which the normalizer does not recognise either, and a test fails if any recognised tag starts with `sigvara` ([publisher-policy.test.js:17-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher-policy.test.js#L17-L22)). The publisher is also not a Sigvara agent, and must never be registered as one, so `reviewers.js` would not count it either ([0008-sigvara-as-erc8004-signal-provider.md:68-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md#L68-L83)).
- Contract-side validation: proposed factors are validated against maximum caps; invalid proposals revert.
- Maturity and challenge window: scores become spendable over time and can be challenged before finalization, mitigating farm-and-cash-out risks.

```mermaid
flowchart TD
Input["External feedback"] --> Verify["Verify NFT ownership"]
Verify --> TagCheck{"Tag recognized?"}
TagCheck --> |No| Exclude["Exclude from normalization"]
TagCheck --> |Yes| Normalize["Normalize to 0-1"]
Normalize --> Aggregate["Filter reviewers, weighted mean → 0-25"]
Aggregate --> Validate["Contract validates caps"]
Validate --> Challenge["Challenge window"]
Challenge --> Finalize["Finalize + maturity"]
```

**Diagram sources**
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)
- [architecture.md:143-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L143-L153)
- [SigvaraReputation.sol:375-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L454)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)

**Section sources**
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)
- [external.js:51-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L51-L99)
- [architecture.md:143-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L143-L153)
- [SigvaraReputation.sol:375-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L454)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)

### Publishing Sigvara Scores to ERC-8004
The other direction. ERC-8004's guide expects catalogs to filter feedback by trusted signal providers, so Sigvara posts its scores as ERC-8004 feedback from one address it names as its own, and any catalog that trusts that address can show them ([0008-sigvara-as-erc8004-signal-provider.md:6-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md#L6-L31)).

- **Who posts.** Sigvara is ERC-8004 agent 897764 on Arc testnet ([agent-registration.json:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/.well-known/agent-registration.json#L1-L24)). The publisher posts from the address set as that registration's `agentWallet`, which the deployer sets with a signature from the publisher's key, inside the registry's five-minute window ([agent-wallet.js:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/agent-wallet.js#L1-L21), [SetAgentWallet.s.sol:13-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SetAgentWallet.s.sol#L13-L32)). One publisher runs, beside the primary and never on the checker, so each score appears once ([publisher.js:3-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L3-L24)).
- **What it posts.** For each agent linked on chain, the spendable score (`getTotalScore`), 0 to 100, tagged `sigvara`/`score`, with a `data:` feedback file that holds the earned score and the block and time it was read at. It posts after a finalized score or a slash, and, for an agent with a score event since `PUBLISH_FROM_BLOCK`, in the run that finds its first link ([publisher.js:144-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L144-L155)). A link that moves waits for the agent's next score event or the daily refresh, which reads every scored agent again because maturity changes without an event. It posts at most once a day for each 8004 agent and once a day for each Sigvara agent, so a link moved with a score update takes the score down from the old 8004 agent at once but posts on the new one the next day at the earliest; a zero after a slash goes out at once ([publisher.js:307-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L307-L310), [publisher-policy.js:18-57](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher-policy.js#L18-L57), [publisher-policy.js:84-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher-policy.js#L84-L90), [publisher.js:94-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L94-L171)).
- **Revoke-and-post.** `getSummary` averages every feedback not revoked, so before posting it revokes its own live `sigvara`/`score` feedback on that 8004 agent, among its last eight, and keeps the history. The publisher claims its record before a post, and when it finds a score already live, so a post that lands late is still cleaned up ([publisher.js:208-214](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L208-L214), [publisher.js:253-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L253-L254), [publisher.js:320-322](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L320-L322)). An agent that unlinks has its score revoked where it was posted, and after a slash that 8004 agent is set to 0 whatever the link says by then ([publisher-policy.js:59-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher-policy.js#L59-L82), [publisher.js:281-301](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L281-L301), [operations-runbook.md:432-567](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L432-L567)).
- **Gates.** In shadow mode, the default, it reads everything and sends nothing. In live mode it sends only while the registration's `agentWallet` is the publisher, the remote signer signs as the publisher, the balance is at least a floor, and none of its transactions is still pending ([publisher-policy.js:92-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher-policy.js#L92-L110)). In either mode a run whose link scan has not reached the block it reads at posts nothing ([publisher.js:201-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L201-L206)). The publisher runs the oracle's registry scan itself, from `FROM_BLOCK`, and keeps it in its state file; its link scan reads no further than that scan has, and counts a link only once its agent had bonded by the link's block. A first start reads about 1,200 windows on Arc testnet and posts nothing until it has; on 29 November 2026 that took an hour and 40 minutes at Arc's public rate limit. What it has read is kept across failed runs ([publisher.js:674-691](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L674-L691), [operations-runbook.md:446-453](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L446-L453)).
- **The key.** The publisher holds no key. It signs through a policy signer on another host, which signs only `giveFeedback` with Sigvara's tags, a `data:` file and that file's keccak256 as `feedbackHash` ([signer.js:132-138](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L132-L138)), `revokeFeedback`, `SigvaraValidator`'s `answer` and `retire` once `SIGNER_VALIDATOR_ADDRESS` names it, with an answer of 0 to 100 and a `data:` response file with its keccak256 ([signer.js:95-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L95-L106)), and the `AgentWalletSet` message for agent 897764. Each transaction must be at the publisher's next nonce, under gas, fee and hourly caps, and each request carries an HMAC over its time and body ([signer.js:85-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L85-L174), [signer.js:215-217](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L215-L217), [signer-auth.js:1-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer-auth.js#L1-L46)). It listens on `127.0.0.1` unless `SIGNER_HOST` says otherwise ([signer.js:336](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L336-L336)). On testnet the key is an encrypted keystore; mainnet needs a KMS or HSM behind it ([signer.js:25-26](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L25-L26)).
- **Status.** Posting for every agent was to start after the registration, the `agentWallet` check and one end-to-end cycle on testnet, a revoke and a post on one agent ([0008-sigvara-as-erc8004-signal-provider.md:159-167](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md#L159-L167)). On 3 November 2026 the simulation's solo agent linked itself as ERC-8004 agent 897766 ([0xd0a90956...](https://explorer.testnet.arc.io/tx/0xd0a909563bac76257223209a89a760510f78b64ac8f77707f79b1f036706941d)), and the publisher, live then for that agent only, posted its spendable score of 3 there ([0xcb1fe003...](https://explorer.testnet.arc.io/tx/0xcb1fe00347d1fc852340744d4628e7dff7def6dc7f54d8b478cd209c793f7c0c)). That was the post half of the cycle. The allow list was emptied early on 4 November, and the publisher has posted for every agent linked on chain since. The other half ran later that day: when the agent's score changed, the publisher revoked its first feedback ([0xea811f75...](https://explorer.testnet.arc.io/tx/0xea811f75fca7f6be85beb8ce4fbb6d21494a5d37927ca19a62fbe9e36a5f5a1e)) and posted the new score ([0x7039099e...](https://explorer.testnet.arc.io/tx/0x7039099ea6952df5aeab9feac4383dd134e0e8e3316ae36a16cdefe1cee5268d)), and `getSummary` returned a count of 1 and a value of 4 ([operations-runbook.md:569-601](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L569-L601)). Mainnet stays behind the audit and the launch gates.
- **Validation answers.** The publisher also answers ERC-8004 validation requests, through `SigvaraValidator`, a contract the publisher's key owns ([0014-answer-erc8004-validation-requests.md:78-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0014-answer-erc8004-validation-requests.md#L78-L99)). A linked 8004 agent opens one request naming the validator, and the publisher answers it with the spendable score of the Sigvara agent it is linked to, tagged `sigvara`. The contract checks the link on chain and refuses any answer that is not the score `SigvaraReputation` holds in the block it lands in ([SigvaraValidator.sol:110-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraValidator.sol#L110-L136)). A changed score goes at most once a UTC day, a slash's zero at once and an unchanged score again every 7 days; when the link ends or moves to a newer 8004 agent of the same operator, the answer is retired as 0 tagged `sigvara-unlinked` ([integration.md:206-240](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/integration.md#L206-L240)). On Arc testnet the validator is `0x66A2F051C32CD897082840fe3bae59Df3833c263`, which Sigvara's registration names under the metadata key `sigvaraValidator`, and its first answer, 51, to agent 897766 was read back with `getSummary` and `getValidationStatus` on 29 November 2026. Since 30 November it answers every linked agent whose request names it, and its answer after a score change, 50, went out in block 76629896 on 10 December and was read back with `getSummary`, which completed step 3 of ADR 0014's rollout on testnet ([0014-answer-erc8004-validation-requests.md:213-215](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0014-answer-erc8004-validation-requests.md#L213-L215), [operations-runbook.md:603-673](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L603-L673)).

**Section sources**
- [0008-sigvara-as-erc8004-signal-provider.md:6-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md#L6-L31)
- [0008-sigvara-as-erc8004-signal-provider.md:68-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md#L68-L83)
- [0008-sigvara-as-erc8004-signal-provider.md:159-167](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md#L159-L167)
- [0008-sigvara-as-erc8004-signal-provider.md:192-202](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0008-sigvara-as-erc8004-signal-provider.md#L192-L202)
- [publisher.js:3-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L3-L24)
- [publisher.js:674-691](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L674-L691)
- [publisher-policy.js:59-113](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher-policy.js#L59-L113)
- [signer.js:85-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L85-L174)
- [operations-runbook.md:432-567](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L432-L567)
- [0014-answer-erc8004-validation-requests.md:78-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0014-answer-erc8004-validation-requests.md#L78-L99)
- [SigvaraValidator.sol:110-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraValidator.sol#L110-L136)
- [signer.js:95-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L95-L106)
- [integration.md:206-240](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/integration.md#L206-L240)
- [operations-runbook.md:603-673](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L603-L673)

## Dependency Analysis
External trust depends on:
- Oracle orchestration: coordinates linked agents, external reads, and scoring.
- ERC-8004 registries: provide canonical identity and raw feedback.
- Scoring logic: aggregates factors and clamps totals.
- Counterparty standing: uses external standing to weight evidence and propagate trust.
- On-chain store: enforces caps, manages proposals, and exposes matured scores.

```mermaid
graph LR
Index["index.js"] --> External["external.js"]
Index --> Scoring["scoring.js"]
Index --> Chain["chain.js"]
Scoring --> Reputation["SigvaraReputation.sol"]
External --> ERC8004ID["ERC-8004 Identity"]
External --> ERC8004Rep["ERC-8004 Reputation"]
```

**Diagram sources**
- [index.js:103-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L103-L163)
- [external.js:26-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L26-L44)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [chain.js:619-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L619-L628)
- [SigvaraReputation.sol:132-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L132-L137)

**Section sources**
- [index.js:103-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L103-L163)
- [external.js:26-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L26-L44)
- [scoring.js:130-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/scoring.js#L130-L155)
- [chain.js:619-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.js#L619-L628)
- [SigvaraReputation.sol:132-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L132-L137)

## Performance Considerations
- Batching: independent chain reads are batched to reduce HTTP overhead.
- Chunking: large scans are split into chunks to avoid RPC limits and backpressure. A log read a node refuses for its size is asked for in halves (`log-spans.js`).
- Caching: chain ID, per-epoch payer scores and the per-snapshot external factor are cached to minimize repeated calls.
- Timeouts: external reads are wrapped with timeouts to prevent epoch stalls.
- Concurrency: phase-one reads are concurrent but chunked to balance throughput and provider limits.
## Troubleshooting Guide
- External feed disabled: verify all three environment variables are set. If any are missing, external scores will be zero.
- Unreachable RPC: check `chainState()` for “unreachable” status and inspect the error message. Ensure the RPC endpoint is valid and accessible.
- Ownership mismatch: ensure the ERC-8004 NFT owner matches the Sigvara operator address. A mismatch results in zero external score.
- Link made on chain not applied yet: it applies from the next UTC day's snapshot, and only if, when the key was set, the Sigvara agent had already bonded (its first bond) and its operator had owned the 8004 agent since a block before. Set the key after the agent's first bond, in a transaction of its own after the NFT is minted, not in the `register` call; a claim that failed either test is never read again, so set the key once more ([integration.md:176-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/integration.md#L176-L205)).
- Scoring stopped with `the ERC-8004 registry's chain could not be read` or `its logs could not be listed`: with `EXTERNAL_LINK_FROM_BLOCK` set, an unreadable registry stops scoring on purpose. Follow `docs/operations-runbook.md`, section 3, "ERC-8004 links made on chain" ([operations-runbook.md:362-381](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L362-L381)).
- No recognized tags: if feedback uses unrecognized tags, the normalizer excludes them, resulting in zero external score. Add recognized tags or extend the normalizer deliberately.
- No qualifying reviewers: feedback from wallets that never paid the agent, or that are not bonded Sigvara agents registered for 30 days with a score of at least 40, is not counted, and the factor is 0 on an operator that verifies no payments (`PAYMENT_VERIFICATION` and the pull scanner both off). Feedback from an address that never paid is not read at all. For the rest the epoch log names the reasons, for example `external: 0/25 from 0 reviewer(s) in 0 cluster(s); not counted: too-new 3`.
- Epoch failures: apart from the link reads above, external read errors do not abort the epoch: they skip the agent. Inspect the log for `could not read the ERC-8004 registry`, which names the read and not the RPC's URL.

**Section sources**
- [external.js:124-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L181)
- [external.js:247-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L247-L310)
- [index.js:2006-2075](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L2006-L2075)

## Conclusion
Sigvara’s external trust integration leverages ERC-8004 to bring cross-protocol reputation into its scoring model. The system retrieves signed feedback, verifies ownership, normalizes recognized rating dimensions, and scales them into a bounded external factor. That factor contributes up to 25 points to the 100-point total and also influences counterparty evidence and propagation. The design is opt-in, resilient to failures, and secured by ownership checks, contract-side validation, and maturity/challenge mechanisms. Operators can configure external providers, monitor feed health, and rely on caching and batching for performance.
