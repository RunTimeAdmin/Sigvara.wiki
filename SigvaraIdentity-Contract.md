# SigvaraIdentity Contract

<cite>
**Referenced Files in This Document**
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [0001-erc8004-as-identity-layer.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraIdentity.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
- [0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)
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
SigvaraIdentity is the foundational agent registry for the Sigvara system. It anchors AI agent identities on-chain, binds an Ethereum operator to each agent, stores the agent’s Ed25519 public key, and enforces a strict lifecycle around bonding, suspension, slashability, and operator control. The contract uses deterministic DID hashing so that clients can reproduce identity identifiers off-chain without querying storage.

The most important design principle is “bond before trust”: registration alone does not make an agent Active. An agent becomes Active only after its operator has deposited enough stake to satisfy the staking collateral check. This prevents free minting of unslashable identities and keeps reputation, slashing, and operator accountability aligned with real economic backing.

## Project Structure
SigvaraIdentity lives under the main Solidity source tree alongside related contracts such as SigvaraStaking, SigvaraReputation, and SigvaraEpochFees. Its tests are in the Foundry test suite, and client-side usage is demonstrated in the SDK verifier helper.

```mermaid
graph TB
Client["Client or Off-chain Tool"] --> SDK["SDK Verifier Helper"]
SDK --> Registry["SigvaraIdentity"]
Registry --> StakingView["IStakeView<br/>hasMinimumStake(didHash)"]
Registry --> StakingCore["SigvaraStaking<br/>(STAKING_CORE_ROLE)"]
```

**Diagram sources**
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraIdentity.sol:37-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L37-L41)
- [SigvaraIdentity.sol:179-197](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L179-L197)
- [SigvaraStaking.sol:313-331](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L313-L331)

**Section sources**
- [SigvaraIdentity.sol:1-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L1-L32)
- [SigvaraStaking.sol:313-331](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L313-L331)

## Core Components
This section documents the data model, roles, events, and primary write functions that define the agent registry.

### AgentIdentity Struct
AgentIdentity is the canonical record for one agent identity. It contains:
- `operator`: the Ethereum address authorized to manage stake-related operations and status transitions.
- `agentAddress`: the agent’s Ethereum address; this forms the DID component.
- `ed25519PubKey`: a raw 32-byte Ed25519 public key used by off-chain challenge-response authentication.
- `status`: the current lifecycle state.
- `registeredAt`: the block timestamp when the identity was first registered.

```mermaid
classDiagram
class AgentIdentity {
+address operator
+address agentAddress
+bytes32 ed25519PubKey
+AgentStatus status
+uint256 registeredAt
}
class SigvaraIdentity {
+registerAgent(agentAddress, ed25519PubKey, signature) bytes32
+rotatePublicKey(didHash, newEd25519PubKey) void
+updateStatus(didHash, newStatus) void
+offerOperatorTransfer(didHash, newOperator) void
+acceptOperatorTransfer(didHash) void
+computeDidHash(agentAddress) bytes32
+getIdentity(didHash) AgentIdentity
+standingOf(didHash)
+isActive(didHash) bool
}
SigvaraIdentity --> AgentIdentity : "stores"
```

**Diagram sources**
- [SigvaraIdentity.sol:56-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L56-L64)
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [SigvaraIdentity.sol:572-597](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L572-L597)

**Section sources**
- [SigvaraIdentity.sol:56-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L56-L64)

