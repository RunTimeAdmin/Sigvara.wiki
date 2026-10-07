# Slashing Lifecycle and Dispute Resolution

<cite>
**Referenced Files in This Document**
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol)
- [DisputeFreeze.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol)
- [SlashDrillFork.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SlashDrillFork.t.sol)
- [slash-drill.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/slash-drill.md)
- [demo-page.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/site/assets/demo-page.js)
- [Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Deploy.s.sol)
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
This document explains the slashing lifecycle and dispute resolution system implemented by the staking contract. It covers how a committee member initiates a slash, how the challenge period protects operators, how an operator disputes and freezes stake, how the committee resolves disputes, how timeouts are handled, and how undisputed slashes are executed with token distribution. It also documents the SlashState state machine, security considerations around stake freezing, and complete workflow examples from initiation through execution or cancellation.

## Project Structure
The slashing logic is centralized in the staking contract and interacts with identity and reputation contracts. Tests and documentation provide end-to-end workflows and regression coverage for dispute-related edge cases.

```mermaid
graph TB
Committee["Committee Member"] --> Staking["SigvaraStaking<br/>initiateSlash / executeSlash / disputeSlash / resolveDispute / expireDispute"]
Operator["Agent Operator"] --> Staking
Identity["SigvaraIdentity"] < --> Staking
Reputation["SigvaraReputation"] < --> Staking
Token["SVR Token (ERC20)"] < --> Staking
```

**Diagram sources**
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L30-L43)
- [SigvaraStaking.sol:123-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L123-L125)

**Section sources**
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L30-L43)
- [Deploy.s.sol:35-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Deploy.s.sol#L35-L52)

## Core Components
- Slash proposal state machine: `SlashState` enum with None, Pending, Executed, Cancelled, Disputed.
- Slash proposal storage: reporter, victim, timestamps, evidence hash, challenge deadline snapshot, and dispute timestamp.
- Stake accounting: active stake plus queued withdrawal amount are both slashable.
- Time windows:
  - Challenge period: minimum 3 days; default 7 days.
  - Unbonding period: minimum 1 day; default 21 days.
  - Dispute resolution period: 14 days.
- Settlement: 50% burn to address zero, 25% credited to victim, 25% credited to reporter. Proceeds are claimable rather than pushed.

**Section sources**
- [SigvaraStaking.sol:71-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L71-L96)
- [SigvaraStaking.sol:127-145](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L127-L145)
- [SigvaraStaking.sol:613-625](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L613-L625)
- [SigvaraStaking.sol:557-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L557-L591)

## Architecture Overview
The slashing flow is permissioned at initiation but designed to avoid liveness dependence on the committee after filing.

```mermaid
sequenceDiagram
participant C as "Committee"
participant O as "Operator"
participant S as "SigvaraStaking"
participant I as "SigvaraIdentity"
participant R as "SigvaraReputation"
participant T as "SVR Token"
C->>S : initiateSlash(didHash, victim, evidenceHash)
S->>I : updateStatus(Suspended)
Note over S : Store proposal with Pending state,<br/>snapshot challengeDeadline
O->>S : disputeSlash(didHash)
S->>S : set state=Disputed,<br/>record disputedAt
Note over S : Stake remains frozen
alt Committee upholds
C->>S : resolveDispute(didHash, true)
S->>S : _settleSlash()
S->>T : transfer(0xdead, 50%)
S->>S : credit victim 25%, reporter 25%
S->>I : updateStatus(Slashed)
S->>R : zeroReputation()
else Committee rejects
C->>S : resolveDispute(didHash, false)
S->>S : _dropProposal()
S->>I : clearSlashSuspension or restore Active
end
Note over S : Anyone may call executeSlash after challenge window closes
```

**Diagram sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraStaking.sol:455-471](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L455-L471)
- [SigvaraStaking.sol:477-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L477-L506)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L545-L591)

## Detailed Component Analysis

### initiateSlash
Purpose:
- Allow a committee member to file a slash against an agent.
- Validate roles, victim address, and stake availability.
- Store evidence hash and suspend the agent immediately.

Key validations and behaviors:
- Only callable by an account holding `SLASHING_COMMITTEE_ROLE`.
- Victim cannot be the zero address.
- Victim cannot be the same address as the reporter to prevent self-payment.
- Slashable balance includes both active stake and queued withdrawal; if total is zero, revert.
- Prevents re-filing while a Pending or Disputed proposal exists.
- Writes proposal state before external calls (CEI pattern).
- Stores evidence hash for auditability.
- Snapshots `challengeDeadline = block.timestamp + challengePeriod` so later admin changes do not move an in-flight window.
- Immediately suspends the agent via the identity registry.

