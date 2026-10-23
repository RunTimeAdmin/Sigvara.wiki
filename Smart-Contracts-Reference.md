# Smart Contracts Reference

<cite>
**Referenced Files in This Document**
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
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
This document is a comprehensive reference for Sigvara’s Solidity contracts: the identity registry, staking and slashing engine, reputation store, and oracle operator bond registry. It explains the contract hierarchy, upgradeable proxy pattern, access control, public interfaces, state transitions, events, error codes, gas optimizations, usage flows, security considerations, and upgrade/migration procedures.

The system anchors AI agent identities on-chain, enforces slashable bonds, stores computed reputation scores, and optionally gates oracle operators behind a performance bond. All contracts are upgradeable via UUPS proxies and use OpenZeppelin AccessControl roles to separate governance, upgrades, and protocol operations.

## Project Structure
The core protocol lives under `src/`:
- `SigvaraIdentity.sol` — DID registration, Ed25519 key storage, operator transfer, status management, and stake-view wiring.
- `SigvaraStaking.sol` — ERC-20 bond deposits, unbonding, slashing lifecycle, and reputation zeroing.
- `SigvaraReputation.sol` — Oracle-proposed 6-factor score store with challenge windows, maturity, and evidence roots.
- `SigvaraOracleBond.sol` — Operator admission, partial slashing, and unbonding for the oracle operator set.

```mermaid
graph TB
ID["SigvaraIdentity<br/>Agent registry"] --> ST["SigvaraStaking<br/>Bonds + slashing"]
ST --> REP["SigvaraReputation<br/>Score store"]
ORB["SigvaraOracleBond<br/>Operator bond"] --> REP
REP --> CONSUMERS["On-chain consumers"]
```

**Diagram sources**
- [SigvaraIdentity.sol:30-138](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L140)
- [SigvaraStaking.sol:44-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L45-L167)
- [SigvaraReputation.sol:79-212](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L76-L233)
- [SigvaraOracleBond.sol:34-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L46-L118)

**Section sources**
- [README.md:108-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L141-L155)

## Core Components
- **SigvaraIdentity**: Base registry that computes deterministic DIDs, stores Ed25519 keys, manages operator ownership, and gates status transitions against collateral via a stake view.
- **SigvaraStaking**: Manages SVR token bonds per agent, enforces minimum stake, unbonding, and committee-driven slashing with dispute resolution.
- **SigvaraReputation**: Stores oracle-proposed 6-factor scores, exposes matured spendable scores, and supports evidence verification.
- **SigvaraOracleBond**: Tracks bonded oracle operators, admits/removes them, and slashes their performance bonds.

Key design principles across all contracts:
- Upgradeable via UUPS with an `UPGRADER_ROLE`.
- Role-based access control using OpenZeppelin `AccessControlUpgradeable`.
- Append-only storage layout changes to preserve live proxy state.
- Fail-closed initialization where unset dependencies block unsafe behavior.

**Section sources**
- [SigvaraIdentity.sol:30-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L161)
- [SigvaraStaking.sol:44-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L45-L196)
- [SigvaraReputation.sol:79-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L76-L260)
- [SigvaraOracleBond.sol:34-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L46-L145)

## Architecture Overview
The architecture layers ERC-8004 identity with Sigvara’s trust layer:
- Identity is anchored by `SigvaraIdentity`, which also binds operator control and agent status.
- Staking backs agents with SVR and enables slashing; it coordinates with identity and reputation.
- Reputation stores computed scores from oracles and exposes threshold checks.
- Oracle bond ensures only admitted, bonded operators can propose scores when configured.

```mermaid
sequenceDiagram
participant Op as "Operator"
participant ID as "SigvaraIdentity"
participant ST as "SigvaraStaking"
participant REP as "SigvaraReputation"
participant ORB as "SigvaraOracleBond"
Op->>ID : registerAgent(agentAddress, ed25519PubKey, signature)
ID-->>Op : AgentRegistered(didHash, operator, agentAddress, pubKey)
Op->>ST : depositStake(didHash, amount)
ST->>ID : updateStatus(didHash, Active)
Note over ST,ID : Agent becomes Active once minimumStake is met
ORB->>REP : (optional) admit operator if operatorBond is set
REP-->>ORB : isActiveOperator check
REP->>REP : proposeReputation(didHash, data, evidenceRoot)
REP-->>REP : finalizeReputation(didHash) after challenge window
```

