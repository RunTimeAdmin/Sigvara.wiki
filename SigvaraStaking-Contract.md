# SigvaraStaking Contract

<cite>
**Referenced Files in This Document**
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [stake.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts)
- [SigvaraStaking.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol)
- [StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)
- [whitepaper.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md)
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
The SigvaraStaking contract is the economic-security layer for registered agents. It holds staked bond tokens, enforces minimum collateral requirements, manages unbonding withdrawals, and implements a slash lifecycle that can permanently penalize misbehaving operators. The design ties agent status, stake accounting, dispute windows, and reputation zeroing together so that an Active agent always has something at risk.

Key goals:
- Only the operator may deposit or withdraw stake for their agent.
- An agent becomes scoreable and slashable only after reaching `minimumStake`.
- Withdrawals are queued for an unbonding period during which they remain slashable.
- Slash proposals suspend the agent immediately, allow a challenge window, then distribute proceeds and mark the agent terminal.
- Disputes freeze the stake until a committee resolves them; unresolved disputes expire after a bounded period.

**Section sources**
- [SigvaraStaking.sol:31-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L43)
- [whitepaper.md:107-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md#L107-L119)
- [README.md:170-197](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L170-L197)

## Project Structure
The staking logic lives in one main Solidity contract and integrates with identity and reputation contracts through explicit roles and interfaces. Tests cover unit behavior, storage layout safety, and fuzzed invariants. The SDK exposes a helper for client-side stake deposits.

```mermaid
graph TB
Client["Client / SDK"] --> Staking["SigvaraStaking"]
Staking --> Token["SVR ERC-20 Token"]
Staking --> Identity["SigvaraIdentity"]
Staking --> Reputation["SigvaraReputation"]
Committee["Slashing Committee"] --> Staking
```

**Diagram sources**
- [SigvaraStaking.sol:44-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L44-L48)
- [SigvaraStaking.sol:123-131](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L123-L131)
- [SigvaraStaking.sol:60](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L60)

**Section sources**
- [SigvaraStaking.sol:44-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L44-L48)
- [SigvaraStaking.sol:123-145](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L123-L145)
- [stake.ts:15-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L15-L39)

## Core Components
- **Stake accounting**: Each agent’s `didHash` maps to a `Stake` struct tracking active amount, lock timestamp, queued withdrawal amount, and queue initiation time.
- **Slash proposals**: Each `didHash` maps to a `SlashProposal` tracking reporter, victim, timing, state, evidence hash, and challenge/dispute deadlines.
- **Roles**:
  - `SLASHING_COMMITTEE_ROLE`: initiates slashes, resolves disputes, cancels pending slashes.
  - `DEFAULT_ADMIN_ROLE` / `UPGRADER_ROLE`: admin configuration and UUPS upgrades.
- **Token handling**: Uses `SafeERC20`; deposits measure actual received balance delta to tolerate fee-on-transfer tokens safely.
- **Events**: Stake changes, withdrawal lifecycle, slash lifecycle, and parameter updates emit indexed events for off-chain indexing.

Important constants and parameters:
- `minimumStake`: activation floor.
- `challengePeriod`: time before anyone can execute an undisputed slash.
- `unbondingPeriod`: delay before a queued withdrawal can be claimed.
- `MIN_CHALLENGE_PERIOD`, `MIN_UNBONDING_PERIOD`, `DISPUTE_RESOLUTION_PERIOD`: lower bounds protecting against admin abuse.

**Section sources**
- [SigvaraStaking.sol:73-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L73-L96)
- [SigvaraStaking.sol:127-138](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L127-L138)
- [SigvaraStaking.sol:151-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L151-L161)
- [SigvaraStaking.sol:616-625](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L616-L625)

## Architecture Overview
The staking contract coordinates three subsystems:
1. **Identity**: stores agent registration, operator binding, and status transitions (`PendingBond`, `Active`, `Suspended`, `Slashed`).
2. **Reputation**: tracks scores; slashing zeroes reputation via a narrow interface.
3. **Staking**: holds bonds, enforces collateralization, queues withdrawals, and executes slash settlement.

```mermaid
sequenceDiagram
participant Operator as "Operator"
participant Staking as "SigvaraStaking"
participant Identity as "SigvaraIdentity"
participant Reputation as "SigvaraReputation"
participant Token as "SVR Token"
Operator->>Token : approve(staking, amount)
Operator->>Staking : depositStake(didHash, amount)
Staking->>Token : safeTransferFrom(operator, staking, amount)
Staking->>Staking : update stakes[didHash]
alt Agent reaches minimumStake from PendingBond
Staking->>Identity : updateStatus(didHash, Active)
end
Staking-->>Operator : StakeDeposited event
```

**Diagram sources**
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L305)
- [SigvaraStaking.sol:151](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L151)

