# Identity Layer

<cite>
**Referenced Files in This Document**   
- [ADR 0001 — ERC-8004 as the identity layer](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [did.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [keys.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [SigvaraIdentity.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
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
This document explains Sigvara’s identity layer and how it builds on ERC-8004. ERC-8004 provides canonical agent identity and a raw signed feedback ledger; Sigvara adds computed reputation and staked accountability on top. The system anchors an off-chain Ed25519 key to an on-chain agent registry, manages operator control, enforces a strict status lifecycle, and integrates with staking and slashing so that only bonded agents can earn spendable reputation.

The design intentionally separates:
- Canonical identity and raw feedback (ERC-8004).
- Computed reputation score (SigvaraReputation).
- Bonding, unbonding, and slashing (SigvaraStaking).
- On-chain identity extension for Ed25519 keys and slash state (SigvaraIdentity).

Direction of travel, not the present state: ADR 0001 makes ERC-8004 agent ids the intended long-term key, with `SigvaraIdentity` shrinking to an extension keyed to one. That cutover has not happened. Every agent registered today is keyed by its `didHash` in `SigvaraIdentity`, which `script/Deploy.s.sol` deploys for mainnet and which every deployed component reads and writes.

**Section sources**
- [ADR 0001 — ERC-8004 as the identity layer:1-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md)

## Project Structure
The identity layer spans Solidity contracts and a TypeScript SDK:
- Solidity core:
  - `SigvaraIdentity.sol`: deterministic DID derivation, Ed25519 public key anchoring, operator management, and status transitions.
  - `SigvaraReputation.sol`: oracle-proposed, challenge-windowed, finalized reputation scores with maturity.
  - `SigvaraStaking.sol`: stake bonds, unbonding, slash initiation/dispute/resolution, and execution.
- TypeScript SDK:
  - `did.ts`, `agent.ts`, `keys.ts`, `challenge.ts`, `types.ts`: DID formatting, Ed25519 key handling, A2A challenge-response, and shared types.
- Documentation and tests:
  - `reputation-model.md` describes scoring factors and lifecycle behavior.
  - `SigvaraIdentity.t.sol` exercises registration, status transitions, transfers, and storage layout.

```mermaid
graph TB
subgraph "On-chain"
ID["SigvaraIdentity<br/>DID + Ed25519 key + Status"]
REP["SigvaraReputation<br/>Computed Score"]
STK["SigvaraStaking<br/>Bond + Slash"]
E8004["ERC-8004<br/>Canonical Agent + Raw Feedback"]
end
subgraph "Off-chain"
SDK["TypeScript SDK<br/>DID / Keys / Challenge"]
ORACLE["Oracle Network<br/>Score Computation"]
end
SDK --> ID
ORACLE --> REP
STK --> ID
REP --> ID
REP -. reads .-> E8004
```

**Diagram sources**
- [SigvaraIdentity.sol:20-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L107)
- [SigvaraReputation.sol:23-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L75)
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L44)
- [ADR 0001 — ERC-8004 as the identity layer:11-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L11-L36)

**Section sources**
- [SigvaraIdentity.sol:20-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L107)
- [SigvaraReputation.sol:23-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L75)
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L44)
- [did.ts:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L1-L29)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [keys.ts:1-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L1-L126)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

## Core Components
- **SigvaraIdentity**: Anchors each agent by a deterministic `didHash`, stores the Ed25519 public key, tracks the operator, and enforces status transitions. It also exposes a stake view gate so returning to Active requires sufficient collateral.
- **SigvaraReputation**: Stores oracle-computed six-factor scores, enforces a challenge window, and applies maturity so earned points become spendable gradually. It binds scores to registered, non-slashed, bonded agents.
- **SigvaraStaking**: Manages stake deposits, unbonding, slash proposals, disputes, and execution. Slashing marks the agent Slashed and zeros its reputation.
- **SDK**: Provides deterministic DID computation, Ed25519 key generation and encoding, and A2A challenge-response with audience binding.

Key responsibilities:
- Deterministic DID: `did:sigvara:<chainId>:<agentAddress>` → `keccak256(...)`.
- Operator-controlled identity lifecycle and transfer.
- Off-chain cryptographic identity (Ed25519) anchored on-chain.
- Reputation computed off-chain but enforced on-chain via bonding and slashing.

**Section sources**
- [SigvaraIdentity.sol:20-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L107)
- [SigvaraReputation.sol:23-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L75)
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L44)
- [did.ts:18-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L18-L28)
- [agent.ts:25-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L27-L118)
- [keys.ts:89-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L89-L125)
- [challenge.ts:21-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L27-L48)

## Architecture Overview
The identity layer is layered:
1. ERC-8004 defines canonical agent identity and raw feedback.
2. SigvaraIdentity extends identity with Ed25519 keys and slash state, plus operator control.
3. SigvaraStaking enforces “bond before trust” and provides economic finality through slashing.
4. SigvaraReputation computes and stores normalized reputation, gated by bond and identity checks.

```mermaid
sequenceDiagram
participant Client as "Client / SDK"
participant Registry as "SigvaraIdentity"
participant Staking as "SigvaraStaking"
participant Reputation as "SigvaraReputation"
participant Oracle as "Oracle"
participant E8004 as "ERC-8004"
Client->>Registry : registerAgent(agentAddress, ed25519PubKey, signature)
Registry-->>Client : didHash (PendingBond)
Client->>Staking : depositStake(didHash, amount)
alt amount >= minimumStake
Staking->>Registry : updateStatus(didHash, Active)
end
Oracle->>Reputation : proposeReputation(didHash, data, evidenceRoot)
Reputation->>Registry : check identity + stakeView
Reputation-->>Client : finalizeReputation(didHash) after window
Reputation-. reads .-> E8004 : external feedback
```

**Diagram sources**
- [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L295-L321)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L298-L341)
- [SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L448)
- [ADR 0001 — ERC-8004 as the identity layer:24-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L24-L36)