### Roles and Upgradeability
SigvaraIdentity uses OpenZeppelin upgradeable access control:
- `DEFAULT_ADMIN_ROLE` and `UPGRADER_ROLE` are granted to the admin, intended to be a governance timelock on production.
- `STAKING_CORE_ROLE` is granted to the staking core so it can initiate slashes, suspend agents during disputes, and reinstate them after dispute resolution.
- The contract is UUPS-upgradeable, with `_authorizeUpgrade` restricted to the upgrader role.
- The mainnet target splits the two: an admin Safe holds `DEFAULT_ADMIN_ROLE` and a 48 hour timelock holds `UPGRADER_ROLE`. On main, `initialize` makes `UPGRADER_ROLE` its own role admin and the admin of `STAKING_CORE_ROLE`, so the admin cannot grant either role in the next transaction, and a grant of `STAKING_CORE_ROLE` waits out the timelock’s delay. The admin can still revoke `STAKING_CORE_ROLE` at once (`TimelockedGrants`), but not `UPGRADER_ROLE`.
- `setStakeView` requires `UPGRADER_ROLE` on main, because the contract it points at decides who counts as bonded. Its NatSpec on main says to resolve every Pending or Disputed slash proposal before repointing it, or before revoking `STAKING_CORE_ROLE` from the staking contract: every drop and every executed slash calls back into this registry with that role and reverts without it, and on main the staking contract reinstates a dropped slash's agent only if this view says it is bonded ([SigvaraIdentity.sol:533-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L533-L537)).
- `GUARDIAN_ROLE` (from `InflowGuard`) may call `pauseInflows()`, which makes `registerAgent` revert with `InflowsPausedUntil` for three days. A pause ends by itself, the guardian or the admin can lift it early, and the next one cannot start until a day after the last would have ended. Status changes, key rotation and operator transfers are never paused.
- The Arc testnet proxy has run this implementation since 7 December 2026, when it took the refusal of a duplicate registration before its signature is checked (`8f5e34a`, tag `arc-testnet-2026-12-07`). It has had `standingOf` since 16 November 2026 (`949cc17`, tag `arc-testnet-2026-11-16`) and the rest of it since 26 October 2026, but it was initialised by the September code, so its admin still administers every role. One EOA holds both the admin and the upgrade role there, so `setStakeView` is still a single-key call. The guardian role is granted.

**Section sources**
- [SigvaraIdentity.sol:37-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L37-L41)
- [SigvaraIdentity.sol:179-197](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L179-L197)
- [SigvaraIdentity.sol:672-673](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L672-L673)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
- [0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)

### Events
Important emitted events include:
- `AgentRegistered`: emitted when a new agent is registered.
- `PublicKeyRotated`: emitted when the Ed25519 key changes.
- `AgentStatusUpdated`: emitted for every status transition.
- `OperatorTransferOffered`, `OperatorTransferCancelled`, `OperatorTransferred`: emitted during operator handover.
- `StakeViewSet`: emitted when the collateral oracle is configured.
- `InflowsPaused` and `InflowsResumed` (from `InflowGuard`): emitted when a guardian pause starts or is lifted early.

These events are the primary signal layer for indexers and off-chain monitors tracking agent lifecycle and operator changes.

**Section sources**
- [SigvaraIdentity.sol:131-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L131-L142)

## Architecture Overview
SigvaraIdentity is the identity layer. It does not hold tokens itself but depends on a staking view contract to enforce minimum collateral before allowing an agent to become Active. The staking core also holds special authority to mark agents as Slashed and to apply slash-related suspensions.

```mermaid
sequenceDiagram
participant Operator as "Operator"
participant Agent as "Agent Address"
participant Registry as "SigvaraIdentity"
participant StakeView as "IStakeView"
participant StakingCore as "SigvaraStaking"
Agent-->>Operator : signature over registrationDigest
Operator->>Registry : registerAgent(agentAddress, ed25519PubKey, signature)
Registry-->>Operator : didHash
Note over Registry : Status is PendingBond
Operator->>StakingCore : depositStake(didHash, amount)
StakingCore->>Registry : updateStatus(didHash, Active), once the stake reaches minimumStake
Registry->>StakeView : hasMinimumStake(didHash)
StakeView-->>Registry : true/false
Registry-->>StakingCore : success or revert
StakingCore->>Registry : updateStatus(didHash, Suspended)
StakingCore->>Registry : updateStatus(didHash, Slashed)
```

**Diagram sources**
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)

**Section sources**
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraIdentity.sol:179-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L179-L218)
- [SigvaraIdentity.sol:297-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L399)

## Detailed Component Analysis

