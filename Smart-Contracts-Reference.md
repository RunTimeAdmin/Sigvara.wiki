# Smart Contracts Reference

<cite>
**Referenced Files in This Document**
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [SigvaraReader.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol)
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
This document is a comprehensive reference for Sigvara’s Solidity contracts: the identity registry, staking and slashing engine, reputation store, and oracle operator bond registry. It explains the contract hierarchy, upgradeable proxy pattern, access control, public interfaces, state transitions, events, error codes, gas optimizations, usage flows, security considerations, and upgrade/migration procedures.

The system anchors AI agent identities on-chain, enforces slashable bonds, stores computed reputation scores, and optionally gates oracle operators behind a performance bond. The registries are upgradeable via UUPS proxies and use OpenZeppelin AccessControl roles to separate governance, upgrades, and protocol operations.

This page describes the contracts on `main`, which Arc testnet runs: identity and reputation as of `8f5e34a`, staking and the oracle bond as of `f3e69fe`. Since 26 October 2026 the guardian pause, the admin ruling and veto on slashes, the lapse of an unexecuted proposal, the re-file cooldown, the period ceilings, the operator signer registry, the stored proposer and fixed review window on scores, the reporter check at slash execution, the fixed claim time for a queued withdrawal and the refusal of rejected evidence are live there. The staking proxy took the bound on upholding a dispute on 28 October and the split that pays the committee nothing on 2 November, the oracle bond proxy took the exit time fixed at unbonding on 2 November and the binding of a signer key to the operator that named it on 3 November, and the reputation proxy took the time kept toward the next maturity point on 4 November (`f35cbc6`). On 5 November the reputation proxy took a score's age counted from its proposal, and the oracle bond proxy took `releaseSigner`, so a named signer can step down (`dcad617`, tag `arc-testnet-2026-11-05`). On 10 November the reputation proxy took `discardStrandedScore` and the oracle bond proxy the refusal of an empty bond deposit (`44ff8e8`). On 15 November the reputation proxy took a finalize that leaves its proposal's fields for the next proposal to overwrite (`a101f07`), and on 16 November identity took `standingOf`, which reputation now reads, with proofs checked from calldata (`949cc17`, tag `arc-testnet-2026-11-16`). On 24 November, once the slash drill had ended, the staking proxy took the rest of main (`4e8c56b`, tag `arc-testnet-2026-11-24`): the 10 day ceiling on the challenge period, `VictimIsAdmin`, `ZeroWithdrawal`, the bound on slash evidence (`MAX_EVIDENCE_BYTES`), `slashState` and its reads through `standingOf`. On 7 December the identity and reputation proxies took `8f5e34a` (tag `arc-testnet-2026-12-07`), where a duplicate registration is refused before its signature is checked and a zero score skips the maturity reads. On 12 December staking and the oracle bond were redeployed on USDC from `f3e69fe` (tag `arc-testnet-2026-12-12`), since a contract's token is fixed when it is initialized, and the SVR ones were retired. Identity's and reputation's role administrators were written by the September initialisation, so the timelocked role grants of the shared bases below do not apply to them, and on the new staking and bond contracts the deployer's key, not a timelock, holds `UPGRADER_ROLE`.