## Detailed Component Analysis

### DID Methodology and Key Anchoring
- DID format: `did:sigvara:<chainId>:<agentAddress>`.
- DID hash: `keccak256(abi.encodePacked("did:sigvara:", chainId, ":", agentAddress))`.
- Off-chain Ed25519 public key (raw 32 bytes) is stored in `SigvaraIdentity` for A2A challenge-response verification.
- SDK helpers:
  - `formatDid`, `computeDidHash` mirror on-chain derivation.
  - `pubKeyToBytes32` converts Ed25519 public key to bytes32 hex for registration.
  - `pubKeyToMultibase` produces W3C DID-compatible multibase representation.

```mermaid
flowchart TD
Start(["Create Agent"]) --> GenKeys["Generate Ed25519 Keypair"]
GenKeys --> FormatDid["Format DID<br/>did:sigvara:<chainId>:<agentAddress>"]
FormatDid --> ComputeHash["Compute didHash<br/>keccak256(...)"]
ComputeHash --> Register["Register on SigvaraIdentity<br/>with signature"]
Register --> StoreKey["Store Ed25519 Public Key<br/>bytes32"]
```

**Diagram sources**
- [did.ts:8-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L8-L28)
- [SigvaraIdentity.sol:22-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L24-L31)
- [keys.ts:102-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L102-L125)

**Section sources**
- [did.ts:8-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L8-L28)
- [SigvaraIdentity.sol:22-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L24-L31)
- [keys.ts:89-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L89-L125)

### Registration Process and Signature Binding
- Registration digest binds:
  - Chain ID and registry address (prevents replay across deployments).
  - Agent address (claims ownership).
  - Operator address (binds who controls the identity).
  - Ed25519 public key (prevents key substitution).
- Verification uses `SignatureChecker`, supporting EOAs and ERC-1271 contracts.
- New identities start in `PendingBond`; they are not immediately Active.

```mermaid
sequenceDiagram
participant Client as "Operator"
participant Registry as "SigvaraIdentity"
participant Wallet as "Agent Address"
Client->>Registry : registrationDigest(agentAddress, operator, ed25519PubKey)
Wallet->>Wallet : sign(EIP-191 digest)
Client->>Registry : registerAgent(agentAddress, ed25519PubKey, signature)
Registry->>Registry : verifyRegistration()
Registry-->>Client : didHash (status = PendingBond)
```

**Diagram sources**
- [SigvaraIdentity.sol:229-260](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L240-L271)
- [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L295-L321)

**Section sources**
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L240-L321)
- [SigvaraIdentity.t.sol:409-544](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L499-L634)

### Operator Management and Agent Transfer
- Operator is the account controlling stake and status changes.
- Two-step transfer prevents accidental loss:
  - `offerOperatorTransfer(didHash, newOperator)`
  - `acceptOperatorTransfer(didHash)`
- Transfers are blocked while slash is pending and require the agent to be bonded at handover.
- Transfer records:
  - `operatorChangedAt` restarts reputation maturity.
  - `operatorTransferCount` reports ownership history.

```mermaid
flowchart TD
Offer["offerOperatorTransfer(newOperator)"] --> CheckSlash{"Slash pending?"}
CheckSlash --> |Yes| Block["Revert"]
CheckSlash --> |No| Accept["acceptOperatorTransfer()"]
Accept --> CheckBond{"Has minimum stake?"}
CheckBond --> |No| Revert["Revert InsufficientCollateral"]
CheckBond --> |Yes| Update["Update operator,<br/>record changedAt,<br/>increment count"]
```