### Agent Lifecycle State Machine
The lifecycle is intentionally restrictive:
- Registration creates `PendingBond`.
- Only after sufficient stake is confirmed does the agent become `Active`.
- Operators can suspend themselves; the staking core can suspend during slash initiation.
- Reinstatement into `Active` requires collateral.
- `Slashed` is terminal.

```mermaid
stateDiagram-v2
[*] --> PendingBond : "registerAgent()"
PendingBond --> Active : "depositStake() reaches minimumStake"
Active --> Suspended : "operator.updateStatus() or StakingCore.initiateSlash()"
Suspended --> Active : "operator.updateStatus() or StakingCore reinstates"
Active --> Slashed : "StakingCore.executeSlash()"
Suspended --> Slashed : "StakingCore.executeSlash()"
Slashed --> [*] : "terminal"
```

**Diagram sources**
- [overview.md:209-236](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L209-L236)
- [SigvaraIdentity.sol:56-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L56-L64)
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)

Key invariants:
- Registration mints `PendingBond`, never `Active`.
- Any transition into `Active` requires the agent to hold at least `minimumStake`.
- Nothing returns to `PendingBond`; an agent does not become un-bonded, it suspends and exits.
- Only `STAKING_CORE_ROLE` can set `Slashed`.
- `Slashed` is terminal: no key rotation, no status change.
- Suspended agents may rotate their Ed25519 key for compromise recovery.

**Section sources**
- [overview.md:209-236](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L209-L236)
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [SigvaraIdentity.t.sol:878-904](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L878-L904)

### Registration Workflow: registerAgent
Registration proves that the agent address controls the claimed identity and agrees to be associated with the caller as operator.

Inputs:
- `agentAddress`: the agent’s Ethereum address.
- `ed25519PubKey`: raw 32-byte Ed25519 public key.
- `signature`: the agent’s signature over `registrationDigest`.

Validation and behavior:
- Reverts with `InflowsPausedUntil` while a guardian pause is running.
- Rejects zero agent address and zero public key.
- Computes `didHash` deterministically from chain ID and agent address.
- Rejects duplicate registrations.
- Verifies the signature using `SignatureChecker`, supporting both EOAs and ERC-1271 contracts.
- Stores the identity with status `PendingBond`.
- Adds the agent to the operator’s indexed list.
- Emits `AgentRegistered`.

```mermaid
flowchart TD
Start(["registerAgent Entry"]) --> ValidateInputs["Validate agentAddress and ed25519PubKey"]
ValidateInputs --> ComputeDid["Compute didHash"]
ComputeDid --> CheckDuplicate{"Already registered?"}
CheckDuplicate --> |Yes| RevertDuplicate["Revert AlreadyRegistered"]
CheckDuplicate --> |No| VerifySig["Verify agent signature over registrationDigest"]
VerifySig --> StoreIdentity["Store AgentIdentity with PendingBond"]
StoreIdentity --> IndexOperator["Add didHash to operatorAgents"]
IndexOperator --> EmitEvent["Emit AgentRegistered"]
EmitEvent --> End(["Return didHash"])
```

**Diagram sources**
- [SigvaraIdentity.sol:242-273](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L273)
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)

Security properties:
- The digest binds chain ID, registry address, agent address, operator, and Ed25519 key, preventing replay across chains, deployments, operators, and key swaps.
- Signature verification supports ERC-1271, so agent contracts like Safe wallets can register themselves.

**Section sources**
- [SigvaraIdentity.sol:242-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L323)
- [SigvaraIdentity.t.sol:526-604](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L526-L604)

### Key Rotation: rotatePublicKey
Only the operator may rotate the Ed25519 public key. Slashed agents cannot rotate. Suspended agents can rotate, enabling recovery after key compromise.

Behavior:
- Requires the agent to be registered.
- Requires the caller to be the operator.
- Rejects slashed agents.
- Rejects zero public keys.
- Updates the stored key and emits `PublicKeyRotated`.