## Detailed Component Analysis

### Stake Management: Deposit, Withdrawal, and Activation
- `depositStake`:
  - Validates the caller is the agent operator and the agent is not unregistered or slashed.
  - Measures actual token transfer delta to avoid over-crediting on fee-on-transfer tokens.
  - Accumulates stake and records `lockedAt`.
  - Activates a `PendingBond` agent if total stake reaches `minimumStake`.
  - Emits `StakeDeposited`.

- `initiateWithdrawal`:
  - Requires existing stake and no already-queued withdrawal.
  - Freezes withdrawals while a slash proposal is `Pending` or `Disputed`.
  - Ensures an `Active` agent cannot drop below `minimumStake` unless fully exiting (which requires prior suspension).
  - Moves the requested amount into `unbondingAmount` and sets `unbondingAt`.
  - Emits `WithdrawalInitiated` with `claimableAt = block.timestamp + unbondingPeriod`.

- `claimWithdrawal`:
  - Requires a queued withdrawal, correct operator, no active slash proposal, and elapsed unbonding period.
  - Transfers the queued amount back to the operator.
  - Emits `WithdrawalClaimed`.

- SDK helper `depositStake`:
  - Approves the staking contract if needed, then calls the on-chain function.

```mermaid
flowchart TD
Start(["Deposit / Withdraw Flow"]) --> CheckOperator["Check caller is operator"]
CheckOperator --> DepositPath{"Action?"}
DepositPath --> |Deposit| MeasureDelta["Measure token balance delta"]
MeasureDelta --> UpdateStake["Update active stake and lockedAt"]
UpdateStake --> ActivateCheck{"Agent PendingBond<br/>and >= minimumStake?"}
ActivateCheck --> |Yes| Activate["Set agent Active"]
ActivateCheck --> |No| EmitDeposit["Emit StakeDeposited"]
DepositPath --> |Withdraw| CheckQueue["No queued withdrawal?"]
CheckQueue --> SlashFreeze{"Slash Pending or Disputed?"}
SlashFreeze --> |Yes| RevertSlash["Revert SlashAlreadyPending"]
SlashFreeze --> |No| CheckRemaining["Active agent remaining >= minimumStake?"]
CheckRemaining --> |No| RevertMin["Revert InsufficientStake"]
CheckRemaining --> Queue["Move amount to unbondingAmount/unbondingAt"]
Queue --> EmitWithdraw["Emit WithdrawalInitiated"]
EmitWithdraw --> ClaimCheck{"Unbonding elapsed?<br/>No slash pending?"}
ClaimCheck --> |No| RevertUnbond["Revert UnbondingPeriodActive or SlashAlreadyPending"]
ClaimCheck --> Transfer["Transfer queued amount to operator"]
Transfer --> EmitClaim["Emit WithdrawalClaimed"]
```

**Diagram sources**
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L305)
- [SigvaraStaking.sol:318-356](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L318-L356)
- [SigvaraStaking.sol:364-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L364-L393)
- [stake.ts:15-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L15-L39)