**Diagram sources**
- [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L295-L321)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L298-L341)
- [SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L448)
- [SigvaraOracleBond.sol:207-215](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L323-L331)

## Detailed Component Analysis

### SigvaraIdentity
Base registry for agent identities and operator control.

#### Key responsibilities
- Deterministic DID derivation and registration with signed proof of agent control.
- Ed25519 public key storage and rotation.
- Status transitions: PendingBond → Active ↔ Suspended → Slashed.
- Two-step operator transfer with collateral checks.
- Stake view integration to gate activation and transfers.

#### Public interface summary
- `registrationDigest(agentAddress, operator, ed25519PubKey)` returns digest bytes32.
- `verifyRegistration(agentAddress, operator, ed25519PubKey, signature)` returns bool.
- `registerAgent(agentAddress, ed25519PubKey, signature)` returns didHash.
- `rotatePublicKey(didHash, newEd25519PubKey)`.
- `updateStatus(didHash, newStatus)`.
- `offerOperatorTransfer(didHash, newOperator)`.
- `cancelOperatorTransfer(didHash)`.
- `acceptOperatorTransfer(didHash)`.
- `setStakeView(stakeView_)`.
- `clearSlashSuspension(didHash)`.
- View functions: `computeDidHash`, `getIdentity`, `isActive`, `getOperatorAgents`, `operatorAgentCount`, `getOperatorAgentsPaged`.

#### State machine
```mermaid
stateDiagram-v2
[*] --> PendingBond : registerAgent()
PendingBond --> Active : depositStake() reaches minimumStake
Active --> Suspended : operator.updateStatus() or StakingCore.initiateSlash()
Suspended --> Active : operator.updateStatus() or resolveDispute(false) or cancelSlash()/expireDispute()
Active --> Slashed : StakingCore.executeSlash()
Suspended --> Slashed : StakingCore.executeSlash()
Slashed --> [*] : terminal
```

**Diagram sources**
- [SigvaraIdentity.sol:54-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L56-L64)
- [SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L344-L397)
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L488)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)

#### Events
- `AgentRegistered(didHash, operator, agentAddress, ed25519PubKey)`
- `StakeViewSet(stakeView)`
- `OperatorTransferOffered(didHash, from, to)`
- `OperatorTransferCancelled(didHash, by)`
- `OperatorTransferred(didHash, from, to)`
- `AgentStatusUpdated(didHash, newStatus)`
- `PublicKeyRotated(didHash, newEd25519PubKey)`

#### Errors
- `AlreadyRegistered`, `NotRegistered`, `NotOperator`, `ZeroPubKey`, `ZeroAgentAddress`, `SlashedAgentImmutable`, `SlashSuspensionLocked`, `StakeViewNotSet`, `InsufficientCollateral`, `NoTransferOffered`, `NotOfferedOperator`, `TransferWhileSlashPending`, `SameOperator`, `CannotReturnToPendingBond`, `BadRegistrationSignature`.

#### Gas and storage notes
- Appended storage fields preserve proxy layout.
- Constant-time removal from operator index via swap-and-pop with recorded positions.
- Paged operator listing avoids unbounded reads for callers.

**Section sources**
- [SigvaraIdentity.sol:30-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L161)
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L240-L321)
- [SigvaraIdentity.sol:316-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L328-L468)
- [SigvaraIdentity.sol:458-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L470-L535)
- [SigvaraIdentity.sol:543-597](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L560-L615)

### SigvaraStaking
Manages agent bonds and slashing.

#### Key responsibilities
- Deposit and track SVR token stakes per agent.
- Enforce minimum stake and unbonding period.
- Initiate slash proposals, handle disputes, execute slashes, and distribute proceeds.
- Zero reputation upon slash.

#### Public interface summary
- `depositStake(didHash, amount)`.
- `initiateWithdrawal(didHash, amount)`.
- `claimWithdrawal(didHash)`.
- `initiateSlash(didHash, victim, evidenceHash)`.
- `disputeSlash(didHash)`.
- `resolveDispute(didHash, uphold)`.
- `expireDispute(didHash)`.
- `cancelSlash(didHash)`.
- `executeSlash(didHash)`.
- `claimSlashProceeds()` returns amount.
- Admin: `setMinimumStake`, `setChallengePeriod`, `setUnbondingPeriod`.
- Views: `getStake`, `hasMinimumStake`, `getPendingWithdrawal`, `getSlashProposal`.