```mermaid
flowchart TD
Start(["rotatePublicKey Entry"]) --> RequireRegistered["Require registered"]
RequireRegistered --> RequireOperator["Require operator"]
RequireOperator --> SlashCheck{"Status is Slashed?"}
SlashCheck --> |Yes| RevertSlashed["Revert SlashedAgentImmutable"]
SlashCheck --> |No| ZeroKeyCheck{"New key is zero?"}
ZeroKeyCheck --> |Yes| RevertZero["Revert ZeroPubKey"]
ZeroKeyCheck --> UpdateKey["Update ed25519PubKey"]
UpdateKey --> EmitRotate["Emit PublicKeyRotated"]
EmitRotate --> End(["Exit"])
```

**Diagram sources**
- [SigvaraIdentity.sol:330-338](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L330-L338)

**Section sources**
- [SigvaraIdentity.sol:330-338](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L330-L338)
- [SigvaraIdentity.t.sol:668-722](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L668-L722)

### Status Management: updateStatus
`updateStatus` is the central gatekeeper for lifecycle transitions.

Rules:
- Slashed agents are immutable: no further status updates.
- Transitions back to `PendingBond` are forbidden.
- If the target status is `Slashed`, the caller must have `STAKING_CORE_ROLE`.
- Otherwise, non-staking-core callers must be the operator.
- If the agent is under slash suspension (`slashSuspended`), the operator cannot lift it; only the staking core can reinstate.
- Transitioning to `Active` requires the stake view to be set and the agent to have sufficient collateral.
- When the staking core sets `Suspended`, it marks the slash suspension lock; when it sets `Active`, it clears the lock.

```mermaid
flowchart TD
Start(["updateStatus Entry"]) --> RequireRegistered["Require registered"]
RequireRegistered --> SlashImmutable{"Current status Slashed?"}
SlashImmutable --> |Yes| RevertSlashed["Revert SlashedAgentImmutable"]
SlashImmutable --> |No| PendingBondCheck{"Target is PendingBond?"}
PendingBondCheck --> |Yes| RevertPending["Revert CannotReturnToPendingBond"]
PendingBondCheck --> |No| RoleCheck{"Target is Slashed?"}
RoleCheck --> |Yes| RequireStakingCore["Require STAKING_CORE_ROLE"]
RoleCheck --> |No| OperatorCheck{"Caller is operator?"}
OperatorCheck --> |No| RevertNotOperator["Revert NotOperator"]
OperatorCheck --> |Yes| SlashLockCheck{"slashSuspended?"}
SlashLockCheck --> |Yes| RevertSlashLock["Revert SlashSuspensionLocked"]
SlashLockCheck --> |No| ActiveCollateral{"Target is Active?"}
ActiveCollateral --> |Yes| CheckCollateral["Check stakeView.hasMinimumStake"]
ActiveCollateral --> |No| UpdateState["Update status"]
CheckCollateral --> CollateralOk{"Collateral sufficient?"}
CollateralOk --> |No| RevertCollateral["Revert InsufficientCollateral"]
CollateralOk --> |Yes| UpdateState
UpdateState --> SlashLockUpdate{"Is staking core toggling Suspended/Active?"}
SlashLockUpdate --> SetLock["Set or clear slashSuspended"]
SetLock --> EmitStatus["Emit AgentStatusUpdated"]
EmitStatus --> End(["Exit"])
```

**Diagram sources**
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)

**Section sources**
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [SigvaraIdentity.t.sol:55-132](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L55-L132)
- [SigvaraIdentity.t.sol:728-863](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L728-L863)

### Operator Transfer: offerOperatorTransfer, cancelOperatorTransfer, acceptOperatorTransfer
Operator transfer is a two-step process to prevent accidental loss of control:
1. Current operator offers the agent to a new operator.
2. New operator accepts only if they control the offered address and the agent is bonded.

Constraints:
- Slashed agents cannot be transferred.
- Transfers are blocked while slash suspension is pending.
- New operator cannot be zero or the same as the current operator.
- Acceptance requires sufficient collateral through the stake view.
- On acceptance, the operator index is updated, ownership metadata is recorded, and `OperatorTransferred` is emitted. The recorded change time (`operatorChangedAt`) restarts the score’s maturity in `SigvaraReputation`, however mature the score was. The Arc testnet reputation proxy has done this since 26 October 2026.

