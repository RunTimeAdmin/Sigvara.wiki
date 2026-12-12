# Cross-Chain Considerations

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [arc.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md)
- [deploy-testnet.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md)
- [quickstart.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md)
- [Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol)
- [Upgrade.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [external.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js)
- [chain.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.test.js)
- [abis.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts)
- [SigvaraReader.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [RUNBOOK-second-operator.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/RUNBOOK-second-operator.md)
- [oracle README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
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
This document explains how to deploy Sigvara across multiple blockchain networks and how cross-chain operations should be designed around the current codebase. The repository currently implements a single-chain trust layer on top of ERC-8004 identity, with an off-chain oracle that computes reputation scores and writes them to `SigvaraReputation`. No cross-chain state mirroring is planned, and no bridge contracts or cross-chain message-passing logic are present in this repository today. Solana payments are a candidate on the [roadmap](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/roadmap.md).

Payments can already come from a second chain: a payment chain ([ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md)). Identities, bonds, proposals and scores stay on the scored chain, and the oracle only reads payments from the other ([payment-chains.js:6-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L6-L9)). It is off by default ([payment-chains.js:43-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L43-L45)). Base Sepolia is the first chain the ADR names, and since 7 November 2026 it has counted on both operators, `on` from block 55462500 at about 01:55 UTC. Two test payments, from a plain key and from a smart wallet, are held alike by both with their payer-signed outcomes, and both are in finalized roots ([simulation.md:88-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/simulation.md#L88-L156), [0009-payments-on-base.md:3-6](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L3-L6)). Elysium testnet runs in shadow on the checker only, which credits nothing ([0009-payments-on-base.md:253-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L253-L254)).

The key design constraint for any future cross-chain deployment is that agent identities are chain-scoped: the DID method embeds the source chain ID into the identifier and its hash. That makes direct identity reuse across chains unsafe without explicit bridging rules. Reputation scores are also anchored per chain because they depend on on-chain payments, feedback, slashing history, maturity time, and operator handovers.

For multi-chain deployments, the safest approach is to treat each network as an independent Sigvara instance with its own registry, staking asset, oracle operators, and governance, while using shared operational practices, monitoring, and upgrade procedures. Any future cross-chain bridge must preserve slashability, ownership, maturity, and evidence integrity rather than merely copying score numbers.

## Project Structure
At a high level, the repository contains:
- Solidity contracts for identity, reputation, staking, oracle bonding, fees, and token utilities.
- Foundry scripts for deployment and upgrades.
- A Node-based oracle service that indexes events, verifies payment-backed attestations, and proposes/finalizes scores.
- A TypeScript SDK for consumers and integration tests.
- Documentation covering architecture, Arc deployment, quickstart, and security posture.

```mermaid
graph TB
subgraph "Contracts"
ID["SigvaraIdentity"]
REP["SigvaraReputation"]
STK["SigvaraStaking"]
ORB["SigvaraOracleBond"]
FEES["SigvaraEpochFees"]
SVR["SVRToken"]
end
subgraph "Scripts"
DEP["Deploy.s.sol"]
UPG["Upgrade.s.sol"]
end
subgraph "Oracle Service"
ORA["Oracle Indexer<br/>Event Scanner + Score Computation"]
EXT["External Feed Reader"]
end
subgraph "SDK"
TS_SDK["TypeScript SDK"]
end
DEP --> ID
DEP --> REP
DEP --> STK
DEP --> SVR
UPG --> ID
UPG --> REP
UPG --> STK
UPG --> ORB
UPG --> FEES
ORA --> ID
ORA --> REP
ORA --> STK
EXT --> ID
EXT --> REP
TS_SDK --> ID
TS_SDK --> REP
TS_SDK --> STK
```

**Diagram sources**
- [Deploy.s.sol:163-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L163-L235)
- [Upgrade.s.sol:190-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L190-L213)
- [external.js:124-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L170)
- [abis.ts:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L21)

**Section sources**
- [overview.md:104-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L158)
- [architecture.md:1-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L42)

## Core Components
For multi-chain deployment, the following components must be understood and replicated per chain:

| Component | Responsibility | Multi-Chain Implication |
|---|---|---|
| `SigvaraIdentity` | Registers agents, stores operator, Ed25519 public key, status, transfer history, and derives chain-scoped DIDs. | Each chain gets its own identity registry; the same agent address has different DIDs across chains. |
| `SigvaraReputation` | Anchors computed reputation scores, challenge windows, maturity, and slash effects. | Scores cannot be blindly copied across chains; they must be recomputed from local evidence. |
| `SigvaraStaking` | Manages bonds, slashing, unbonding, and minimum stake enforcement. | Bond assets and gas tokens differ by chain; Arc uses USDC as native gas and as the stake token, on testnet since 12 December 2026 (the retired testnet contracts hold a faucet SVR token). |
| `SigvaraOracleBond` | Records bonded oracle operators and enables slashing of operator performance bonds. | Operator sets should be independent per chain unless a coordinated cross-chain governance model is implemented. |
| `SigvaraEpochFees` | Collects epoch fees when enabled. Never deployed, and left out of the mainnet launch and the first audit. | Fee policy and collection may vary by chain. `script/DeployEpochFees.s.sol` refuses chain 5042. |
| Oracle service | Scans identity/reputation events, verifies payment-backed attestations, computes scores, and proposes/finalizes them. | Each chain needs its own indexer configuration, RPC provider, start block, and external feed settings. |
| TypeScript SDK | Provides registration, verification, challenge-response, and threshold checks. | Consumers configure one chain at a time through addresses and chain ID. |
| `SigvaraReader` | Stateless read helper for on-chain consumers: `isTrusted`, `isTrustedFresh` (adds a limit on the score’s age) and `trust`. `isTrusted` can also ask for a `minBond`. The protocol never calls it. It is deployed on Arc testnet at `0xE7FA0d55f5792E9E552419aFA374dE2FB2Eef0A1` (block 76939584, tag `arc-testnet-2026-12-12`). | Deploy one per chain, pointed at that chain’s identity, reputation and staking proxies. |
| `SigvaraValidator` | Answers ERC-8004 validation requests with the linked agent's spendable score, and refuses any answer `SigvaraReputation` does not hold. Not upgradeable; the publisher's key owns it. It is deployed on Arc testnet at `0x66A2F051C32CD897082840fe3bae59Df3833c263` (block 74645550, tag `arc-testnet-2026-11-29`). | Deploy one per chain, bound at construction to that chain's ERC-8004 Validation and Identity Registries and its identity and reputation proxies. |

**Section sources**
- [overview.md:144-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L144-L158)
- [quickstart.md:25-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L25-L32)
- [arc.md:20-37](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L20-L37)

## Architecture Overview
Sigvara is not itself a cross-chain protocol. It is a computed-reputation and staked-slashing layer built on top of ERC-8004 identity and raw feedback. The [roadmap](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/roadmap.md) has no state mirroring: Base payments come from [ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md), read directly, and Solana payments are a candidate on the same pattern.

```mermaid
graph TB
subgraph "Current Single-Chain Design"
EID["ERC-8004 Identity Registry"]
EREP["ERC-8004 Reputation Registry"]
SIG_ID["SigvaraIdentity"]
SIG_REP["SigvaraReputation"]
SIG_STK["SigvaraStaking"]
ORA["Oracle Service"]
end
subgraph "Planned Cross-Chain Phase"
ARC["Arc / Ethereum-like Chain"]
BASE["Base"]
SOL["Solana"]
LZ["Bridge (none, not planned)"]
end
EID --> ORA
EREP --> ORA
ORA --> SIG_REP
SIG_STK --> SIG_REP
SIG_ID --> SIG_REP
ARC --- LZ
BASE --- LZ
SOL --- LZ
Note["No cross-chain state mirroring is planned.<br/>No bridge implementation exists in this repository."]
```

**Diagram sources**
- [overview.md:769-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L769-L782)
- [architecture.md:1-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L42)

**Section sources**
- [overview.md:769-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L769-L782)

## Detailed Component Analysis

### DID Method and Cross-Chain Identity Boundaries
The DID method is `did:sigvara:<chainId>:<agentAddress>`, and the on-chain index key is derived from the chain ID and agent address. This means:
- An agent registered on Arc testnet (`5042002`) has a different DID from the same address on Arc mainnet (`5042`).
- A bridge cannot simply move a DID across chains without defining which chain’s identity is authoritative.
- If a bridge mirrors identity, it must decide whether the mirrored identity is read-only, transferable, or bound to a new operator on the destination chain.

```mermaid
flowchart TD
Start["Agent registers on Source Chain"] --> DeriveDID["Derive didHash from chainId + agentAddress"]
DeriveDID --> StoreOnSource["Store identity on source chain"]
StoreOnSource --> CheckBridge{"Cross-chain bridge required?"}
CheckBridge --> |No| LocalUse["Use locally on source chain"]
CheckBridge --> |Yes| DefineRules["Define cross-chain identity rules"]
DefineRules --> DestinationChain["Mirror or re-register on destination chain"]
DestinationChain --> NewDID["Destination DID includes destination chainId"]
NewDID --> LocalUse
```

**Diagram sources**
- [overview.md:168-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L168-L184)
- [whitepaper.md:69-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md#L69-L85)

**Section sources**
- [overview.md:168-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L168-L184)
- [whitepaper.md:69-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md#L69-L85)

### Reputation Anchoring and State Synchronization
Reputation is not just a number. It is composed of fee activity, success rate, tenure, external trust, community flags, and propagation. The oracle proposes a score, the contract stores a proposed score during a challenge window, and after finalization the score matures over time. Slashing zeroes the score and clears the maturity anchor.

For cross-chain synchronization:
- Do not copy finalized scores directly between chains.
- Use the destination chain’s oracle to recompute scores from destination-chain evidence.
- If a bridge carries ERC-8004 feedback or payment settlement proofs, those become inputs to the destination oracle, not the output.
- Maturity must restart or be recalculated on the destination chain because it depends on local timestamps, handovers, and slash history.

```mermaid
sequenceDiagram
participant SRC as "Source Chain"
participant ORA_SRC as "Source Oracle"
participant REP_SRC as "SigvaraReputation (Source)"
participant BRIDGE as "Planned Bridge"
participant ORA_DST as "Destination Oracle"
participant REP_DST as "SigvaraReputation (Destination)"
SRC->>ORA_SRC : Provide attestations and payment data
ORA_SRC->>REP_SRC : proposeReputation(didHash, data, evidenceRoot)
REP_SRC-->>ORA_SRC : Challenge window open
ORA_SRC->>REP_SRC : finalizeReputation(didHash)
REP_SRC-->>SRC : Matured score available
Note over SRC,REP_SRC : Score is anchored locally and cannot be safely copied.
BRIDGE->>ORA_DST : Carry verified evidence or feedback roots
ORA_DST->>REP_DST : Recompute score from destination-chain data
REP_DST-->>SRC : Destination score is independent
```

**Diagram sources**
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [architecture.md:83-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L83-L100)

**Section sources**
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [architecture.md:83-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L83-L100)

### Multi-Chain Deployment Patterns
The repository already supports deploying to multiple EVM networks through Foundry scripts and environment-driven configuration. The Arc deployment guide shows how chain-specific facts such as gas tokens, RPC endpoints, explorer behavior, and bond token decimals affect deployment.

Recommended multi-chain patterns:
- Per-chain deployment artifacts: keep `deployments/{chainId}.json` for each target network.
- Per-chain operator sets: do not assume the same oracle wallet can operate all chains identically.
- Per-chain bond assets: Arc uses USDC as native gas, and the agent stake and the oracle bond have been USDC on testnet too since 12 December 2026 (the retired testnet contracts hold a faucet SVR token). Mainnet will hold them in USDC as well, as ADR 0015 and ADR 0016 set.
- Per-chain launch parameters: the contracts hold the period floors and ceilings (score window, slash challenge, unbonding, maturity rate) on every chain, but the deploy scripts’ launch checks apply only on chain 5042 (Arc mainnet). There they refuse a missing stake or bond token or any but Arc's USDC, a minimum stake under 5 USDC or an operator bond under 1,000 USDC, either one over 1,000,000 USDC, and a missing guardian or one that is the deployer, the oracle, the committee or the slasher. On any other chain the testnet defaults apply unless the numbers are stated, except that `DeployOracleBond` refuses one address as both slasher and payee on every chain, and both default to the deployer, so a run that states neither stops. `Deploy.s.sol` checks the stake token, and `DeployOracleBond.s.sol` the bond token.
- Per-chain pause guardian: `GUARDIAN_ADDRESS` is optional on a testnet and required on mainnet. It can pause new registrations, stake deposits, score proposals and bond deposits for three days at a time, and nothing else.
- Per-chain upgrade procedures: simulate against forks, verify proxy storage slots, and rehearse critical upgrades before broadcasting.

```mermaid
flowchart TD
Plan["Select target chains"] --> Config["Configure RPC, chainId, gas token, bond token"]
Config --> Deploy["Run Deploy.s.sol per chain"]
Deploy --> Artifacts["Commit deployments/{chainId}.json"]
Artifacts --> OracleConfig["Point oracle at chain"]
OracleConfig --> Verify["Run SDK integration tests"]
Verify --> Monitor["Monitor health, divergence, and metrics"]
```

**Diagram sources**
- [arc.md:1-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L1-L18)
- [arc.md:67-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L67-L90)
- [Deploy.s.sol:207-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L207-L235)

**Section sources**
- [arc.md:1-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L1-L18)
- [arc.md:67-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L67-L90)
- [Deploy.s.sol:207-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L207-L235)

### Contract Instantiation Strategies
The deployment script deploys implementations, deploys UUPS proxies, initializes contracts, wires roles, and writes addresses to `deployments/{chainId}.json`. Upgrades deploy fresh implementations and update proxy pointers.

Key instantiation rules for multi-chain deployments:
- Always deploy fresh implementations per chain.
- Initialize reputation with the identity registry address before enabling scoring.
- Initialize staking with identity, reputation, and bond token addresses.
- Set maturity rate and other chain-specific parameters during initialization.
- Record proxy and implementation addresses for rollback and incident review.

```mermaid
classDiagram
class SigvaraIdentity {
+registerAgent(agentAddress, ed25519PubKey, signature)
+updateStatus(didHash, newStatus)
+rotatePublicKey(didHash, newEd25519PubKey)
+computeDidHash(agentAddress)
}
class SigvaraReputation {
+proposeReputation(didHash, data, evidenceRoot)
+finalizeReputation(didHash)
+getTotalScore(didHash)
+meetsThreshold(didHash, threshold)
+zeroReputation(didHash)
}
class SigvaraStaking {
+depositStake(didHash, amount)
+initiateSlash(didHash, victim, evidenceHash)
+executeSlash(didHash)
+hasMinimumStake(didHash) bool
}
class SigvaraOracleBond {
+admit(operator)
+isActiveOperator(address) bool
+bondOf(address) uint256
}
SigvaraReputation --> SigvaraIdentity : "validates identity"
SigvaraStaking --> SigvaraIdentity : "checks status and stake view"
SigvaraStaking --> SigvaraReputation : "slash zeroes score"
SigvaraReputation --> SigvaraOracleBond : "requires bonded operator"
```

**Diagram sources**
- [Deploy.s.sol:163-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L163-L235)
- [Upgrade.s.sol:190-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L190-L213)
- [abis.ts:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L21)

**Section sources**
- [Deploy.s.sol:163-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L163-L235)
- [Upgrade.s.sol:190-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L190-L213)

### Network-Specific Configuration
Arc demonstrates how network differences matter:
- Gas token: USDC is native gas on Arc, not ETH.
- Bond token configuration: the contracts take the bond token by address at initialization, and decimals must match the intended economic model.
- RPC providers: production oracle indexing should use a dedicated provider rather than the public endpoint, and the provider has to be measured, not assumed. On Arc testnet only QuickNode worked among the alternatives: dRPC accepts `eth_getLogs` ranges of only about 100 blocks and no JSON-RPC batch over 10 calls, and Blockdaemon returns nothing for older transactions.
- External feeds: the oracle can read an external ERC-8004 feed on another chain (Base Sepolia historically), but that is a read-only signal, not a bridge.
- Payment chains: the oracle can read payments from another chain with an RPC, asset, start block and fee unit of its own, up to that chain's `finalized` block rather than a block count ([payment-chains.js:145-156](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L145-L156), [payment-chains.js:13-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L13-L14)). It stops before the first block dated at or after the last block the scored chain's registry scan has read, as the scored chain's own payment scan stops at that block, since transfers are asked for only to the agents that scan has found ([index.js:1395-1401](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1395-L1401), [payment-chains.js:548-565](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L548-L565), [index.js:1209-1217](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1209-L1217)). An address derived from a key is the same account on every chain and a contract is not, so a payment to an agent registered at a contract is skipped as `contract_recipient` ([payment-chains.js:15-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L15-L17)). This reads and never writes that chain, so it is not a bridge either ([payment-chains.js:6-7](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L6-L7)).

```mermaid
flowchart TD
Env[".env or environment variables"] --> Oracle["Oracle service"]
Env --> SDK["TypeScript SDK"]
Oracle --> ChainRPC["Chain RPC"]
Oracle --> ExternalRPC["External RPC for ERC-8004 feed"]
SDK --> ChainRPC
ChainRPC --> Contracts["Identity, Reputation, Staking"]
ExternalRPC --> ExternalContracts["External Identity/Reputation"]
```

**Diagram sources**
- [arc.md:20-37](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L20-L37)
- [arc.md:92-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L92-L119)
- [external.js:124-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L170)

**Section sources**
- [arc.md:20-37](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L20-L37)
- [arc.md:92-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L92-L119)
- [external.js:124-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L170)

### Security Considerations for Cross-Chain Operations
Because cross-chain bridges are not yet implemented, the most important security guidance is to avoid assumptions about trustless identity or reputation movement.

Critical risks:
- **Bridge vulnerabilities:** A bridge that copies state without verifying ownership, slashing history, or maturity can create false trust.
- **Reentrancy attacks:** While not specific to cross-chain, any bridge contract interacting with Sigvara contracts must respect reentrancy guards and the order of state changes.
- **State consistency guarantees:** A destination chain must never accept a score higher than what its local oracle would compute from verified evidence.
- **Identity hijacking:** Bridging a DID without proving control of the agent address or operator can allow attackers to impersonate agents.
- **Slashing evasion:** If a bridge moves an agent to a new chain without transferring bond exposure, the agent becomes unslashable on the destination.
- **Maturity manipulation:** Copying a matured score bypasses the intended delay that prevents newly acquired reputation from being instantly spent.

Operational safeguards:
- Treat each chain as independently governed until a formal cross-chain governance model is audited.
- Require destination-chain oracle recomputation instead of trusting source-chain scores.
- Keep slash authority and operator admission separate from bridge administration.
- Monitor bridge liveness, message delivery, and disagreement rates.

**Section sources**
- [overview.md:209-234](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L209-L234)
- [overview.md:262-328](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L262-L328)
- [overview.md:686-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L686-L712)

### Practical Examples: Oracle Nodes Across Networks
The oracle service is the operational heart of multi-chain deployment. For each network:
- Configure RPC URL, identity contract address, reputation contract address, and start block.
- Set `EXPECTED_CHAIN_ID` (`5042` for Arc mainnet, `5042002` for the testnet). With it set, nothing is read for scoring or signed while the RPC reports another chain. A state file saved on another chain is refused either way. Unset, the oracle signs for whatever chain `RPC_URL` serves and says so at startup.
- Fund the oracle wallet with the chain’s gas token.
- Enable payment scanning if desired, understanding that it changes scores and requires consistent configuration across operators.
- Point external feeds only if reading another chain’s ERC-8004 feedback is supported and configured.

```mermaid
flowchart TD
Start["Start oracle node"] --> LoadEnv["Load .env configuration"]
LoadEnv --> InitChain["Initialize chain reader"]
InitChain --> ScanEvents["Scan first bonds and operator changes"]
ScanEvents --> ComputeScores["Compute 6-factor reputation"]
ComputeScores --> Propose["Propose reputation on chain"]
Propose --> Finalize["Finalize after challenge window"]
Finalize --> Health["Publish health and metrics"]
```

**Diagram sources**
- [arc.md:92-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L92-L119)
- [arc.md:174-202](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L174-L202)
- [chain.test.js:76-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.test.js#L76-L204)

**Section sources**
- [arc.md:92-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L92-L119)
- [arc.md:174-202](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L174-L202)
- [chain.test.js:76-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.test.js#L76-L204)

### Handling Network Latency
Network latency affects both event indexing and transaction submission:
- Use reliable RPC providers for oracle indexing rather than public endpoints.
- Avoid relying on a single host for primary oracle, checker, and watcher processes.
- Handle timeouts when refreshing chain IDs or reading external feeds.
- Ensure only one oracle instance runs per signing key to avoid nonce collisions.

```mermaid
flowchart TD
RPC["RPC Provider"] --> Timeout{"Request timed out?"}
Timeout --> |Yes| Retry["Retry with backoff or alternate RPC"]
Timeout --> |No| Read["Read chainId or logs"]
Retry --> Read
Read --> Cache["Cache chainId and errors"]
Cache --> Health["Report health status"]
```

**Diagram sources**
- [external.js:124-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L170)
- [arc.md:121-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L121-L171)

**Section sources**
- [external.js:124-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L170)
- [arc.md:121-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L121-L171)

### Managing Gas Optimization Across Networks
Gas optimization differs by chain:
- On Arc, gas is paid in USDC as the native token, so fee estimation and script execution may require legacy mode if standard EIP-1559 estimation fails.
- Bond token decimals matter: if pointing bonds at USDC, ensure amounts and contract initialization match the token’s decimal model. On chain 5042 the deploy scripts refuse any stake or bond token but Arc's USDC at 6 decimals, and a minimum stake or bond over 1,000,000 USDC, which is how a figure written in 18 decimals would look.
- Batch operations where possible, but do not batch unrelated cross-chain state changes.
- Separate simulation and broadcast steps to reduce risk.

```mermaid
flowchart TD
Estimate["Estimate gas"] --> ArcCheck{"Is gas token USDC-native?"}
ArcCheck --> |Yes| LegacyFallback["Retry with legacy mode if needed"]
ArcCheck --> |No| StandardFlow["Standard EVM gas flow"]
LegacyFallback --> Broadcast["Broadcast deployment or upgrade"]
StandardFlow --> Broadcast
Broadcast --> Verify["Verify deployed addresses and roles"]
```

**Diagram sources**
- [arc.md:36-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L36-L44)
- [arc.md:796-808](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L796-L808)
- [Deploy.s.sol:207-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L207-L235)

**Section sources**
- [arc.md:36-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L36-L44)
- [arc.md:796-808](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L796-L808)
- [Deploy.s.sol:207-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L207-L235)

### Monitoring and Alerting Strategies for Multi-Chain Deployments
Monitoring should cover:
- Oracle health and divergence endpoints.
- Payment scan progress and start blocks.
- External feed connectivity and chain ID.
- Operator bonding status and ability to propose.
- Proxy implementation versions and upgrade history.
- SDK integration test results against live chains.

```mermaid
graph TB
subgraph "Monitoring Surface"
Health["/health"]
Divergence["/divergence"]
Evidence["/evidence/:didHash"]
Metrics["/metrics"]
end
subgraph "Alerts"
OracleDown["Oracle down"]
DivergenceHigh["Disagreement rate high"]
ExternalFeedBroken["External feed broken"]
OperatorNotBonded["Operator not bonded or admitted"]
UpgradeMismatch["Proxy implementation mismatch"]
end
Health --> OracleDown
Divergence --> DivergenceHigh
Metrics --> ExternalFeedBroken
Metrics --> OperatorNotBonded
Metrics --> UpgradeMismatch
```

**Diagram sources**
- [arc.md:121-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L121-L171)
- [overview.md:686-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L686-L712)

**Section sources**
- [arc.md:121-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L121-L171)
- [overview.md:686-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L686-L712)

## Dependency Analysis
The core dependency relationships relevant to multi-chain deployment are:
- `SigvaraReputation` depends on `SigvaraIdentity` to validate that a DID was registered and that the agent is not slashed.
- `SigvaraStaking` depends on `SigvaraIdentity` for status and stake-view wiring.
- The oracle depends on both identity and reputation contracts, plus optional external feeds.
- The SDK depends on ABIs and addresses for identity, reputation, and staking.

```mermaid
graph LR
SDK["SDK"] --> ID["SigvaraIdentity"]
SDK --> REP["SigvaraReputation"]
SDK --> STK["SigvaraStaking"]
ORA["Oracle"] --> ID
ORA --> REP
ORA --> STK
REP --> ID
STK --> ID
```

**Diagram sources**
- [abis.ts:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L21)
- [external.js:124-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L170)
- [Deploy.s.sol:163-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L163-L235)

**Section sources**
- [abis.ts:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L21)
- [external.js:124-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/external.js#L124-L170)
- [Deploy.s.sol:163-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L163-L235)

## Performance Considerations
Multi-chain performance depends on oracle scalability, RPC reliability, and chain throughput:
- Run primary, checker, and watcher on separate hosts with separate RPC providers.
- Rate-limit public read endpoints like `/score` and `/evidence` because they perform chain reads and Merkle tree reconstruction.
- Avoid running multiple oracle instances with the same signing key due to nonce collisions.
- Prefer deterministic, forward-only scanning for payment events and persist checkpoints carefully.
- Treat an external feed the node cannot answer for as unknown and not as no feedback. The agent is skipped for that epoch, so the rest still score and its factor does not drop for the wrong reason.

**Section sources**
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)
- [arc.md:121-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L121-L171)
- [arc.md:174-202](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L174-L202)

## Troubleshooting Guide
Common multi-chain and cross-chain readiness issues:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Oracle cannot propose scores | Operator not bonded or not admitted, or the signing wallet is not the signer its operator named (main) | Check `SigvaraOracleBond.isActiveOperator` for the signing wallet and the admin admission steps. |
| Reputation proposals revert | Identity registry not wired or stake view not set | Upgrade reputation and identity in the documented order and initialize required storage. |
| External score remains zero | No ERC-8004 link, feed not configured, or no feedback from an address that paid the agent | Configure external RPC and verify agent linkage. A node that cannot answer for the feed skips the agent rather than scoring it zero, and `GET /score` answers `502`. The epoch still runs for the rest, except with `EXTERNAL_LINK_FROM_BLOCK` set, where a registry whose chain cannot be read stops all scoring (`docs/operations-runbook.md`, section 3). |
| Payment factors collapse after restart | State file lost or not on a persistent volume, so recorded payments and outcomes are gone | Restore the newest off-box copy if there is one (`docs/operations-runbook.md`, section 1). Otherwise re-post the settlement hashes to `/attest` with a token, adding `success` only where the primary holds a token holder's outcome; payer-signed outcomes the other operator holds come back through the import at the next epoch, unless their deadline passed more than `PAYER_OUTCOMES_IMPORT_GRACE_HOURS` before it runs. The scan restarts at `PAYMENT_SCAN_FROM_BLOCK` by itself, because its checkpoint was in the lost file, and it never refills an outcome. |
| Registrations, deposits, proposals or bond deposits revert with `InflowsPausedUntil` | A guardian pause is running | Wait for the time in the error, at most three days, or for the guardian or admin to lift it. Exits, disputes, rulings, slash execution and finalization are not paused. |
| Same-key oracle transactions collide | Multiple instances running with same private key | Run only one instance per signing key. |
| Cross-chain score mismatch | Attempting to copy source score to destination | Recompute destination score from destination-chain evidence. |

**Section sources**
- [arc.md:310-391](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L310-L391)
- [arc.md:449-556](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L449-L556)
- [arc.md:160-202](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L160-L202)

## Conclusion
Sigvara’s current codebase is a single-chain computed-reputation and staked-slashing layer. Base payments are read directly under [ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md), Solana payments are a candidate on the [roadmap](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/roadmap.md), and no bridge contracts or cross-chain protocols exist in this repository. For multi-chain deployments today, the correct pattern is to deploy independent Sigvara instances per chain, configure per-chain oracle nodes, and enforce strict separation of identity, reputation, staking, and governance.

Any future cross-chain bridge must treat identity as chain-bound, reputation as recomputable only from verified evidence, and slashing as non-transferable unless explicitly modeled. The safest cross-chain strategy is to mirror verifiable inputs—such as payment settlement proofs or ERC-8004 feedback roots—and let each destination chain compute its own matured, slashable reputation.

## Appendices

### Current Roadmap Context
The repository’s [roadmap](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/roadmap.md) lists Solana payments as a candidate and no state mirroring. Treat every chain as an isolated trust domain.

**Section sources**
- [overview.md:769-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L769-L782)

### Testnet Deployment Reference
The Arc testnet runbook provides a concrete example of role assignment, deployment commands, and pre-deployment security considerations.

**Section sources**
- [deploy-testnet.md:1-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L1-L36)