#### Slash lifecycle flow
```mermaid
flowchart TD
Start(["Initiate Slash"]) --> CheckRoles["Check SLASHING_COMMITTEE_ROLE"]
CheckRoles --> ValidateVictim{"Victim != Reporter?"}
ValidateVictim --> |No| RevertVictim["Revert VictimIsReporter"]
ValidateVictim --> |Yes| CheckStake{"Total stake > 0?"}
CheckStake --> |No| RevertNoStake["Revert NoStake"]
CheckStake --> WriteProposal["Write SlashProposal(Pending)"]
WriteProposal --> SuspendAgent["Update Identity to Suspended"]
SuspendAgent --> EmitInitiated["Emit SlashInitiated"]
EmitInitiated --> DisputePath{"Disputed within window?"}
DisputePath --> |Yes| Dispute["State=Disputed"]
Dispute --> Resolve["Committee resolves: uphold or drop"]
Resolve --> Uphold["Settle Slash"]
Resolve --> Drop["Drop Proposal"]
DisputePath --> |No| Execute["Anyone executes after window"]
Execute --> Settle["Settle Slash"]
Settle --> Burn["Burn 50%"]
Settle --> PayVictim["Credit 25% to victim"]
Settle --> PayReporter["Credit 25% to reporter"]
Settle --> MarkSlashed["Mark Identity Slashed"]
Settle --> ZeroRep["Zero Reputation"]
```

**Diagram sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L488)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L500-L566)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)

#### Events
- `StakeDeposited`, `WithdrawalInitiated`, `WithdrawalClaimed`
- `SlashInitiated`, `SlashDisputed`, `SlashExecuted`, `SlashCancelled`
- `SlashProceedsClaimed`
- `MinimumStakeUpdated`, `ChallengePeriodUpdated`, `UnbondingPeriodUpdated`

#### Errors
- `InsufficientStake`, `NoStake`, `AgentNotActive`, `SlashAlreadyPending`, `NoActivePendingSlash`, `ChallengePeriodActive`, `ChallengePeriodExpired`, `NotOperator`, `ZeroAddress`, `NoWithdrawalPending`, `WithdrawalAlreadyPending`, `UnbondingPeriodActive`, `VictimIsReporter`, `PeriodTooShort`, `SlashNotDisputed`, `DisputeResolutionActive`, `NothingClaimable`.

#### Security and economic notes
- Fee-on-transfer tokens are handled safely by measuring actual received amounts.
- Rebasing tokens are unsupported due to fixed accounting.
- Unbonding queue remains slashable until claimed.
- Minimum challenge/unbonding periods enforced by admin setters.

**Section sources**
- [SigvaraStaking.sol:44-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L45-L196)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L298-L341)
- [SigvaraStaking.sol:318-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L354-L429)
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L698)
- [SigvaraStaking.sol:608-664](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L715-L797)

### SigvaraReputation
Stores oracle-proposed 6-factor reputation scores and exposes matured spendable values.

#### Key responsibilities
- Accept oracle proposals with factor caps and evidence roots.
- Challenge window with committee rejection.
- Finalize scores and compute matured spendable totals.
- Verify Merkle evidence leaves.
- Optional operator bond gating via `SigvaraOracleBond`.

#### Public interface summary
- `proposeReputation(didHash, data, evidenceRoot)`.
- `proposeIfEmpty(didHash, data, evidenceRoot)`.
- `finalizeReputation(didHash)`.
- `rejectReputation(didHash)`.
- `zeroReputation(didHash)` (STAKING_CORE_ROLE).
- Admin: `initializeV2`, `initializeV3`, `initializeV4`, `setOperatorBond`, `setMaturityRate`, `setChallengeWindow`.
- Views: `getReputation`, `getPendingScore`, `getTotalScore`, `verifyEvidence`, `getEarnedScore`, `meetsThreshold`.

#### Score model
- Six capped factors summing to 100: fee, success, age, external, community, propagation.
- Matured score climbs toward earned score at a configurable rate per day.
- Handover restarts maturity to prevent immediate spending of purchased identities.

#### Events
- `ScoreProposed`, `ReputationUpdated`, `ScoreRejected`, `ReputationZeroed`
- `ChallengeWindowUpdated`, `IdentityRegistrySet`, `MaturityRateUpdated`, `OperatorBondSet`