**Section sources**
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L305)
- [SigvaraStaking.sol:318-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L318-L393)
- [stake.ts:15-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L15-L39)
- [SigvaraStaking.t.sol:116-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L116-L218)
- [SigvaraStaking.t.sol:229-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L229-L329)

### Slashing Lifecycle: Proposal, Challenge Window, Dispute, Finalization
The slash lifecycle protects victims and reporters while giving operators a chance to contest accusations.

Lifecycle states:
- `None`: no active proposal.
- `Pending`: initiated by committee; agent suspended; challenge window open.
- `Disputed`: operator disputed within the challenge window; stake frozen until committee resolution.
- `Executed`: slash finalized; stake swept; agent marked `Slashed`; reputation zeroed.
- `Cancelled`: proposal withdrawn or expired without execution.

Key operations:
- `initiateSlash`:
  - Requires `SLASHING_COMMITTEE_ROLE`.
  - Prevents self-victimization by the reporter.
  - Checks total slashable balance includes both active stake and queued withdrawal.
  - Creates a `SlashProposal`, snapshots `challengeDeadline`, and suspends the agent.
  - Emits `SlashInitiated`.

- `disputeSlash`:
  - Allowed by the operator within the challenge window.
  - Changes state to `Disputed` and freezes further withdrawals.
  - Emits `SlashDisputed`.

- `resolveDispute`:
  - Committee-only decision to uphold or drop.
  - Uphold triggers `_settleSlash`; drop triggers `_dropProposal`.

- `expireDispute`:
  - Permissionless expiration after `DISPUTE_RESOLUTION_PERIOD` to prevent indefinite freezes.

- `cancelSlash`:
  - Committee-only cancellation of a `Pending` proposal.

- `executeSlash`:
  - Anyone can call after the challenge deadline.
  - Sweeps active stake and queued withdrawal.
  - Burns 50%, credits 25% to victim, 25% to reporter.
  - Marks agent `Slashed` and zeros reputation.
  - Emits `SlashExecuted`.

- `claimSlashProceeds`:
  - Pull-based payout for victim and reporter.
  - Emits `SlashProceedsClaimed`.

```mermaid
stateDiagram-v2
[*] --> None
None --> Pending : "initiateSlash"
Pending --> Disputed : "disputeSlash"
Pending --> Executed : "executeSlash after challenge"
Disputed --> Executed : "resolveDispute(uphold)"
Disputed --> Cancelled : "resolveDispute(drop) or expireDispute"
Pending --> Cancelled : "cancelSlash"
Executed --> [*]
Cancelled --> [*]
```

**Diagram sources**
- [SigvaraStaking.sol:71](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L71)
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L455-L506)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L545-L591)

**Section sources**
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)
- [SigvaraStaking.t.sol:435-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L435-L628)

### Unbonding Period Mechanics and Withdrawal Restrictions
- A queued withdrawal remains slashable until claimed.
- During a `Pending` or `Disputed` slash, neither initiating nor claiming a withdrawal is allowed.
- While `Active`, an operator cannot reduce active stake below `minimumStake` unless fully exiting; full exit requires first moving the agent to `Suspended`.
- After `unbondingPeriod`, the operator may claim the queued amount once.

These rules ensure that:
- Operators cannot escape accountability by queuing all funds.
- Agents remain economically accountable throughout the challenge window.
- Admins cannot set unrealistically short periods that undermine security.

**Section sources**
- [SigvaraStaking.sol:318-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L318-L393)
- [SigvaraStaking.sol:616-637](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L616-L637)
- [SigvaraStaking.t.sol:229-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L229-L329)
- [SigvaraStaking.t.sol:331-429](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L331-L429)

### Relationship with Slash Proposals and Dispute Resolution
- Slash proposals are keyed by `didHash`; only one active proposal per agent at a time.
- The agent is suspended immediately upon initiation, preventing activity during dispute.
- Disputes do not cancel the proposal; they freeze the stake and require committee resolution.
- If the committee never resolves, the operator can expire the dispute after the fixed period, but this does not reinstate the agent automatically if collateral is insufficient.
- Dropping or expiring a proposal clears the slash suspension; if the agent still meets `minimumStake`, it is reinstated to `Active`; otherwise it remains `Suspended` until the operator tops up.