**Diagram sources**
- [SigvaraIdentity.sol:398-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L410-L468)

**Section sources**
- [SigvaraIdentity.sol:398-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L410-L468)
- [SigvaraIdentity.t.sol:145-219](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L145-L219)

### Status State Machine
States:
- `PendingBond`: Registered but not yet bonded. It cannot be scored until it is bonded, but any stake it has already posted can be slashed.
- `Active`: Bonded and operational. Can earn reputation.
- `Suspended`: Temporarily halted; may be self-suspended or slashed-initiated.
- `Slashed`: Terminal; cannot rotate keys or change status.

Transitions:
- Registration → `PendingBond`.
- Deposit ≥ minimumStake while `PendingBond` → `Active`.
- Operator ↔ `Suspended` toggle allowed; returning to `Active` requires collateral.
- Staking core sets `Slashed`; no further transitions.
- Slash suspension lock prevents operator from clearing staking-applied suspension mid-slash.
- When a slash proposal is dropped (committee cancel, admin veto or ruling, `expireDispute`, `expireSlash`; the veto and `expireSlash` are on main only, and on the Arc testnet the committee rules), the staking core returns the agent to `Active` if its bond is still at least `minimumStake`. Otherwise the agent stays `Suspended` with the lock cleared, and its operator re-bonds and reactivates it.

```mermaid
stateDiagram-v2
[*] --> PendingBond : "registerAgent"
PendingBond --> Active : "depositStake >= minimumStake"
Active --> Suspended : "updateStatus(operator)"
Suspended --> Active : "updateStatus(operator) if bonded"
Active --> Slashed : "stake.executeSlash()"
Suspended --> Slashed : "stake.executeSlash()"
Slashed --> [*] : "terminal"
```

**Diagram sources**
- [SigvaraIdentity.sol:54-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L56-L64)
- [SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L344-L397)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)

**Section sources**
- [SigvaraIdentity.sol:54-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L56-L64)
- [SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L344-L397)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)
- [SigvaraStaking.sol:626-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L626-L644)
- [SigvaraIdentity.sol:537-548](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L537-L548)
- [SigvaraIdentity.t.sol:55-132](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L55-L132)

### Integration Between Off-Chain Ed25519 Keys and On-Chain Registry
- SDK generates Ed25519 keys and encodes them as bytes32 for on-chain storage.
- `SigvaraIdentity` stores the raw 32-byte public key per agent.
- A2A authentication uses challenge-response:
  - Verifier issues a challenge with prover DID and audience.
  - Prover signs the payload with its Ed25519 secret key.
  - Verifier verifies against the on-chain public key.

```mermaid
sequenceDiagram
participant Verifier as "Verifier"
participant Prover as "Prover Agent"
participant Registry as "SigvaraIdentity"
Verifier->>Prover : issueChallenge(proverDid, audience)
Prover->>Prover : signChallenge(payload)
Prover-->>Verifier : base58(signature)
Verifier->>Registry : getIdentity(didHash)
Registry-->>Verifier : ed25519PubKey
Verifier->>Verifier : verifyChallenge(payload, signature, publicKey)
```

**Diagram sources**
- [agent.ts:68-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L70-L118)
- [challenge.ts:43-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L93)
- [SigvaraIdentity.sol:547-549](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L564-L566)

**Section sources**
- [agent.ts:68-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L70-L118)
- [challenge.ts:43-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L93)
- [keys.ts:89-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L89-L125)
- [SigvaraIdentity.sol:547-549](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L564-L566)

### Reputation Layer on Top of ERC-8004
- ERC-8004 provides canonical identity and raw feedback; Sigvara computes a normalized 6-factor score.
- Factors include fee activity, success rate, tenure, external trust (from ERC-8004), community flags, and propagation.
- Scores are proposed by oracles, challenged during a window, then finalized.
- Maturity ensures earned scores become spendable gradually; transfers restart maturity.

```mermaid
flowchart TD
Link["Link ERC-8004 agent id"] --> External["Read ERC-8004 feedback"]
Payments["Scan payments & attestations"] --> Factors["Compute 6 factors"]
External --> Factors
Factors --> Propose["proposeReputation(didHash, data, root)"]
Propose --> Window["Challenge window"]
Window --> Finalize["finalizeReputation()"]
Finalize --> Mature["Matured score over time"]
```

**Diagram sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L504)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)

**Section sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [reputation-model.md:131-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L132-L149)
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L504)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)

### Practical Lifecycle Examples
- Agent creation:
  - Generate Ed25519 keypair.
  - Compute DID and didHash.
  - Sign registration digest.
  - Call `registerAgent`.