#### Errors
- `ScoreOutOfRange`, `NoScorePending`, `ScoreAlreadyPending`, `ChallengeWindowActive`, `ChallengeWindowExpired`, `IdentityRegistryNotSet`, `StakeViewNotSet`, `AgentNotRegistered`, `AgentSlashed`, `AgentNotBonded`, `MaturityRateZero`, `OracleNotBonded`.

#### Evidence verification
- `verifyEvidence(didHash, leaf, proof)` uses MerkleProof against stored root.

**Section sources**
- [SigvaraReputation.sol:79-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L76-L260)
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L504)
- [SigvaraReputation.sol:440-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L513-L557)
- [SigvaraReputation.sol:482-559](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L566-L672)
- [SigvaraReputation.sol:565-669](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L678-L806)

### SigvaraOracleBond
Performance-bond registry for oracle operators.

#### Key responsibilities
- Deposit/top-up operator bonds.
- Admit/remove operators.
- Partial slashing with demotion below bondAmount.
- Unbonding cooldown before withdrawal.

#### Public interface summary
- `depositBond(amount)`.
- `initiateUnbond()`.
- `withdrawBond()`.
- `admit(operator)`.
- `removeOperator(operator)`.
- `slash(operator, amount)`.
- Admin: `setBondAmount`, `setUnbondingPeriod`, `setSlashBeneficiary`.
- Views: `isActiveOperator`, `bondOf`.

#### Operator lifecycle
```mermaid
stateDiagram-v2
[*] --> Bonded : depositBond() >= bondAmount
Bonded --> Active : admit()
Active --> Exiting : initiateUnbond() or removeOperator()
Bonded --> Exiting : initiateUnbond() or removeOperator()
Exiting --> None : withdrawBond() after cooldown
Active --> Bonded : slash() drops below bondAmount
Bonded --> None : slash() reduces bond to 0
```

**Diagram sources**
- [SigvaraOracleBond.sol:54-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L77-L83)
- [SigvaraOracleBond.sol:141-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L210-L271)
- [SigvaraOracleBond.sol:207-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L323-L378)

#### Events
- `BondDeposited`, `OperatorAdmitted`, `OperatorSlashed`, `UnbondInitiated`, `BondWithdrawn`, `OperatorRemoved`
- `BondAmountUpdated`, `UnbondingPeriodUpdated`, `SlashBeneficiaryUpdated`

#### Errors
- `ZeroAddress`, `ZeroAmount`, `WrongStatus`, `InsufficientBond`, `SlashExceedsBond`, `UnbondingActive`, `NoBond`.

**Section sources**
- [SigvaraOracleBond.sol:34-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L46-L145)
- [SigvaraOracleBond.sol:141-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L210-L271)
- [SigvaraOracleBond.sol:207-296](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L323-L419)
- [SigvaraOracleBond.sol:312-325](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L435-L494)

## Dependency Analysis
Contract-level dependencies:
- `SigvaraStaking` imports `SigvaraIdentity` and uses a narrow interface to `SigvaraReputation` (`IReputationZero`).
- `SigvaraReputation` imports `SigvaraIdentity` and uses a narrow interface to `SigvaraOracleBond` (`IOperatorSet`).
- `SigvaraIdentity` declares a narrow interface `IStakeView` to avoid circular imports while checking collateral.

```mermaid
graph LR
ST["SigvaraStaking"] --> ID["SigvaraIdentity"]
ST -.-> REP["SigvaraReputation (interface IReputationZero)"]
REP --> ID
REP -.-> ORB["SigvaraOracleBond (interface IOperatorSet)"]
```

**Diagram sources**
- [SigvaraStaking.sol:11-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L29)
- [SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraIdentity.sol:16-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)

**Section sources**
- [SigvaraStaking.sol:11-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L29)
- [SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraIdentity.sol:16-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)