```mermaid
sequenceDiagram
participant Committee as "Committee"
participant Staking as "SigvaraStaking"
participant Operator as "Operator"
participant Identity as "SigvaraIdentity"
Committee->>Staking : initiateSlash(didHash, victim, evidence)
Staking->>Identity : updateStatus(Suspended)
Note over Staking : SlashProposal created with challengeDeadline
Operator->>Staking : disputeSlash(didHash)
Staking->>Staking : state = Disputed
Committee->>Staking : resolveDispute(didHash, uphold/drop)
alt uphold
Staking->>Staking : _settleSlash()
Staking->>Identity : updateStatus(Slashed)
else drop
Staking->>Staking : _dropProposal()
Staking->>Identity : clearSlashSuspension or updateStatus(Active)
end
```

**Diagram sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L455-L506)
- [SigvaraStaking.sol:524-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L524-L537)
- [SigvaraStaking.sol:561-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L561-L591)

**Section sources**
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)
- [SigvaraStaking.t.sol:485-539](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L485-L539)

### Examples of Stake Operations and Scenarios

#### Example: Stake Deposit
- Register an agent → status `PendingBond`.
- Approve SVR tokens to the staking contract.
- Call `depositStake` with enough to reach `minimumStake`.
- Agent becomes `Active`; `StakeDeposited` emitted.

Validation examples:
- Non-operator reverts with `NotOperator`.
- Unregistered or slashed agent reverts with `AgentNotActive`.
- Deposits accumulate across multiple calls.

**Section sources**
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L305)
- [SigvaraStaking.t.sol:116-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L116-L218)

#### Example: Withdrawal During Different Agent States
- `Active`: partial withdrawal allowed only if remaining stake stays above `minimumStake`.
- `Suspended`: full withdrawal allowed; after unbonding, claim succeeds.
- Slash `Pending` or `Disputed`: withdrawal initiation and claim both revert.

**Section sources**
- [SigvaraStaking.sol:318-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L318-L393)
- [SigvaraStaking.t.sol:229-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L229-L329)
- [SigvaraStaking.t.sol:391-429](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L391-L429)

#### Example: Slashing Scenario
- Committee calls `initiateSlash`; agent suspended.
- Operator may dispute within challenge window.
- If undisputed, anyone calls `executeSlash` after deadline.
- 50% burned, 25% to victim, 25% to reporter; agent marked `Slashed`; reputation zeroed.
- Victim and reporter pull proceeds via `claimSlashProceeds`.

**Section sources**
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)
- [SigvaraStaking.t.sol:554-607](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L554-L607)

### Economic Incentives and Penalties
- **Honest behavior incentive**: Active agents must maintain at least `minimumStake`; misbehavior risks losing stake.
- **Deterrence via unbonding**: Queued withdrawals remain slashable, preventing exit-before-discovery.
- **Reporter incentive**: Reporters receive a share of slashed stake, encouraging detection.
- **Victim compensation**: Victims receive a share, aligning incentives for affected parties.
- **Burn mechanism**: Half of slashed stake is burned, reducing supply and signaling cost.
- **Terminal penalty**: Slashed agents become terminal and lose reputation, preventing reuse of compromised identities.

