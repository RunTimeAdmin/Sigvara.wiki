# Contract Overview & Architecture

<cite>
**Referenced Files in This Document**
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol)
- [SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraOracleBond.sol)
- [Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Deploy.s.sol)
- [Upgrade.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Upgrade.s.sol)
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/foundry.toml)
- [Upgrade.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/Upgrade.t.sol)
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
This document describes the architecture of Sigvara’s smart contract system with a focus on:
- The foundational identity registry and its dependent contracts for staking, reputation, and oracle bonding.
- The UUPS proxy upgrade pattern using OpenZeppelin’s upgradeable primitives.
- Access control, role-based permissions, and upgradeability safeguards.
- Data flow between components, storage layout discipline, gas optimization strategies, and cross-contract communication patterns.
- Deployment, initialization, and upgrade procedures.

The design is modular: identity is the root registry, staking enforces collateral and slashing, reputation stores scored trust, and oracle bonding manages operator performance bonds. All core contracts are upgradeable through UUPS proxies controlled by an `UPGRADER_ROLE`.

## Project Structure
At the protocol level, the relevant source files live under `src/`, deployment logic under `script/`, configuration under `foundry.toml`, and upgrade tests under `test/`.

```mermaid
graph TB
subgraph "Deployment Scripts"
Deploy["Deploy.s.sol"]
Upgrade["Upgrade.s.sol"]
end
subgraph "Core Contracts"
Identity["SigvaraIdentity.sol"]
Staking["SigvaraStaking.sol"]
Reputation["SigvaraReputation.sol"]
OracleBond["SigvaraOracleBond.sol"]
end
subgraph "Configuration"
Foundry["foundry.toml"]
end
subgraph "Tests"
UpgradeTest["Upgrade.t.sol"]
end
Deploy --> Identity
Deploy --> Reputation
Deploy --> Staking
Upgrade --> Identity
Upgrade --> Reputation
Upgrade --> Staking
Upgrade --> OracleBond
Foundry --> Deploy
UpgradeTest --> Identity
UpgradeTest --> Reputation
UpgradeTest --> Staking
```