## Performance Considerations
- **Fee-on-transfer safety**: Both staking and oracle bond measure actual received amounts rather than trusting caller-supplied amounts.
- **Storage layout stability**: New variables are appended to preserve live proxy state without renumbering mappings.
- **Constant-time operator index removal**: Swap-and-pop with recorded positions avoids linear scans on hot paths.
- **Paged queries**: Operator agent lists support pagination to avoid unbounded reads.
- **Fail-closed initialization**: Missing stake view or identity registry blocks unsafe transitions.
- **Min period guards**: Challenge and unbonding periods have lower bounds to prevent liveness attacks.
## Troubleshooting Guide
Common issues and resolutions:
- **Registration fails with signature error**: Ensure the agent address signs the unprefixed `registrationDigest`; wallets apply EIP-191 prefix automatically.
- **Activation fails with insufficient collateral**: Confirm the agent holds at least `minimumStake` and that `stakeView` is set on identity.
- **Slash proposal reverts**: Check that the victim is not the reporter, total stake is non-zero, and no active slash exists.
- **Dispute cannot be filed**: Ensure the challenge window has not expired and the caller is the operator.
- **Finalization fails**: Ensure the challenge window elapsed and a pending score exists.
- **Operator cannot propose scores**: If `operatorBond` is set, the caller must be an admitted, bonded operator in `SigvaraOracleBond`.

**Section sources**
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L240-L321)
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L488)
- [SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L448)
- [SigvaraOracleBond.sol:207-215](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L323-L331)

## Conclusion
Sigvara’s contracts form a cohesive trust layer over ERC-8004 identity: deterministic DID anchoring, slashable bonds, computed reputation with maturity, and optional operator bonding. The design emphasizes safe upgrades, role separation, fail-closed configuration, and robust economic incentives. Consumers should rely on `getTotalScore` and `meetsThreshold` for decisions, and integrate identity checks alongside reputation thresholds.
## Appendices

### Usage Examples

#### Agent Registration and Activation
1. Compute `registrationDigest(agentAddress, operator, ed25519PubKey)`.
2. Have the agent address sign the digest.
3. Call `registerAgent(agentAddress, ed25519PubKey, signature)` on `SigvaraIdentity`.
4. Approve and call `depositStake(didHash, amount)` on `SigvaraStaking`.
5. On first deposit reaching `minimumStake`, the agent becomes Active.

**Section sources**
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L240-L321)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L298-L341)

#### Stake Management
- Deposit: `depositStake(didHash, amount)`.
- Queue withdrawal: `initiateWithdrawal(didHash, amount)`.
- Claim withdrawal: `claimWithdrawal(didHash)` after unbonding period.
- Query stake: `getStake(didHash)` and `hasMinimumStake(didHash)`.

**Section sources**
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L298-L341)
- [SigvaraStaking.sol:318-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L354-L429)
- [SigvaraStaking.sol:643-654](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L764-L775)

#### Reputation Queries
- Get earned score: `getEarnedScore(didHash)`.
- Get matured score: `getTotalScore(didHash)`.
- Threshold check: `meetsThreshold(didHash, threshold)`.
- Evidence verification: `verifyEvidence(didHash, leaf, proof)`.

**Section sources**
- [SigvaraReputation.sol:583-663](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L788)

### Security Considerations
- **Token assumptions**: Only exact-transfer ERC-20 tokens are fully supported; rebasing tokens are explicitly unsupported.
- **Role separation**: Governance timelock targets mainnet; testnet currently uses single EOAs.
- **Upgrade safety**: UUPS upgrades gated by `UPGRADER_ROLE`; initialize methods enforce fail-closed wiring.
- **Slash integrity**: Total stake (active + queued) is checked to prevent evasion via unbonding.
- **Reputation gating**: Scores require a bonded agent and valid identity; handover restarts maturity.

**Section sources**
- [SigvaraStaking.sol:102-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L104-L119)
- [SigvaraStaking.sol:415-419](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L451-L455)
- [SigvaraReputation.sol:49-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L41-L75)
- [README.md:559-577](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L641-L667)

### Upgrade Procedures and Migration Strategies
- Use UUPS proxies; implementation addresses are stable while code upgrades.
- Deploy new implementation and call `upgradeToAndCall` with versioned initializers:
  - `initializeV2` for setting stake view or unbonding periods.
  - `initializeV3` for wiring identity registry in reputation.
  - `initializeV4` for setting maturity rate.
- Keep storage layout append-only to preserve live state.
- Record implementations off-chain and verify against chain state.

**Section sources**
- [SigvaraIdentity.sol:197-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L208-L216)
- [SigvaraStaking.sol:237-244](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L271-L280)
- [SigvaraReputation.sol:280-311](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L326-L363)
- [SigvaraReputation.sol:482-490](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L566-L577)
- [README.md:41-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L65-L74)