**Section sources**
- [SigvaraStaking.sol:561-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L561-L591)
- [whitepaper.md:107-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md#L107-L119)

### Event Emissions
- `StakeDeposited`: emitted when stake increases.
- `WithdrawalInitiated`: emitted when a withdrawal is queued, including `claimableAt`.
- `WithdrawalClaimed`: emitted when queued funds are transferred.
- `SlashInitiated`: emitted when a slash proposal starts.
- `SlashDisputed`: emitted when an operator disputes.
- `SlashExecuted`: emitted when slash settles, including burned, victim, and reporter amounts.
- `SlashCancelled`: emitted when a proposal is cancelled.
- `SlashProceedsClaimed`: emitted when victim/reporter pulls proceeds.
- Parameter updates: `MinimumStakeUpdated`, `ChallengePeriodUpdated`, `UnbondingPeriodUpdated`.

**Section sources**
- [SigvaraStaking.sol:151-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L151-L161)
- [SigvaraStaking.sol:304](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L304)
- [SigvaraStaking.sol:355](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L355)
- [SigvaraStaking.sol:392](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L392)
- [SigvaraStaking.sol:442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L442)
- [SigvaraStaking.sol:470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L470)
- [SigvaraStaking.sol:590](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L590)
- [SigvaraStaking.sol:536](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L536)
- [SigvaraStaking.sol:601](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L601)
- [SigvaraStaking.sol:610](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L610)
- [SigvaraStaking.sol:630](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L630)
- [SigvaraStaking.sol:636](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L636)

### Gas Optimization and Storage Efficiency Patterns
- **Fee-on-transfer safety**: Deposits measure actual balance delta rather than trusting `amount`, avoiding silent over-crediting.
- **Pull-based payouts**: Slash proceeds are credited to `claimable` and pulled by recipients, preventing stuck settlements due to non-receiving contracts.
- **Append-only storage**: New variables are appended after mappings to preserve proxy storage layout; tests pin mapping slots and verify upgrade safety.
- **CEI pattern**: State changes precede external calls where appropriate to reduce reentrancy risk.
- **Named errors**: Arithmetic failures use custom errors with context instead of panics, improving debugging and gas efficiency compared to generic revert strings.
- **Minimal view functions**: Read-only accessors return compact data for efficient off-chain queries.

**Section sources**
- [SigvaraStaking.sol:102-122](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L102-L122)
- [SigvaraStaking.sol:140-145](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L140-L145)
- [SigvaraStaking.sol:133-138](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L133-L138)
- [SigvaraStaking.sol:425-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L425-L443)
- [SigvaraStaking.t.sol:656-730](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L656-L730)

### Invariant Testing Results and Security Guarantees
The invariant test suite asserts properties across randomized action sequences:
- **Custody matches obligations**: Contract balance equals sum of active stakes, queued withdrawals, and unclaimed slash proceeds.
- **Token conservation**: Total deposited equals held plus claimed plus burned plus pulled proceeds.
- **Slashed agents fully zeroed**: Slashed agents have zero stake and zero queued withdrawal.
- **Burned only grows**: Burn address balance never decreases.
- **Disputed agents stay bonded**: Disputed proposals keep some bond at risk.
- **Active agents are collateralized**: Active agents hold at least `minimumStake` across active stake and queued withdrawal.

These invariants provide strong guarantees:
- No creation or loss of tokens in custody.
- Slashed identities cannot retain economic value.
- Disputes cannot release stake prematurely.
- Active agents cannot operate without collateral.

**Section sources**
- [StakingInvariant.t.sol:262-354](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L262-L354)

## Dependency Analysis
SigvaraStaking depends on:
- **SigvaraIdentity**: reads agent identity and status; writes status transitions for activation, suspension, and slashing.
- **SigvaraReputation**: narrows dependency to `zeroReputation(bytes32)` via `IReputationZero` to avoid pulling the full reputation contract graph.
- **OpenZeppelin libraries**: AccessControlUpgradeable, UUPSUpgradeable, Initializable, ReentrancyGuard, SafeERC20, IERC20.

Coupling and cohesion:
- High cohesion around stake and slash state management.
- Controlled coupling to identity and reputation through minimal interfaces and role checks.
- External dependencies are well-scoped and tested for upgrade safety.

Potential circular dependencies:
- Avoided by importing only necessary interfaces and keeping shared enums/types in shared contracts.

External integration points:
- ERC-20 token transfers via `SafeERC20`.
- Role-based governance via AccessControl.
- Proxy upgradeability via UUPS.

```mermaid
classDiagram
class SigvaraStaking {
+initialize(...)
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
+getStake(didHash)
+hasMinimumStake(didHash)
+getPendingWithdrawal(didHash)
+getSlashProposal(didHash)
}
class SigvaraIdentity {
+getIdentity(didHash)
+updateStatus(didHash, status)
+clearSlashSuspension(didHash)
}
class IReputationZero {
+zeroReputation(didHash)
}
SigvaraStaking --> SigvaraIdentity : "reads/writes agent status"
SigvaraStaking --> IReputationZero : "zeros reputation"
```

**Diagram sources**
- [SigvaraStaking.sol:26-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L26-L28)
- [SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L262-L305)
- [SigvaraStaking.sol:318-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L318-L393)
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)
- [SigvaraStaking.sol:643-658](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L643-L658)