**Diagram sources**
- [Deploy.s.sol:1-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Deploy.s.sol#L1-L213)
- [Upgrade.s.sol:1-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Upgrade.s.sol#L1-L184)
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/foundry.toml#L1-L30)
- [Upgrade.t.sol:1-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/Upgrade.t.sol#L1-L200)

**Section sources**
- [Deploy.s.sol:1-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Deploy.s.sol#L1-L213)
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/foundry.toml#L1-L30)

## Core Components
- **SigvaraIdentity**: Foundational registry that anchors agent identities (DIDs), tracks operators, status transitions, public key rotation, and operator transfers. It also gates activation against stake via a view into the staking contract.
- **SigvaraStaking**: Manages agent stake tokens, minimum stake enforcement, unbonding withdrawals, and the slash lifecycle including initiation, dispute, execution, and proceeds distribution.
- **SigvaraReputation**: Stores six-factor reputation scores proposed by oracles, with optimistic challenge windows, maturity over time, evidence Merkle roots, and bond-gated oracle admission.
- **SigvaraOracleBond**: Separate performance-bond registry for oracle operators, with deposit/admit/unbond/slash flows and active-operator checks consumed by reputation.

All four contracts inherit from OpenZeppelin’s `Initializable`, `AccessControlUpgradeable`, and `UUPSUpgradeable`, and implement `_authorizeUpgrade` gated by `UPGRADER_ROLE`.

**Section sources**
- [SigvaraIdentity.sol:1-618](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L1-L618)
- [SigvaraStaking.sol:1-666](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L1-L666)
- [SigvaraReputation.sol:1-671](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L1-L671)
- [SigvaraOracleBond.sol:1-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraOracleBond.sol#L1-L327)

## Architecture Overview
The system follows a layered model:
- Identity is the root; it knows about agents and their operators.
- Staking depends on Identity to enforce slash-related state changes and uses Reputation only for zeroing scores after slash.
- Reputation depends on Identity to validate scorable agents and optionally on OracleBond to require bonded operators.
- OracleBond is independent but feeds Reputation’s operator admission check.

```mermaid
classDiagram
class SigvaraIdentity {
+initialize(admin, stakingCore)
+registerAgent(agentAddress, ed25519PubKey, signature)
+rotatePublicKey(didHash, newEd25519PubKey)
+updateStatus(didHash, newStatus)
+offerOperatorTransfer(didHash, newOperator)
+acceptOperatorTransfer(didHash)
+setStakeView(stakeView_)
+computeDidHash(agentAddress)
+isActive(didHash)
+getOperatorAgents(operator)
+getOperatorAgentsPaged(operator, offset, limit)
+_authorizeUpgrade(newImplementation)
}
class SigvaraStaking {
+initialize(admin, identityRegistry_, reputationRegistry_, svrToken_, minimumStake_, challengePeriod_, unbondingPeriod_)
+depositStake(didHash, amount)
+initiateWithdrawal(didHash, amount)
+claimWithdrawal(didHash)
+initiateSlash(didHash, victim, evidenceHash)
+disputeSlash(didHash)
+resolveDispute(didHash, uphold)
+expireDispute(didHash)
+cancelSlash(didHash)
+executeSlash(didHash)
+claimSlashProceeds()
+hasMinimumStake(didHash)
+_authorizeUpgrade(newImplementation)
}
class SigvaraReputation {
+initialize(admin, oracle, stakingCore, slashingCommittee, challengeWindow_)
+proposeReputation(didHash, data, evidenceRoot)
+finalizeReputation(didHash)
+rejectReputation(didHash)
+zeroReputation(didHash)
+setOperatorBond(operatorBond_)
+getTotalScore(didHash)
+verifyEvidence(didHash, leaf, proof)
+_authorizeUpgrade(newImplementation)
}
class SigvaraOracleBond {
+initialize(admin, slasher, svrToken, bondAmount_, unbondingPeriod_, slashBeneficiary_)
+depositBond(amount)
+initiateUnbond()
+withdrawBond()
+admit(operator)
+removeOperator(operator)
+slash(operator, amount)
+isActiveOperator(operator)
+_authorizeUpgrade(newImplementation)
}
SigvaraStaking --> SigvaraIdentity : "reads/writes agent state"
SigvaraStaking --> SigvaraReputation : "zeros score on slash"
SigvaraReputation --> SigvaraIdentity : "validates scorable agent"
SigvaraReputation --> SigvaraOracleBond : "optional operator bond check"
```

**Diagram sources**
- [SigvaraIdentity.sol:1-618](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L1-L618)
- [SigvaraStaking.sol:1-666](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L1-L666)
- [SigvaraReputation.sol:1-671](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L1-L671)
- [SigvaraOracleBond.sol:1-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraOracleBond.sol#L1-L327)

## Detailed Component Analysis

### SigvaraIdentity
SigvaraIdentity is the foundational registry. It:
- Computes deterministic DIDs per chain and agent address.
- Requires agent-signed registration digests to bind an Ethereum address to an Ed25519 public key.
- Tracks operator ownership, status transitions, and operator transfer offers.
- Enforces collateral checks before allowing an agent to become Active again.
- Uses a one-way interface `IStakeView` to avoid circular imports while still checking stake.

Key behaviors:
- Registration requires a valid signature over a digest bound to chain ID, registry address, agent address, operator, and public key.
- Status updates allow operator toggling between Active and Suspended, but Slashed is terminal and can only be set by `STAKING_CORE_ROLE`.
- Operator transfers are two-step: offer then accept, with collateral checks at acceptance.
- Slash suspension lock prevents self-reinstatement during pending slashes.

Storage layout discipline:
- New mappings are appended after existing ones to preserve slot positions across upgrades.
- A secondary index maps operator to agent list plus position tracking for constant-time removal.

Access control:
- `DEFAULT_ADMIN_ROLE` and `UPGRADER_ROLE` granted to admin.
- `STAKING_CORE_ROLE` granted to SigvaraStaking to mark agents as Slashed or manage slash suspension locks.

Upgradeability:
- `_authorizeUpgrade` restricts upgrades to `UPGRADER_ROLE`.
- `initializeV2` wires the stake view after staking is deployed.

```mermaid
flowchart TD
Start(["Register Agent"]) --> ValidateInputs["Validate agentAddress and ed25519PubKey"]
ValidateInputs --> VerifySignature["Verify agent signature over registrationDigest"]
VerifySignature --> ComputeDid["Compute didHash from chainId and agentAddress"]
ComputeDid --> CheckRegistered{"Already registered?"}
CheckRegistered --> |Yes| RevertAlready["Revert AlreadyRegistered"]
CheckRegistered --> |No| CreateIdentity["Create AgentIdentity<br/>status = PendingBond"]
CreateIdentity --> IndexOperator["Push to operatorAgents and record position"]
IndexOperator --> EmitEvent["Emit AgentRegistered"]
EmitEvent --> End(["Done"])
```

**Diagram sources**
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L229-L309)

**Section sources**
- [SigvaraIdentity.sol:1-618](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L1-L618)

### SigvaraStaking
SigvaraStaking manages agent stake and slashing:
- Deposits credit actual received amounts to handle fee-on-transfer tokens safely.
- Enforces minimum stake for activation and withdrawal constraints.
- Implements unbonding periods where queued withdrawals remain slashable.
- Slash lifecycle: initiate -> challenge period -> dispute or execute -> settlement.
- Settlement burns half, distributes quarter to victim and quarter to reporter, marks agent Slashed, and zeros reputation.

Access control:
- `SLASHING_COMMITTEE_ROLE` allows slash initiation and resolution.
- `UPGRADER_ROLE` controls upgrades.
- Admin roles update parameters like minimum stake, challenge period, and unbonding period with lower-bound guards.

Cross-contract interactions:
- Reads `AgentIdentity` from Identity to validate operator and status.
- Calls `identityRegistry.updateStatus` to suspend or slash agents.
- Calls `reputationRegistry.zeroReputation` upon slash execution.

```mermaid
sequenceDiagram
participant Committee as "Slashing Committee"
participant Staking as "SigvaraStaking"
participant Identity as "SigvaraIdentity"
participant Reputation as "SigvaraReputation"
Committee->>Staking : initiateSlash(didHash, victim, evidenceHash)
Staking->>Identity : updateStatus(Suspended)
Note over Staking : Record proposal with snapshot challengeDeadline
alt Operator disputes
Committee->>Staking : disputeSlash(didHash)
Staking->>Staking : Set state=Disputed
else No dispute
Any->>Staking : executeSlash(didHash)
Staking->>Staking : _settleSlash()
Staking->>Identity : updateStatus(Slashed)
Staking->>Reputation : zeroReputation(didHash)
Staking->>Staking : Transfer burn to 0xdead
Staking-->>Victim : Credit claimable
Staking-->>Reporter : Credit claimable
end
```

**Diagram sources**
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L405-L591)
- [SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L332-L385)
- [SigvaraReputation.sol:457-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L457-L473)

**Section sources**
- [SigvaraStaking.sol:1-666](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L1-L666)

### SigvaraReputation
SigvaraReputation stores six-factor reputation scores:
- Oracle proposes scores within capped factors; a challenge window opens.
- Anyone finalizes after the window if not rejected by the slashing committee.
- Scores mature over time at a configurable rate; handovers restart maturity.
- Evidence roots commit to payment leaves; Merkle proofs verify individual payments.
- Optional bonded operator registry integration ensures proposers are admitted and bonded.

Access control:
- `ORACLE_ROLE` allows proposing scores.
- `SLASHING_COMMITTEE_ROLE` allows rejecting proposals.
- `STAKING_CORE_ROLE` allows zeroing scores on slash.
- `UPGRADER_ROLE` controls upgrades.

Cross-contract interactions:
- Reads Identity to ensure the agent exists and is not slashed.
- Uses `stakeView.hasMinimumStake` via Identity to enforce bonding requirement.
- Optionally reads `operatorBond.isActiveOperator` to gate oracle proposer eligibility.

```mermaid
flowchart TD
Propose["Oracle proposes score"] --> ValidateFactors["Validate factor caps"]
ValidateFactors --> RequireScorable["Require scorable agent via Identity"]
RequireScorable --> StorePending["Store PendingScore with evidenceRoot"]
StorePending --> ChallengeWindow["Challenge window starts"]
ChallengeWindow --> Decision{"Rejected by committee?"}
Decision --> |Yes| Discard["Delete pending score"]
Decision --> |No| Finalize["Finalize after window"]
Finalize --> UpdateReputation["Write finalized ReputationData"]
UpdateReputation --> Maturity["Set anchor and maturedAt"]
```

**Diagram sources**
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L326-L431)

**Section sources**
- [SigvaraReputation.sol:1-671](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L1-L671)

### SigvaraOracleBond
SigvaraOracleBond manages oracle operator performance bonds:
- Operators deposit bonds, get admitted by governance, and can exit via unbonding cooldown.
- Slashes reduce bond balances and may demote active operators below the required threshold.
- Provides `isActiveOperator` which checks both status and current bond against the required amount.

Access control:
- `SLASHER_ROLE` allows slashing.
- `UPGRADER_ROLE` controls upgrades.
- Admin can admit/remove operators and adjust parameters.

Integration:
- Consumed by SigvaraReputation to require bonded operators when configured.

```mermaid
stateDiagram-v2
[*] --> None
None --> Bonded : "depositBond()"
Bonded --> Active : "admit()"
Active --> Exiting : "initiateUnbond()/removeOperator()"
Bonded --> Exiting : "initiateUnbond()/removeOperator()"
Exiting --> None : "withdrawBond()"
Active --> Bonded : "slash() drops below bondAmount"
```

**Diagram sources**
- [SigvaraOracleBond.sol:141-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraOracleBond.sol#L141-L261)

**Section sources**
- [SigvaraOracleBond.sol:1-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraOracleBond.sol#L1-L327)

## Dependency Analysis
The dependency graph reflects a clear hierarchy:
- Identity has no protocol dependencies beyond OpenZeppelin primitives and a minimal view of staking.
- Staking depends on Identity and Reputation.
- Reputation depends on Identity and optionally OracleBond.
- OracleBond is standalone.

```mermaid
graph LR
Identity["SigvaraIdentity"] --> Staking["SigvaraStaking"]
Staking --> Reputation["SigvaraReputation"]
Reputation --> Identity
Reputation --> OracleBond["SigvaraOracleBond"]
```

**Diagram sources**
- [SigvaraIdentity.sol:1-618](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L1-L618)
- [SigvaraStaking.sol:1-666](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L1-L666)
- [SigvaraReputation.sol:1-671](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L1-L671)
- [SigvaraOracleBond.sol:1-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraOracleBond.sol#L1-L327)

**Section sources**
- [SigvaraIdentity.sol:1-618](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L1-L618)
- [SigvaraStaking.sol:1-666](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L1-L666)
- [SigvaraReputation.sol:1-671](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L1-L671)
- [SigvaraOracleBond.sol:1-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraOracleBond.sol#L1-L327)

## Performance Considerations
- Storage layout discipline: all contracts append new state variables after existing ones to keep base slots stable across upgrades. This avoids costly reindexing and corruption risks.
- Gas optimizations:
  - Constant-time removal from operator lists using recorded indices and swap-and-pop.
  - Pull-based payouts for slash proceeds to avoid recipient revert failures.
  - Reading total score in memory and emitting totals from memory to reduce storage reads.
  - Using `SafeERC20` and measuring balance deltas to safely support fee-on-transfer tokens without over-crediting.
- View functions minimize writes and use efficient paging for large operator lists.
## Troubleshooting Guide
Common issues and mitigations:
- Upgrade ordering: upgrading Reputation before Identity can cause read failures if newer code calls functions not present in older Identity versions. The upgrade script checks for required function signatures and reverts if dependencies are missing.
- Role separation: deploying with deployer holding multiple roles (oracle, committee, admin) is warned and blocked on mainnet to prevent single-key attacks.
- Stake view wiring: Identity must have `stakeView` set to SigvaraStaking before allowing agents to return to Active; otherwise activation attempts revert with `StakeViewNotSet`.
- Unbonding and challenge periods: parameters have minimum bounds enforced to prevent trivially short windows that undermine dispute rights.

Operational steps:
- Use `script/Upgrade.s.sol` to simulate and broadcast upgrades with dependency checks.
- Ensure `deployments/<chainId>.json` contains correct proxy addresses.
- Run slot-pinning and upgrade tests (`test/Upgrade.t.sol`) before broadcasting.

**Section sources**
- [Upgrade.s.sol:97-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Upgrade.s.sol#L97-L130)
- [Deploy.s.sol:151-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Deploy.s.sol#L151-L169)
- [Upgrade.t.sol:98-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/Upgrade.t.sol#L98-L200)

## Conclusion
Sigvara’s contract architecture separates concerns cleanly:
- Identity anchors agents and operators.
- Staking enforces economic security through bonds and slashing.
- Reputation captures off-chain verified trust with optimistic governance and maturity.
- OracleBond secures operator integrity independently.

The UUPS proxy pattern enables safe upgrades guarded by `UPGRADER_ROLE`, with careful storage layout and dependency checks ensuring continuity and security. The modular design supports future evolution while maintaining strong access control and slashing incentives.
## Appendices

### Deployment Strategy
- The deploy script constructs ERC1967 proxies for each implementation and initializes them in order:
  1. Token (existing or testnet).
  2. Identity proxy initialized with admin and placeholder staking core.
  3. Reputation proxy initialized with admin, oracle, staking core, committee, and challenge window; then wired to Identity.
  4. Staking proxy initialized with token, Identity, Reputation, minimum stake, challenge period, and unbonding period.
  5. Cross-role wiring: grant STAKING_CORE_ROLE to Staking on Identity and Reputation; grant ORACLE_ROLE and SLASHING_COMMITTEE_ROLE on Reputation; grant SLASHING_COMMITTEE_ROLE on Staking.
- Addresses are written to `deployments/<chainId>.json`.

**Section sources**
- [Deploy.s.sol:62-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Deploy.s.sol#L62-L149)

### Initialization Procedures
- Each contract uses `initializer` and `reinitializer` versioning to support multi-step setup:
  - Identity: `initialize` then `initializeV2` to wire stake view.
  - Reputation: `initialize`, `initializeV2` for slashing committee and window, `initializeV3` to wire Identity, `initializeV4` to set maturity rate.
  - Staking: `initialize` then optional `initializeV2` to set unbonding period for pre-upgrade deployments.
  - OracleBond: `initialize` sets admin, slasher, token, bond amount, unbonding period, and slash beneficiary.

**Section sources**
- [SigvaraIdentity.sol:175-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L175-L205)
- [SigvaraReputation.sol:251-311](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L251-L311)
- [SigvaraStaking.sol:203-244](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L203-L244)
- [SigvaraOracleBond.sol:108-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraOracleBond.sol#L108-L130)

### Migration Considerations for Upgrades
- Always run slot-pinning tests to ensure storage layout compatibility.
- Use `script/Upgrade.s.sol` to deploy a fresh implementation and call `upgradeToAndCall` atomically with any necessary initializer calldata.
- The script verifies dependency readiness (e.g., Identity exposes required functions before upgrading Reputation).
- After upgrade, record live implementations using provided tooling to keep artifacts consistent.

**Section sources**
- [Upgrade.s.sol:1-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Upgrade.s.sol#L1-L59)
- [Upgrade.s.sol:110-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Upgrade.s.sol#L110-L130)
- [Upgrade.t.sol:98-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/Upgrade.t.sol#L98-L200)