```mermaid
sequenceDiagram
participant OldOp as "Old Operator"
participant NewOp as "New Operator"
participant Registry as "SigvaraIdentity"
OldOp->>Registry : offerOperatorTransfer(didHash, newOperator)
Registry-->>OldOp : emit OperatorTransferOffered
NewOp->>Registry : acceptOperatorTransfer(didHash)
Registry->>Registry : validate slash and collateral
Registry-->>NewOp : emit OperatorTransferred
```

**Diagram sources**
- [SigvaraIdentity.sol:412-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L412-L470)

**Section sources**
- [SigvaraIdentity.sol:412-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L412-L470)
- [SigvaraIdentity.t.sol:145-466](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L145-L466)

### Relationship with ERC-8004 Identity Standards and DID Methodology
SigvaraIdentity implements a deterministic DID method:
- `didHash = keccak256("did:sigvara:", block.chainid, ":", agentAddress)`
- Clients can compute `didHash` off-chain via `computeDidHash`.
- The registry stores the agent’s Ethereum address and Ed25519 public key, enabling verifiers to bind on-chain identity to cryptographic credentials.

The repository’s architecture decision document explains why ERC-8004 is chosen as the identity layer. In practice, SigvaraIdentity provides the on-chain anchor and operator-controlled identity records, while higher layers use DID-based references and verifiable claims. The ADR names ERC-8004 agent ids as the long-term key and calls this contract legacy, as a direction of travel. Its 22 October 2026 update records that the cutover has not happened: every agent is still keyed by its `didHash`, `script/Deploy.s.sol` deploys this contract for mainnet, and it is what the deployed components read and write.

```mermaid
graph LR
AgentAddr["Agent Ethereum Address"] --> DidMethod["DID Method<br/>did:sigvara:<chainId>:<agentAddress>"]
DidMethod --> DidHash["Deterministic didHash"]
DidHash --> Registry["SigvaraIdentity Storage"]
Registry --> PublicKey["Ed25519 Public Key"]
```

**Diagram sources**
- [SigvaraIdentity.sol:22-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L31)
- [SigvaraIdentity.sol:568-570](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L568-L570)
- [0001-erc8004-as-identity-layer.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md)

**Section sources**
- [SigvaraIdentity.sol:22-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L31)
- [SigvaraIdentity.sol:568-570](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L568-L570)
- [0001-erc8004-as-identity-layer.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md)

## Dependency Analysis
SigvaraIdentity has minimal but critical dependencies:
- OpenZeppelin upgradeable contracts for access control and proxy upgradeability.
- `TimelockedGrants` and `InflowGuard`, two small abstract bases in this repository (main): the first lets the admin revoke at once any role the upgrader administers, the second adds the guardian’s pause on registrations.
- OpenZeppelin cryptography utilities for signature verification.
- A staking view interface to enforce collateral requirements.
- Integration with SigvaraStaking through role-based slash and suspension flows.

```mermaid
graph TB
OZAccess["OpenZeppelin AccessControlUpgradeable"] --> Registry["SigvaraIdentity"]
OZProxy["OpenZeppelin UUPSUpgradeable"] --> Registry
OZCrypto["OpenZeppelin SignatureChecker"] --> Registry
IStakeView["IStakeView"] --> Registry
SigvaraStaking["SigvaraStaking"] --> Registry
```

**Diagram sources**
- [SigvaraIdentity.sol:4-7](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L4-L7)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraIdentity.sol:37-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L37-L41)

**Section sources**
- [SigvaraIdentity.sol:4-7](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L4-L7)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraIdentity.sol:37-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L37-L41)