**Section sources**
- [SigvaraStaking.sol:4-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L4-L11)
- [SigvaraStaking.sol:26-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L26-L28)
- [SigvaraStaking.sol:123-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L123-L125)

## Performance Considerations
- **Deposit measurement overhead**: Two extra `balanceOf` calls protect against fee-on-transfer tokens; acceptable given the catastrophic alternative of misaccounted stake.
- **Pull-based slash proceeds**: Avoids blocking settlement on recipient contract behavior; callers pay gas to claim.
- **State-first external calls**: Follows CEI pattern to minimize reentrancy risk and simplify reasoning.
- **Storage append rule**: Preserves proxy storage layout; new variables added at the end to avoid slot shifts.
- **View functions**: Minimal returns reduce calldata costs for off-chain consumers.
## Troubleshooting Guide
Common issues and resolutions:
- **Insufficient allowance**: Approve SVR tokens to the staking contract before depositing.
- **Not operator**: Ensure the caller matches the agent’s operator in the identity registry.
- **Agent not active**: Registration alone leaves an agent `PendingBond`; deposit at least `minimumStake` to activate.
- **Withdrawal blocked by slash**: Wait for slash resolution or expiration; withdrawals are frozen during `Pending` or `Disputed`.
- **Unbonding not elapsed**: Wait until `claimableAt`; check `getPendingWithdrawal`.
- **Cannot claim slash proceeds**: Call `claimSlashProceeds` as the victim or reporter; proceeds are pull-based.
- **Admin period too short**: `setChallengePeriod` and `setUnbondingPeriod` enforce minimums; adjust within bounds.

**Section sources**
- [SigvaraStaking.sol:167-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L167-L183)
- [SigvaraStaking.sol:608-637](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L608-L637)
- [SigvaraStaking.t.sol:133-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L133-L148)
- [SigvaraStaking.t.sol:258-295](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L258-L295)
- [SigvaraStaking.t.sol:391-429](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L391-L429)

## Conclusion
SigvaraStaking provides a robust economic-security model for agents:
- Stake accumulation activates and sustains agent eligibility.
- Unbonding delays and slashable queued withdrawals prevent exit-before-discovery.
- Slash proposals suspend agents, enable challenges, and distribute proceeds securely.
- Disputes freeze stake until committee resolution, with bounded expiration.
- Invariant tests validate custody, conservation, terminal slashing, and collateralization.
- Gas-efficient patterns and upgrade-safe storage layout support long-term operation.

Together, these mechanisms align incentives toward honest behavior and provide clear penalties for misconduct.
## Appendices

### Agent Status State Machine
```mermaid
stateDiagram-v2
[*] --> PendingBond : registerAgent()
PendingBond --> Active : depositStake() reaches minimumStake
Active --> Suspended : operator.updateStatus() or StakingCore.initiateSlash()
Suspended --> Active : operator.updateStatus() or resolveDispute(false) or cancelSlash() / expireDispute()
Active --> Slashed : StakingCore.executeSlash()
Suspended --> Slashed : StakingCore.executeSlash()
Slashed --> [*] : terminal
```

**Section sources**
- [README.md:170-197](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L170-L197)