Events:
- Emits `SlashInitiated` with didHash, reporter, victim, and timestamp.

Security notes:
- The victim/reporter split prevents one committee signature from becoming a 50% self-payment.
- Checking total slashable stake blocks escape attempts using queued withdrawals.

**Section sources**
- [SigvaraStaking.sol:399-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L399-L443)
- [slash-drill.md:108-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/slash-drill.md#L108-L110)

### Challenge Period Mechanism
Purpose:
- Protect operators from immediate slashing by providing a time window to dispute.

Mechanism:
- A challenge period begins when a slash is initiated.
- During this window, the agent is Suspended and its stake is frozen.
- After the window expires without a dispute, anyone may call `executeSlash`.
- Admin can change the global challenge period, but each proposal snapshots its own deadline at initiation.

Minimum constraints:
- Minimum challenge period is 3 days.
- Default deployment uses 7 days.

**Section sources**
- [SigvaraStaking.sol:613-631](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L613-L631)
- [Deploy.s.sol:50-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/script/Deploy.s.sol#L50-L52)
- [slash-drill.md:10-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/slash-drill.md#L10-L12)

### disputeSlash
Purpose:
- Allow the operator to dispute a pending slash and move it to committee resolution.

Key validations and behaviors:
- Only callable when the proposal is in Pending state.
- Must be called before the challenge deadline; otherwise reverts.
- Caller must be the registered operator for the agent.
- Sets proposal state to Disputed and records `disputedAt`.
- Does not cancel the slash and does not reinstate the agent.
- Keeps stake frozen; withdrawals remain blocked during dispute.

Security rationale:
- Previously, disputing released the bond, enabling an operator to queue the entire stake, cancel every proposal, and withdraw after unbonding. The current design prevents that exploit.

**Section sources**
- [SigvaraStaking.sol:445-471](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L445-L471)
- [DisputeFreeze.t.sol:30-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L30-L42)
- [DisputeFreeze.t.sol:97-118](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L97-L118)

### resolveDispute
Purpose:
- Allow the committee to rule on a disputed slash.

Behavior:
- Only callable by an account holding `SLASHING_COMMITTEE_ROLE`.
- Requires the proposal to be in Disputed state.
- If upheld, settles the slash exactly like an undisputed execution.
- If rejected, drops the proposal and reinstates the agent where possible.

Settlement vs drop:
- Uphold triggers `_settleSlash`, which burns 50%, credits 25% to victim, 25% to reporter, marks the agent Slashed, and zeroes reputation.
- Reject triggers `_dropProposal`, which clears the proposal and restores the agent’s status depending on stake level.

**Section sources**
- [SigvaraStaking.sol:473-490](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L473-L490)
- [SigvaraStaking.sol:520-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L520-L537)
- [SigvaraStaking.sol:557-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L557-L591)

### expireDispute
Purpose:
- Provide a permissionless escape hatch if the committee never resolves a dispute.

Behavior:
- Callable by anyone once `DISPUTE_RESOLUTION_PERIOD` has elapsed since `disputedAt`.
- Drops the proposal and reinstates the agent similarly to rejection.
- Ensures the committee cannot freeze an operator’s bond indefinitely.

Constraints:
- Dispute resolution period is 14 days.

**Section sources**
- [SigvaraStaking.sol:492-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L492-L506)
- [SigvaraStaking.sol:621-625](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L621-L625)
- [slash-drill.md:232-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/slash-drill.md#L232-L235)

### executeSlash
Purpose:
- Execute a slash after the challenge period has elapsed without dispute.

Behavior:
- Permissionless: anyone may call it once the challenge window is closed.
- Validates that the proposal is still Pending and that the challenge deadline has passed.
- Calls `_settleSlash` to distribute proceeds and finalize the slash.

Distribution:
- 50% burned to address zero.
- 25% credited to victim.
- 25% credited to reporter.
- Agent marked Slashed; reputation zeroed.

**Section sources**
- [SigvaraStaking.sol:539-555](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L539-L555)
- [SigvaraStaking.sol:557-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L557-L591)
- [slash-drill.md:252-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/slash-drill.md#L252-L277)

### Settlement Process and Token Distribution
Settlement details:
- Sweeps both active stake and queued withdrawal into the slashed amount.
- Zeros stake fields and sets proposal state to Executed.
- Computes shares: half burned, quarter to victim, remainder to reporter (absorbs rounding dust).
- Credits victim and reporter balances instead of pushing tokens, preventing recipient blocklists from permanently freezing the bond.
- Burns the 50% share by transferring to address zero.
- Updates agent status to Slashed and zeros reputation.

Claiming proceeds:
- Victims and reporters call `claimSlashProceeds` to receive their credited amounts.

**Section sources**
- [SigvaraStaking.sol:557-602](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L557-L602)
- [DisputeFreeze.t.sol:203-248](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L203-L248)

### SlashState Enum Transitions and State Machine Logic
States:
- None: no active proposal.
- Pending: slash initiated, awaiting challenge window close or dispute.
- Disputed: operator disputed within challenge window; awaiting committee decision or timeout.
- Executed: slash settled; stake burned and distributed; agent Slashed.
- Cancelled: proposal dropped; agent reinstated where appropriate.

Transitions:
- None → Pending: `initiateSlash`.
- Pending → Disputed: `disputeSlash`.
- Pending → Executed: `executeSlash`.
- Disputed → Executed: `resolveDispute(uphold=true)`.
- Disputed → Cancelled: `resolveDispute(uphold=false)` or `expireDispute`.
- Pending → Cancelled: `cancelSlash`.

```mermaid
stateDiagram-v2
[*] --> None
None --> Pending : "initiateSlash"
Pending --> Disputed : "disputeSlash"
Pending --> Executed : "executeSlash"
Disputed --> Executed : "resolveDispute(uphold=true)"
Disputed --> Cancelled : "resolveDispute(uphold=false)"
Disputed --> Cancelled : "expireDispute"
Pending --> Cancelled : "cancelSlash"
Executed --> [*]
Cancelled --> [*]
```

**Diagram sources**
- [SigvaraStaking.sol:71-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L71-L96)
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraStaking.sol:455-471](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L455-L471)
- [SigvaraStaking.sol:477-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L477-L506)
- [SigvaraStaking.sol:514-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L514-L537)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L545-L591)

### Complete Slash Workflow Examples

#### Example 1: Undisputed Slash Through Execution
- Committee files slash; agent becomes Suspended; proposal enters Pending.
- Challenge period elapses without dispute.
- Any user executes slash; stake is swept, 50% burned, 25% credited to victim, 25% to reporter; agent becomes Slashed; reputation zeroed.

Verification points:
- Proposal state transitions from Pending to Executed.
- Stake becomes zero.
- Burn increases by half the stake.
- Claimable balances reflect victim and reporter shares.

**Section sources**
- [SlashDrillFork.t.sol:82-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SlashDrillFork.t.sol#L82-L153)
- [slash-drill.md:202-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/slash-drill.md#L202-L277)

#### Example 2: Dispute Upheld by Committee
- Committee files slash; operator disputes within challenge window; proposal becomes Disputed; stake remains frozen.
- Committee resolves with uphold; settlement occurs identically to undisputed execution.

Verification points:
- Stake becomes zero.
- Victim credited quarter of stake.
- Reporter credited quarter of stake.
- Agent becomes Slashed.

**Section sources**
- [SlashDrillFork.t.sol:175-187](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SlashDrillFork.t.sol#L175-L187)
- [DisputeFreeze.t.sol:133-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L133-L151)

#### Example 3: Dispute Rejected by Committee
- Committee files slash; operator disputes; committee rejects.
- Proposal cancelled; agent reinstated; stake remains intact; withdrawals work again.

Verification points:
- Stake unchanged.
- Agent status restored to Active or PendingBond depending on stake.
- Withdrawals permitted.

**Section sources**
- [DisputeFreeze.t.sol:153-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L153-L168)
- [SlashDrillFork.t.sol:189-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SlashDrillFork.t.sol#L189-L205)

#### Example 4: Expired Dispute Timeout
- Committee files slash; operator disputes; committee never resolves.
- After 14 days, anyone expires the dispute; proposal cancelled; agent reinstated; stake released.

Verification points:
- Agent becomes Active.
- Stake remains intact.
- No further action required from committee.

**Section sources**
- [DisputeFreeze.t.sol:170-187](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L170-L187)
- [slash-drill.md:232-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/slash-drill.md#L232-L235)

#### Example 5: Queued Withdrawal Escape Attempt
- Operator queues withdrawal; committee files slash; challenge period elapses; slash executes.
- Both active stake and queued withdrawal are swept; queued withdrawal does not escape.

Verification points:
- Claimable victim share equals quarter of original total stake.
- Queued withdrawal amount becomes zero.

**Section sources**
- [SlashDrillFork.t.sol:207-237](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/SlashDrillFork.t.sol#L207-L237)

## Dependency Analysis
The staking contract depends on:
- Access control for role-based permissions.
- Identity registry for agent status updates and operator validation.
- Reputation registry for zeroing reputation upon slash.
- ERC20 token for depositing, burning, and crediting proceeds.

Coupling and cohesion:
- Slashing logic is cohesive within the staking contract.
- External dependencies are narrow: identity status, reputation zeroing, and token transfers.
- Events provide off-chain observability for all lifecycle transitions.

Potential circular dependencies:
- None observed; identity and reputation are read-only or single-call targets from staking.

External integration points:
- Role grants for committee and admin.
- Token behavior assumptions: fee-on-transfer tokens are accounted for deposits; payouts are credited to avoid blocking settlement.

```mermaid
graph LR
Staking["SigvaraStaking"] --> Identity["SigvaraIdentity"]
Staking --> Reputation["SigvaraReputation"]
Staking --> Token["IERC20 SVR"]
Staking --> Access["AccessControlUpgradeable"]
```

**Diagram sources**
- [SigvaraStaking.sol:4-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L4-L11)
- [SigvaraStaking.sol:123-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L123-L125)

**Section sources**
- [SigvaraStaking.sol:4-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L4-L11)
- [SigvaraStaking.sol:123-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L123-L125)

## Performance Considerations
- Settlement avoids repeated external calls by crediting proceeds rather than pushing tokens to potentially blocklist recipients.
- Burning the 50% share is the only inline transfer, targeting an unowned address that cannot reject transfers.
- Snapshotting challenge deadlines prevents admin manipulation of in-flight windows.
- Reading live stake plus queued withdrawal ensures accurate slash accounting even during unbonding.
## Troubleshooting Guide
Common issues and diagnostics:
- Early execution attempt: reverts with challenge period active; wait until after the deadline.
- Dispute after challenge window: reverts with challenge period expired; cannot dispute late.
- Dispute by non-operator: reverts with not operator; ensure caller matches registered operator.
- Dispute while already disputed or pending: reverts with slash already pending; only one active proposal per agent.
- Committee resolving non-disputed slash: reverts with slash not disputed; ensure proposal is Disputed.
- Expiring dispute too early: reverts with dispute resolution active; wait until 14 days after disputedAt.
- Claiming nothing: reverts with nothing claimable; ensure settlement credited proceeds.
- Blocklisted victim receiving token: settlement succeeds because proceeds are credited; only the victim’s claim may fail.

Operational checks:
- Verify committee role holds before filing.
- Confirm target agent is not the demo agent in drills.
- Record challenge deadline and dispute timestamps for audits.
- Use fork tests to rehearse the full path against live wiring.

**Section sources**
- [SigvaraStaking.sol:167-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L167-L183)
- [slash-drill.md:245-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/slash-drill.md#L245-L277)
- [DisputeFreeze.t.sol:203-248](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L203-L248)

## Conclusion
The slashing lifecycle enforces accountability through a structured process: committee-initiated proposals, a protected challenge window, operator dispute rights with stake freezing, committee resolution, and permissionless execution after the window. Settlement distributes proceeds fairly and securely, marking agents terminal and zeroing reputation. The state machine and safeguards prevent abuse, including escape attempts via queued withdrawals and indefinite freezes. Tests and documentation demonstrate end-to-end correctness and provide operational guidance for safe execution.
## Appendices

### Security Considerations Around Stake Freezing and Dispute Abuse Prevention
- Disputes freeze stake rather than releasing it, preventing operators from escaping accountability by queuing withdrawals and cancelling proposals.
- The committee cannot pay itself both halves by naming itself as victim; this is enforced at initiation.
- Challenge deadlines are snapshotted at initiation, protecting against admin shortening of in-flight windows.
- Dispute resolution period bounds committee power; anyone can expire unresolved disputes after 14 days.
- Settlement credits proceeds to avoid permanent freezes caused by unreceivable recipients.

**Section sources**
- [SigvaraStaking.sol:410-419](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L410-L419)
- [SigvaraStaking.sol:425-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L425-L443)
- [SigvaraStaking.sol:492-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L492-L506)
- [SigvaraStaking.sol:557-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L557-L591)
- [DisputeFreeze.t.sol:97-118](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L97-L118)
- [DisputeFreeze.t.sol:250-273](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/test/DisputeFreeze.t.sol#L250-L273)

### Demo Interface Behavior
The site demo illustrates the slash lifecycle:
- Initiating slash shows Suspended status and challenge deadline.
- Disputing keeps bond frozen and agent Suspended.
- Upholding slash results in burn and credited shares.
- Rejecting dispute reinstates agent and releases stake.
- Expiring dispute reinstates agent and releases stake.
- Executing slash after 7 days shows burn, victim, reporter shares, and terminal status.

**Section sources**
- [demo-page.js:154-166](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/site/assets/demo-page.js#L154-L166)