## Performance Considerations
- Operator agent indexing was optimized from linear scan to constant-time swap-and-pop removal using a position map. This prevents long operator lists from blocking transfers.
- Paging helpers exist for large operator lists, but consumers should page carefully because removal order is not stable due to swap-and-pop. `operatorAgentCount` gives the length to page against, and `getOperatorAgentsPaged` works out the remaining length instead of adding `offset` and `limit`, so a limit of the maximum value returns the rest of the list without overflowing.
- Registration is gas-only and leaves agents in `PendingBond`, avoiding expensive activation logic until collateral is posted.
- View functions like `computeDidHash` and `isActive` are cheap and suitable for off-chain checks before submitting transactions.
- `standingOf(didHash)` returns only the operator, the status and `registeredAt`, the three fields reputation and staking act on, and skips the agent address and Ed25519 key that `getIdentity` also copies out of storage. `registeredAt` is zero for a didHash never registered, and its status then reads `Active`, the zero value, so check `registeredAt` first ([SigvaraIdentity.sol:576-592](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L576-L592)).
## Troubleshooting Guide
Common issues and their causes:

- Registration reverts with bad signature:
  - Missing or invalid signature.
  - Signature signed by wrong agent key.
  - Signature lifted by another operator.
  - Public key swapped after signing.
  - Signature replayed against another registry deployment.

- Registration reverts with `InflowsPausedUntil`:
  - A guardian pause is running. It ends by itself within three days, or sooner if the guardian or admin lifts it.

- Activation fails:
  - Stake view not set.
  - Agent does not meet minimum stake.
  - Attempting to return to `PendingBond`.

- Operator transfer fails:
  - No outstanding offer.
  - Caller is not the offered recipient.
  - Slash suspension is pending.
  - Insufficient collateral.
  - Target operator is zero or same as current operator.

- Key rotation fails:
  - Caller is not operator.
  - Agent is slashed.
  - New public key is zero.

- Status manipulation prevention:
  - Only staking core can slash.
  - Operator cannot lift slash suspension.
  - Slashed agents are immutable.
  - Returning to `Active` always requires collateral.

**Section sources**
- [SigvaraIdentity.sol:148-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L148-L162)
- [SigvaraIdentity.sol:297-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L399)
- [SigvaraIdentity.sol:412-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L412-L470)
- [SigvaraIdentity.t.sol:526-634](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L526-L634)
- [SigvaraIdentity.t.sol:668-863](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L668-L863)

## Conclusion
SigvaraIdentity provides a secure, deterministic, and economically grounded agent registry. Its design ensures that identity, operator control, cryptographic keys, and stake-backed accountability are tightly coupled. The lifecycle prevents free minting of unslashable identities, protects against key hijacking and operator abuse, and exposes clear events and views for off-chain systems to monitor and interact with agent identities.
## Appendices

### Practical Workflows

#### Agent Registration Workflow
1. Client computes `registrationDigest(agentAddress, operator, ed25519PubKey)`.
2. Agent address signs the digest.
3. Operator calls `registerAgent(agentAddress, ed25519PubKey, signature)`.
4. Registry emits `AgentRegistered` and stores the agent in `PendingBond`.
5. Operator deposits stake through the staking contract until `hasMinimumStake` returns true.
6. The deposit that carries the bond to `minimumStake` activates the agent: `SigvaraStaking` calls `updateStatus(didHash, Active)` itself, so the operator does not have to.
7. Registry verifies collateral and emits `AgentStatusUpdated`.

**Section sources**
- [SigvaraIdentity.sol:242-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L323)
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [verifier.ts:468-516](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L468-L516)

#### Key Rotation Procedure
1. Operator detects key compromise or wants to rotate.
2. Operator calls `rotatePublicKey(didHash, newEd25519PubKey)`.
3. Registry validates operator and rejects slashed agents.
4. Registry emits `PublicKeyRotated`.

**Section sources**
- [SigvaraIdentity.sol:330-338](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L330-L338)
- [SigvaraIdentity.t.sol:668-722](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L668-L722)

#### Operator Transfer Example
1. Current operator calls `offerOperatorTransfer(didHash, newOperator)`.
2. New operator calls `acceptOperatorTransfer(didHash)`.
3. Registry validates slash state and collateral.
4. Registry updates operator index and emits `OperatorTransferred`.

**Section sources**
- [SigvaraIdentity.sol:412-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L412-L470)
- [SigvaraIdentity.t.sol:145-466](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L145-L466)