- Activation:
  - Deposit stake ≥ minimumStake.
  - Identity transitions to Active.
- Operation:
  - Perform tasks; receive payments.
  - Oracle proposes reputation; consumers check matured score.
- Recovery:
  - Rotate Ed25519 key if compromised.
  - Suspend and re-bond if needed.
- Exit or penalty:
  - Initiate withdrawal; claim after unbonding.
  - If slashed, identity becomes terminal; must register a new agent.

**Section sources**
- [agent.ts:41-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L43-L51)
- [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L295-L321)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L298-L341)
- [SigvaraIdentity.sol:316-324](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L328-L336)
- [SigvaraStaking.sol:318-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L354-L429)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)

## Dependency Analysis
- `SigvaraIdentity` depends on:
  - AccessControlUpgradeable and UUPSUpgradeable.
  - `TimelockedGrants` (lets the admin revoke upgrader-administered roles at once) and `InflowGuard` (the guardian’s pause on registrations), on main.
  - OpenZeppelin cryptography utilities for signature verification.
  - The `IStakeView` interface to check collateral for activation. It is wired after deployment: until `initializeV2` or `setStakeView` sets it, any move to `Active` reverts with `StakeViewNotSet`, and on main `setStakeView` needs `UPGRADER_ROLE`.
- `SigvaraReputation` depends on:
  - `SigvaraIdentity` to validate scorable agents.
  - Optional `IOperatorSet` to enforce bonded oracles.
- `SigvaraStaking` depends on:
  - `SigvaraIdentity` for status and operator checks.
  - `SigvaraReputation` only via a narrow interface to zero scores on slash.

```mermaid
graph LR
ID["SigvaraIdentity"] --> StakeView["IStakeView"]
REP["SigvaraReputation"] --> ID
REP --> OpSet["IOperatorSet"]
STK["SigvaraStaking"] --> ID
STK --> RepZero["IReputationZero"]
```

**Diagram sources**
- [SigvaraIdentity.sol:4-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L4-L7)
- [SigvaraIdentity.sol:16-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraReputation.sol:8-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L7-L11)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraStaking.sol:11-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L29)

**Section sources**
- [SigvaraIdentity.sol:4-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L4-L7)
- [SigvaraIdentity.sol:16-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraReputation.sol:8-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L7-L11)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraStaking.sol:11-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L29)

## Performance Considerations
- Operator agent list removal was optimized from linear scan to constant-time swap-and-pop using a recorded index. Fallback scan remains for legacy entries.
- Paging functions (`getOperatorAgentsPaged`) allow safe consumption without unbounded gas costs.
- Reputation maturity is computed on read, avoiding frequent writes and allowing accrual even if oracles pause.
- Evidence roots enable off-chain verification without trusting oracle JSON files.
## Troubleshooting Guide
Common issues and resolutions:
- Registration fails due to bad signature:
  - Ensure the agent address signs the exact `registrationDigest`.
  - Verify chain ID and registry address are correct.
- Cannot return to Active after suspension:
  - Ensure minimum stake is posted; activation checks collateral.
- Slash suspension lock prevents reactivation:
  - Only staking core can clear the lock, and it does so when the proposal is dropped: a committee cancel, an admin veto or ruling, `expireDispute` 14 days after a dispute, or `expireSlash` 14 days after the challenge deadline of an undisputed proposal. An executed slash leaves the agent Slashed, which is terminal. The veto, the ruling and `expireSlash` are on main only; on the Arc testnet the committee rules.
- Operator transfer blocked:
  - Slash pending transfers are disallowed; ensure no active slash proposal.
  - Agent must be bonded at handover.
- Reputation not scoring:
  - Agent must be registered, not slashed, and bonded.
  - Identity registry and stake view must be configured.
  - Proposals are closed while a guardian pause is running (main only).
- Registration reverts with `InflowsPausedUntil`:
  - A guardian pause is running (main only). It ends by itself within three days.

**Section sources**
- [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L295-L321)
- [SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L344-L397)
- [SigvaraIdentity.sol:398-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L410-L468)
- [SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)
- [SigvaraIdentity.t.sol:55-132](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L55-L132)

## Conclusion
Sigvara’s identity layer positions ERC-8004 as the canonical foundation for agent identity and raw feedback, while Sigvara adds computed reputation and staked accountability. Deterministic DIDs anchor off-chain Ed25519 keys, operator control is explicit and secure, and the status machine enforces “bond before trust.” Slashing provides economic finality, ensuring reputation is meaningful because it can be destroyed. Together, these components form a robust, extensible identity and reputation system suitable for decentralized AI agent ecosystems.