## Project Structure
The core protocol lives under `src/`:
- `SigvaraIdentity.sol` — DID registration, Ed25519 key storage, operator transfer, status management, and stake-view wiring.
- `SigvaraStaking.sol` — ERC-20 bond deposits, unbonding, slashing lifecycle, and reputation zeroing.
- `SigvaraReputation.sol` — Oracle-proposed 6-factor score store with challenge windows, maturity, and evidence roots.
- `SigvaraOracleBond.sol` — Operator admission, partial slashing, and unbonding for the oracle operator set.
- `TimelockedGrants.sol` and `InflowGuard.sol`: two small abstract bases that the four registries inherit. Neither is deployed on its own.
- `SigvaraReader.sol`: a stateless, non-upgradeable read helper for contracts that check an agent's standing. It is not a registry, holds nothing, and is not read by the protocol. It is deployed on Arc testnet at `0xE7FA0d55f5792E9E552419aFA374dE2FB2Eef0A1` (block 76939584, tag `arc-testnet-2026-12-12`) and reads the slash state with staking's `slashState`. The two readers before it, `0x99B15D0a2cdaf8610D3fBa6C7c0ed2D48b34fa17` and `0x2921b4eE879CdF5793FA273BbDc4E7dF01ABcef8`, still answer, but each reads the bond and slash state from the retired SVR staking contract, whose address it fixed when it was deployed, and the status and score from the live identity and reputation registries ([src/SigvaraReader.sol:46-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol#L46-L59)), so an agent that has not bonded again in USDC can still read as trusted there. `isTrusted` has a three-argument form, `isTrusted(agent, minScore, minBond)`, for a bond floor the caller chooses ([src/SigvaraReader.sol:82-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol#L82-L85)).
- `SigvaraValidator.sol`: answers ERC-8004 validation requests with the linked Sigvara agent's spendable score, and refuses any answer that `SigvaraReputation` does not hold in the block it is given. It is not upgradeable and has no roles: the publisher's address owns it, and ownership moves in two steps and cannot be renounced. It is deployed on Arc testnet at `0x66A2F051C32CD897082840fe3bae59Df3833c263` (block 74645550, tag `arc-testnet-2026-11-29`) ([src/SigvaraValidator.sol:9-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraValidator.sol#L9-L41)).

```mermaid
graph TB
ID["SigvaraIdentity<br/>Agent registry"] --> ST["SigvaraStaking<br/>Bonds + slashing"]
ST --> REP["SigvaraReputation<br/>Score store"]
ORB["SigvaraOracleBond<br/>Operator bond"] --> REP
REP --> CONSUMERS["On-chain consumers"]
```

**Diagram sources**
- [SigvaraIdentity.sol:32-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L142)
- [SigvaraStaking.sol:46-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L46-L183)
- [SigvaraReputation.sol:78-236](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L78-L236)
- [SigvaraOracleBond.sol:48-144](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L48-L144)

**Section sources**
- [overview.md:144-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L144-L158)
- [src/SigvaraValidator.sol:9-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraValidator.sol#L9-L41)

## Core Components
- **SigvaraIdentity**: Base registry that computes deterministic DIDs, stores Ed25519 keys, manages operator ownership, and gates status transitions against collateral via a stake view.
- **SigvaraStaking**: Manages each agent's stake in the stake token (USDC on Arc mainnet, and on Arc testnet since 12 December 2026), enforces minimum stake, unbonding, and committee-filed slashing with admin-ruled dispute resolution.
- **SigvaraReputation**: Stores oracle-proposed 6-factor scores, exposes matured spendable scores, and supports evidence verification.
- **SigvaraOracleBond**: Tracks bonded oracle operators, admits/removes them, slashes their performance bonds, and lets an operator name a signer.

Key design principles across all contracts:
- Upgradeable via UUPS with an `UPGRADER_ROLE`, which administers itself so the admin cannot grant it.
- Role-based access control using OpenZeppelin `AccessControlUpgradeable`, through `TimelockedGrants` in the four registries.
- Append-only storage layout changes to preserve live proxy state.
- Fail-closed initialization where unset dependencies block unsafe behavior.
- Floors and ceilings on the periods, the window and the maturity rate, held in the initializers as well as the setters.
- A guardian pause on new inflows (`InflowGuard`) that never covers exits, rulings or slash execution.
- An authorisation matrix, `docs/authorisation-matrix.md`, that lists every state-changing function with its caller, pause guard, requirements and effect. CI (`scripts/check-authz.mjs`) fails when a caller or guard column no longer matches the modifiers.

**Section sources**
- [SigvaraIdentity.sol:32-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L163)
- [SigvaraStaking.sol:46-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L46-L223)
- [SigvaraReputation.sol:78-266](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L78-L266)
- [SigvaraOracleBond.sol:48-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L48-L175)

## Architecture Overview
The architecture layers ERC-8004 identity with Sigvara’s trust layer:
- Identity is anchored by `SigvaraIdentity`, which also binds operator control and agent status.
- Staking backs agents with the stake token (USDC on Arc mainnet) and enables slashing; it coordinates with identity and reputation.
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
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [SigvaraOracleBond.sol:384-392](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L384-L392)

## Detailed Component Analysis

### Shared Bases: TimelockedGrants and InflowGuard
Identity, staking, reputation and the operator bond registry all inherit these two abstract contracts.

#### TimelockedGrants
- Each registry makes `UPGRADER_ROLE` its own role admin, and administers the roles that can move bonded funds or change an agent's standing with it: `SLASHING_COMMITTEE_ROLE` (staking, reputation), `STAKING_CORE_ROLE` (identity, reputation) and `SLASHER_ROLE` (bond registry). Granting one therefore takes the timelock's delay.
- It overrides `revokeRole` so that `DEFAULT_ADMIN_ROLE` can revoke at once any role the upgrader administers, except `UPGRADER_ROLE`. `ORACLE_ROLE` and `GUARDIAN_ROLE` stay with the admin.
- It adds no storage.

#### InflowGuard
- `pauseInflows()` is callable only by `GUARDIAN_ROLE`. It closes the entries marked `whenInflowsOpen` for `PAUSE_DURATION` (3 days): `registerAgent`, `depositStake`, `proposeReputation`, `proposeIfEmpty` and `depositBond`. Nothing else is covered.
- The next pause cannot start until `PAUSE_COOLDOWN` (1 day) after the last one would have ended, counted from its start even if it was lifted early.
- `resumeInflows()` lifts a pause early and is callable by the guardian or the admin. Views: `inflowsPaused()`, `inflowsPausedUntil()`, `lastInflowPauseAt()`.
- Events: `InflowsPaused`, `InflowsResumed`. Errors: `InflowsPausedUntil`, `InflowsNotPaused`, `InflowsAlreadyPaused`, `PauseCooldownActive`.
- State lives in an ERC-7201 namespaced slot, so adding it to a live proxy shifts no existing variable.

**Section sources**
- [TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)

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
- `registerAgent(agentAddress, ed25519PubKey, signature)` returns didHash. Closed while a guardian pause is running.
- `rotatePublicKey(didHash, newEd25519PubKey)`.
- `updateStatus(didHash, newStatus)`.
- `offerOperatorTransfer(didHash, newOperator)`.
- `cancelOperatorTransfer(didHash)`.
- `acceptOperatorTransfer(didHash)`.
- `setStakeView(stakeView_)`, callable only by `UPGRADER_ROLE` (the timelock), because what it points at decides who counts as bonded. Resolve every Pending or Disputed slash proposal before calling it, or before revoking `STAKING_CORE_ROLE` from staking, since every drop and every executed slash calls back into the registry with that role.
- `clearSlashSuspension(didHash)`.
- View functions: `computeDidHash`, `getIdentity`, `standingOf` (operator, status and `registeredAt` alone, which reputation and staking read), `isActive`, `getOperatorAgents`, `operatorAgentCount`, `getOperatorAgentsPaged`.

#### State machine
```mermaid
stateDiagram-v2
[*] --> PendingBond : registerAgent()
PendingBond --> Active : depositStake() reaches minimumStake
Active --> Suspended : operator.updateStatus() or StakingCore.initiateSlash()
Suspended --> Active : operator.updateStatus() or resolveDispute(false) or cancelSlash()/vetoSlash()/expireDispute()/expireSlash()
Active --> Slashed : StakingCore.executeSlash()
Suspended --> Slashed : StakingCore.executeSlash()
Slashed --> [*] : terminal
```

**Diagram sources**
- [SigvaraIdentity.sol:56-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L56-L64)
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)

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
- [SigvaraIdentity.sol:32-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L163)
- [SigvaraIdentity.sol:242-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L323)
- [SigvaraIdentity.sol:330-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L330-L470)
- [SigvaraIdentity.sol:472-543](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L472-L543)
- [SigvaraIdentity.sol:568-641](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L568-L641)

### SigvaraStaking
Manages agent bonds and slashing.

#### Key responsibilities
- Deposit and track each agent's stake in the stake token.
- Enforce minimum stake and unbonding period.
- Initiate slash proposals, handle disputes, execute slashes, and distribute proceeds.
- Zero reputation upon slash.

#### Public interface summary
- `depositStake(didHash, amount)`. Closed while a guardian pause is running.
- `initiateWithdrawal(didHash, amount)`. Fixes the claim time when it queues; refuses an amount of zero.
- `claimWithdrawal(didHash)`. Honours the claim time fixed when the withdrawal was queued.
- `initiateSlash(didHash, victim, evidenceHash)`. Committee only; refuses a victim that holds the committee role, the filer included, or the admin role; refused for one challenge period after the last dropped proposal against the agent, refused for evidence the admin already rejected for the agent, and refused for evidence longer than `MAX_EVIDENCE_BYTES` (256 bytes) with `EvidenceTooLong`.
- `disputeSlash(didHash)`.
- `resolveDispute(didHash, uphold)`. Admin only; upholding waits for the challenge deadline and, on `main`, is refused once the dispute can be expired (`DisputeResolutionExpired`).
- `expireDispute(didHash)`. Permissionless once the dispute resolution period (14 days) has passed.
- `expireSlash(didHash)`. Permissionless once the execution period (14 days) has passed since the challenge deadline of a pending proposal.
- `cancelSlash(didHash)`. Committee only.
- `vetoSlash(didHash)`. Admin only; drops a pending or disputed proposal and records its evidence as rejected for the agent.
- `executeSlash(didHash)`. Permissionless once the challenge deadline has passed, as long as the reporter still holds the committee role. As of 5 November 2026 two keepers make this call on Arc testnet (see [Slash Keeper](Slashing-Lifecycle-and-Dispute-Resolution#slash-keeper)).
- `claimSlashProceeds()` returns amount.
- Admin: `setMinimumStake`, `setChallengePeriod`, `setUnbondingPeriod`. On `main` the two period setters keep the unbonding period longer than the challenge period (`PeriodTooShort`, `PeriodTooLong`), in effect on a proxy once it is upgraded to that implementation.
- Views: `getStake`, `hasMinimumStake`, `getPendingWithdrawal`, `getSlashProposal`, `slashState` (the latest proposal's state alone, which the reader on `main` reads), `lastDroppedAt`, `unbondingClaimableAt`, `evidenceRejected`.

#### Slash lifecycle flow
```mermaid
flowchart TD
Start(["Initiate Slash"]) --> CheckRoles["Check SLASHING_COMMITTEE_ROLE"]
CheckRoles --> ValidateVictim{"Victim not on the committee,<br/>and not an admin?"}
ValidateVictim --> |No| RevertVictim["Revert VictimIsReporter, VictimIsCommittee or VictimIsAdmin"]
ValidateVictim --> |Yes| CheckStake{"Total stake > 0?"}
CheckStake --> |No| RevertNoStake["Revert NoStake"]
CheckStake --> WriteProposal["Write SlashProposal(Pending)"]
WriteProposal --> SuspendAgent["Update Identity to Suspended"]
SuspendAgent --> EmitInitiated["Emit SlashInitiated"]
EmitInitiated --> DisputePath{"Disputed within window?"}
DisputePath --> |Yes| Dispute["State=Disputed"]
Dispute --> Resolve["Admin rules: uphold or drop"]
Resolve --> Uphold["Settle Slash"]
Resolve --> Drop["Drop Proposal"]
DisputePath --> |No| Execute["Anyone executes after window"]
Execute --> Settle["Settle Slash"]
Settle --> Burn["Burn 75%"]
Settle --> PayVictim["Credit 25% to victim"]
Settle --> MarkSlashed["Mark Identity Slashed"]
Settle --> ZeroRep["Zero Reputation"]
```

**Diagram sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)

#### Events
- `StakeDeposited`, `WithdrawalInitiated`, `WithdrawalClaimed`
- `SlashInitiated`, `SlashDisputed`, `SlashExecuted`, `SlashCancelled`, `SlashVetoed`
- `SlashProceedsClaimed`
- `MinimumStakeUpdated`, `ChallengePeriodUpdated`, `UnbondingPeriodUpdated`

#### Errors
- `InsufficientStake`, `NoStake`, `AgentNotActive`, `SlashAlreadyPending`, `NoActivePendingSlash`, `ChallengePeriodActive`, `ChallengePeriodExpired`, `NotOperator`, `ZeroAddress`, `NoWithdrawalPending`, `WithdrawalAlreadyPending`, `UnbondingPeriodActive`, `VictimIsReporter`, `VictimIsCommittee`, `VictimIsAdmin`, `ZeroWithdrawal`, `PeriodTooShort`, `PeriodTooLong`, `MinimumStakeZero`, `SlashNotDisputed`, `SlashCooldownActive`, `DisputeResolutionActive`, `DisputeResolutionExpired`, `ExecutionPeriodActive`, `ReporterNotAuthorized`, `EvidenceAlreadyRejected`, `NothingClaimable`.

#### Security and economic notes
- Fee-on-transfer tokens are handled safely by measuring actual received amounts.
- Rebasing tokens are unsupported due to fixed accounting.
- Unbonding queue remains slashable until claimed.
- Minimum and maximum challenge/unbonding periods (3 to 10 days and 1 to 90 days) enforced by the admin setters and by `initialize`; a zero minimum stake is refused.
- The committee files and the admin rules, so no single key is accuser, judge and payee. A dispute cannot bring a slash forward, a proposal nobody executes can be lapsed by anyone, and a dropped proposal starts a re-file cooldown of one challenge period.

**Section sources**
- [SigvaraStaking.sol:46-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L46-L223)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)
- [SigvaraStaking.sol:383-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L383-L469)
- [SigvaraStaking.sol:482-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L800)
- [SigvaraStaking.sol:817-930](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L817-L930)

### SigvaraReputation
Stores oracle-proposed 6-factor reputation scores and exposes matured spendable values.

#### Key responsibilities
- Accept oracle proposals with factor caps and evidence roots.
- Challenge window with committee rejection.
- Finalize scores and compute matured spendable totals.
- Verify Merkle evidence leaves.
- Optional operator bond gating via `SigvaraOracleBond`.

#### Public interface summary
- `proposeReputation(didHash, data, evidenceRoot)`. Closed while a guardian pause is running. The pending score records its proposer and `finalizableAt`, the time it can first be finalized, fixed when it is proposed.
- `proposeIfEmpty(didHash, data, evidenceRoot)`. Reverts instead of replacing a pending proposal, unless that proposal's proposer is no longer authorized.
- `finalizeReputation(didHash)`. Permissionless, but refuses a proposal whose proposer no longer holds ORACLE_ROLE or, with an operator registry configured, is no longer an active operator or signer. It dates the score `proposedAt`, so when it is called does not change the score's age. It ends the proposal by clearing its `exists` flag and leaves the other fields in the slot for the next proposal to overwrite, which costs less gas than filling zeroed storage; a rejection, a discard and a slash's zeroing still delete the slot.
- `rejectReputation(didHash)`. Committee only, within the window fixed at proposal time.
- `discardStrandedScore(didHash)`, on `main`, in effect on a proxy once it is upgraded to that implementation. Permissionless: deletes a pending proposal whose proposer is no longer authorized and emits `StrandedScoreDiscarded`; reverts `ScoreAlreadyPending` while the proposer is still authorized.
- `zeroReputation(didHash)` (STAKING_CORE_ROLE). Dates the zeroed score at the slash.
- Admin: `initializeV2`, `initializeV3`, `initializeV4`, `setOperatorBond` (`UPGRADER_ROLE`, the timelock's role), `setMaturityRate` (above 0, at most 100 points a day), `setChallengeWindow` (1 hour to 7 days).
- Views: `getReputation`, `getPendingScore` (read `exists` first: a finalized proposal keeps its other fields), `getTotalScore`, `verifyEvidence` (checks the proof from calldata, `MerkleProof.verifyCalldata`), `getEarnedScore`, `meetsThreshold`.

#### Score model
- Six capped factors summing to 100: fee, success, age, external, community, propagation.
- Matured score climbs toward earned score at a configurable rate per day, and a finalize keeps the time built up toward the next point.
- Handover restarts maturity to prevent immediate spending of purchased identities.

#### Events
- `ScoreProposed`, `ReputationUpdated`, `ScoreRejected`, `ReputationZeroed`
- `ChallengeWindowUpdated`, `IdentityRegistrySet`, `MaturityRateUpdated`, `OperatorBondSet`

#### Errors
- `ScoreOutOfRange`, `NoScorePending`, `ScoreAlreadyPending`, `ChallengeWindowActive`, `ChallengeWindowExpired`, `IdentityRegistryNotSet`, `StakeViewNotSet`, `AgentNotRegistered`, `AgentSlashed`, `AgentNotBonded`, `MaturityRateZero`, `MaturityRateTooHigh`, `ChallengeWindowTooShort`, `ChallengeWindowTooLong`, `OracleNotBonded`, `ProposerNotAuthorized`.

#### Evidence verification
- `verifyEvidence(didHash, leaf, proof)` uses MerkleProof against stored root.

**Section sources**
- [SigvaraReputation.sol:78-266](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L78-L266)
- [SigvaraReputation.sol:384-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L518)
- [SigvaraReputation.sol:528-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L528-L593)
- [SigvaraReputation.sol:602-708](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L602-L708)
- [SigvaraReputation.sol:714-867](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L714-L867)

### SigvaraOracleBond
Performance-bond registry for oracle operators.

#### Key responsibilities
- Deposit/top-up operator bonds.
- Admit/remove operators.
- Partial slashing with demotion below bondAmount.
- Unbonding cooldown before withdrawal.

#### Public interface summary
- `depositBond(amount)`. Closed while a guardian pause is running, and refused for an address that is some operator's signer. On `main`, in effect on a proxy once it is upgraded to that implementation, it also reverts `ZeroAmount` when the transfer credits nothing.
- `initiateUnbond()`. Fixes when the operator may withdraw (`unbondingClaimableAt`).
- `withdrawBond()`. Waits for that time, and also releases the operator's signer.
- `setSigner(signer)`. Active operators only; names the key that signs for the operator, which must be an address nobody else uses in the registry and not one bound to another operator (`boundTo`).
- `clearSigner()`. Any status; takes effect in the same block.
- `releaseSigner()`. Called by an address some operator has named, to step down; works as `clearSigner` does for that operator. The address stays bound to that operator until it bonds for itself.
- `admit(operator)`.
- `removeOperator(operator)`. Fixes the operator's withdrawal time as `initiateUnbond` does; does not release the operator's signer.
- `slash(operator, amount)`. `SLASHER_ROLE`, which is granted through the timelock; slashing to zero also releases the signer.
- Admin: `setBondAmount` (above zero), `setUnbondingPeriod` (1 to 90 days; applies to operators that start to leave afterwards), `setSlashBeneficiary` (`UPGRADER_ROLE`; refuses the zero address and any holder of the slasher role).
- Views: `isActiveOperator` (a registered signer answers for its operator), `bondOf`, `signerOf`, `operatorOfSigner`, `unbondingClaimableAt`.

#### Operator lifecycle
```mermaid
stateDiagram-v2
[*] --> Bonded : depositBond()
Bonded --> Active : admit() with bond >= bondAmount
Active --> Exiting : initiateUnbond() or removeOperator()
Bonded --> Exiting : initiateUnbond() or removeOperator()
Exiting --> None : withdrawBond() after cooldown
Active --> Bonded : slash() drops below bondAmount
Bonded --> None : slash() reduces bond to 0
```

**Diagram sources**
- [SigvaraOracleBond.sol:79-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L79-L85)
- [SigvaraOracleBond.sol:240-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L240-L312)
- [SigvaraOracleBond.sol:384-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L384-L442)

#### Events
- `BondDeposited`, `OperatorAdmitted`, `OperatorSlashed`, `UnbondInitiated`, `BondWithdrawn`, `OperatorRemoved`
- `BondAmountUpdated`, `UnbondingPeriodUpdated`, `SlashBeneficiaryUpdated`
- `SignerSet`, `SignerCleared`

#### Errors
- `ZeroAddress`, `ZeroAmount`, `PeriodTooShort`, `PeriodTooLong`, `WrongStatus`, `InsufficientBond`, `SlashExceedsBond`, `UnbondingActive`, `NoBond`, `SignerNotFree`, `AlreadySigner`, `NoSigner`, `NotASigner`, `SignerBoundElsewhere`, `SlasherIsBeneficiary`.

**Section sources**
- [SigvaraOracleBond.sol:48-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L48-L175)
- [SigvaraOracleBond.sol:240-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L240-L312)
- [SigvaraOracleBond.sol:384-486](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L384-L486)
- [SigvaraOracleBond.sol:502-577](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L502-L577)

## Dependency Analysis
Contract-level dependencies:
- `SigvaraStaking` imports `SigvaraIdentity` and uses a narrow interface to `SigvaraReputation` (`IReputationZero`).
- `SigvaraReputation` imports `SigvaraIdentity` and uses a narrow interface to `SigvaraOracleBond` (`IOperatorSet`, in `src/interfaces/IOperatorSet.sol`, which the bond registry implements and `SigvaraEpochFees` uses too).
- `SigvaraIdentity` declares a narrow interface `IStakeView` to avoid circular imports while checking collateral.
- All four registries inherit `TimelockedGrants` and `InflowGuard`.

```mermaid
graph LR
ST["SigvaraStaking"] --> ID["SigvaraIdentity"]
ST -.-> REP["SigvaraReputation (interface IReputationZero)"]
REP --> ID
REP -.-> ORB["SigvaraOracleBond (interface IOperatorSet)"]
```

**Diagram sources**
- [SigvaraStaking.sol:12-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L29)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)

**Section sources**
- [SigvaraStaking.sol:12-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L29)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)

## Performance Considerations
- **Fee-on-transfer safety**: Both staking and oracle bond measure actual received amounts rather than trusting caller-supplied amounts.
- **Storage layout stability**: New variables are appended to preserve live proxy state without renumbering mappings.
- **Constant-time operator index removal**: Swap-and-pop with recorded positions avoids linear scans on hot paths.
- **Paged queries**: Operator agent lists support pagination to avoid unbounded reads.
- **Fail-closed initialization**: Missing stake view or identity registry blocks unsafe transitions.
- **Period guards**: Challenge and unbonding periods have lower bounds to prevent liveness attacks and upper bounds so one value cannot lock every queued exit.
## Troubleshooting Guide
Common issues and resolutions:
- **Registration fails with signature error**: Ensure the agent address signs the unprefixed `registrationDigest`; wallets apply EIP-191 prefix automatically.
- **Activation fails with insufficient collateral**: Confirm the agent holds at least `minimumStake` and that `stakeView` is set on identity.
- **Slash proposal reverts**: Check that the victim is not the reporter, another committee member or an admin, total stake is non-zero, no active slash exists, and no proposal against the agent was dropped less than one challenge period ago.
- **Dispute cannot be filed**: Ensure the challenge window has not expired and the caller is the operator.
- **Finalization fails**: Ensure the challenge window elapsed, a pending score exists, and its proposer is still authorized.
- **Operator cannot propose scores**: If `operatorBond` is set, the caller must be an admitted, bonded operator in `SigvaraOracleBond`, or the signer one has named.
- **Registration, deposit, proposal or bond deposit reverts with `InflowsPausedUntil`**: A guardian pause is running; it ends by itself after three days.

**Section sources**
- [SigvaraIdentity.sol:242-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L323)
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [SigvaraOracleBond.sol:384-392](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L384-L392)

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
- [SigvaraIdentity.sol:242-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L323)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)

#### Stake Management
- Deposit: `depositStake(didHash, amount)`.
- Queue withdrawal: `initiateWithdrawal(didHash, amount)`.
- Claim withdrawal: `claimWithdrawal(didHash)` after unbonding period.
- Query stake: `getStake(didHash)` and `hasMinimumStake(didHash)`.

**Section sources**
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)
- [SigvaraStaking.sol:383-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L383-L469)
- [SigvaraStaking.sol:882-901](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L882-L901)

#### Reputation Queries
- Get earned score: `getEarnedScore(didHash)`.
- Get matured score: `getTotalScore(didHash)`.
- Threshold check: `meetsThreshold(didHash, threshold)`.
- Evidence verification: `verifyEvidence(didHash, leaf, proof)`.

**Section sources**
- [SigvaraReputation.sol:732-849](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L849)

### Security Considerations
- **Token assumptions**: Only exact-transfer ERC-20 tokens are fully supported; rebasing tokens are explicitly unsupported.
- **Role separation**: Governance timelock targets mainnet; testnet currently uses single EOAs. On mainnet the roles that move funds are granted through the timelock, the admin rules on disputed slashes and can veto, and a guardian can pause new inflows only.
- **Upgrade safety**: UUPS upgrades gated by `UPGRADER_ROLE`, which administers itself; initialize methods enforce fail-closed wiring.
- **Launch floors**: On chain 5042 `script/Deploy.s.sol` refuses a stake token other than Arc's USDC and a minimum stake under 5 USDC or over 1,000,000 USDC, and `script/DeployOracleBond.s.sol` a bond token other than Arc's USDC and a bond under 1,000 USDC or over 1,000,000 USDC, refuses periods outside the contracts' floors and ceilings, and requires a guardian that is not the deployer, oracle, committee or slasher.
- **Slash integrity**: Total stake (active + queued) is checked to prevent evasion via unbonding.
- **Reputation gating**: Scores require a bonded agent and valid identity; handover restarts maturity.

**Section sources**
- [SigvaraStaking.sol:105-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L105-L120)
- [SigvaraStaking.sol:496-500](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L496-L500)
- [SigvaraReputation.sol:41-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L41-L77)
- [overview.md:686-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L686-L712)

### Upgrade Procedures and Migration Strategies
- Use UUPS proxies; proxy addresses are stable while the implementation behind them changes.
- Deploy new implementation and call `upgradeToAndCall` with versioned initializers:
  - `initializeV2` for setting stake view or unbonding periods.
  - `initializeV3` for wiring identity registry in reputation.
  - `initializeV4` for setting maturity rate.
- Reinitializers are `DEFAULT_ADMIN_ROLE`-gated, and the timelock is not the admin, so behind a timelock the upgrade lands with empty data and the Safe calls the reinitializer in a second transaction.
- Keep storage layout append-only to preserve live state.
- Record implementations off-chain and verify against chain state.
- Check that the code behind each proxy is a build of the commit the deployment file records (`node scripts/check-bytecode.mjs`), verify the source on the Arc explorer, and tag that commit (`docs/arc.md`, "Verifying the deployed code").

**Section sources**
- [SigvaraIdentity.sol:210-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L210-L218)
- [SigvaraStaking.sol:298-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L298-L307)
- [SigvaraReputation.sol:332-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L332-L369)
- [SigvaraReputation.sol:602-613](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L602-L613)
- [overview.md:60-69](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L60-L69)
