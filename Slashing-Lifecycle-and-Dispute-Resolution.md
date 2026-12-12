# Slashing Lifecycle and Dispute Resolution

<cite>
**Referenced Files in This Document**
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [DisputeFreeze.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol)
- [SlashDrillFork.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillFork.t.sol)
- [slash-drill.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md)
- [demo-page.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/demo-page.js)
- [Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol)
- [0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)
- [0010-what-can-be-slashed.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md)
- [token.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md)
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
This document explains the slashing lifecycle and dispute resolution system implemented by the staking contract. It covers how a committee member initiates a slash, how the challenge period protects operators, how an operator disputes and freezes stake, how the admin rules on disputes and can veto a slash, how timeouts and lapses are handled, and how undisputed slashes are executed with token distribution. It also documents the SlashState state machine, security considerations around stake freezing, and complete workflow examples from initiation through execution or cancellation.

This page describes the contract on `main`. Arc testnet's staking contract has run it since 12 December 2026, when staking was redeployed on USDC from `f3e69fe`. The SVR staking proxy before it ran `4e8c56b` from 24 November, which brought the 10 day ceiling on the challenge period and the refusal of an admin as a victim (`VictimIsAdmin`) and of evidence over 256 bytes (`EvidenceTooLong`), and had had the admin ruling on disputes, the veto, the lapse and the re-file cooldown since 26 October 2026, the refusal of an uphold once the dispute can be expired (`DisputeResolutionExpired`, ADR 0005, decision 2) since 28 October, and the split that pays the committee nothing (ADR 0007) since 2 November. `test/SlashDrillFork.t.sol` rehearses that contract's behaviour, that split included, on a fork pinned to block 76939445, the last before the move, since the move took the committee's role there.

## Project Structure
The slashing logic is centralized in the staking contract and interacts with identity and reputation contracts. Tests and documentation provide end-to-end workflows and regression coverage for dispute-related edge cases.

```mermaid
graph TB
Committee["Committee Member"] --> Staking["SigvaraStaking<br/>initiateSlash / executeSlash / disputeSlash / resolveDispute / expireDispute"]
Operator["Agent Operator"] --> Staking
Admin["Admin<br/>resolveDispute / vetoSlash"] --> Staking
Identity["SigvaraIdentity"] <--> Staking
Reputation["SigvaraReputation"] <--> Staking
Token["Stake token (ERC20), USDC on Arc mainnet"] <--> Staking
```

**Diagram sources**
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [SigvaraStaking.sol:120-122](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L120-L122)

**Section sources**
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [Deploy.s.sol:59-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L59-L81)

## Core Components
- Slash proposal state machine: `SlashState` enum with None, Pending, Executed, Cancelled, Disputed.
- Slash proposal storage: reporter, victim, timestamps, evidence hash, challenge deadline snapshot, and dispute timestamp.
- Stake accounting: active stake plus queued withdrawal amount are both slashable.
- Who does what: the committee files and cancels; the admin rules on disputes and can veto; anyone can execute (while the reporter is still on the committee), expire a dispute, or lapse an unexecuted proposal.
- Time windows:
  - Challenge period: minimum 3 days, maximum 10 days; default 7 days.
  - Unbonding period: minimum 1 day, maximum 90 days; default 21 days.
  - Dispute resolution period: 14 days, the admin's window to rule before anyone may expire the dispute.
  - Execution period: 14 days after the challenge deadline, after which anyone may lapse a `Pending` proposal that nobody executed.
  - Re-file cooldown: one challenge period after any dropped proposal against the agent.
  - Rejected evidence: evidence the admin vetoed or ruled against is refused for that agent from then on (`EvidenceAlreadyRejected`).
- Settlement: 75% burned to `0xdead`, 25% credited to the victim, nothing to the reporter or any other committee member. Proceeds are claimable rather than pushed.

**Section sources**
- [SigvaraStaking.sol:74-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L74-L99)
- [SigvaraStaking.sol:124-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L124-L142)
- [SigvaraStaking.sol:823-842](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L823-L842)
- [SigvaraStaking.sol:766-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L766-L800)

## Architecture Overview
The slashing flow is permissioned at initiation but designed to avoid liveness dependence on the committee after filing.

```mermaid
sequenceDiagram
participant C as "Committee"
participant A as "Admin"
participant O as "Operator"
participant S as "SigvaraStaking"
participant I as "SigvaraIdentity"
participant R as "SigvaraReputation"
participant T as "Stake token"
C->>S : initiateSlash(didHash, victim, evidenceHash)
S->>I : updateStatus(Suspended)
Note over S : Store proposal with Pending state,<br/>snapshot challengeDeadline
O->>S : disputeSlash(didHash)
S->>S : set state=Disputed,<br/>record disputedAt
Note over S : Stake remains frozen
alt Admin upholds
Note over S : Upholding waits for the challenge deadline and ends when the dispute can be expired
A->>S : resolveDispute(didHash, true)
S->>S : _settleSlash()
S->>T : transfer(0xdead, 75%)
S->>S : credit victim 25%
S->>I : updateStatus(Slashed)
S->>R : zeroReputation()
else Admin rejects
A->>S : resolveDispute(didHash, false)
S->>S : _dropProposal()
S->>I : clearSlashSuspension or restore Active
end
Note over S : Anyone may call executeSlash after challenge window closes<br/>while the reporter still holds the committee role
```

**Diagram sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-569](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L569)
- [SigvaraStaking.sol:593-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L593-L628)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)

## Detailed Component Analysis

### What Can Be Slashed

The contract takes any `evidenceHash` bytes from the committee, up to 256 bytes (`MAX_EVIDENCE_BYTES`, on `main`), and does not say what a slash is for. [ADR 0010](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md) does. It is policy: nothing here is enforced on chain, and the committee and the admin are the check on it.

An agent slash has one size, so it is only for deliberate wrongdoing that a stranger can check from chain data or signatures:

| Ground | Violation | What proves it |
|---|---|---|
| A1 | Theft: moving a counterparty's funds beyond what it signed for. | The signed authorization, and the transaction that exceeds it. |
| A2 | Closed-loop wash trading: at least half of the payment volume counted toward the score in the last 90 days came from wallets the agent or its operator funded first, within two hops, or that sent the money back within 7 days. | The on-chain trail between the agent or operator and the payer. |
| A3 | Non-delivery: paid and neither delivered nor refunded, by 3 independent payers in 30 days, or one unrefunded loss of at least 25% of the agent's active stake (`getStake`, which leaves out an amount queued for withdrawal) when that payment settled, both in USDC ([ADR 0015](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0015-agent-stake-in-usdc.md)). Arc testnet has held the stake in USDC since 12 December 2026, so there a single loss paid in USDC, such as one on Base Sepolia, is weighed against the stake as on mainnet; for a loss paid in the faucet token, which has no price, only the three-payer test applies. Under [ADR 0011](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0011-who-rules-negative-outcomes.md) it can be filed only on payer negatives that counted, unrefunded, and the committee files it and the admin Safe rules as for any slash. The testnet operators have taken negatives since 11 November 2026, and none can count before its 7-day hold ends. ADR 0010 rests A3 on negatives that counted, rollout step 4 [0010-what-can-be-slashed.md:45-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md#L45-L47). Mainnet's operators do not take negatives yet, so there A3 waits until they do. | Payer-signed claims tied to settled payments, a deadline in signed terms, and no delivery proof from the agent during the challenge period. For a single loss, also the stake when the payment settled, which is published with the package. |
| A4 | Forged proof: submitting a forged signature or delivery record under the agent's own key. | The signature or hash fails to verify, and the submission is signed by the agent. |

A refund before the ruling cures A3, and only A3.

An operator's bond answers for fabricated evidence, which takes the whole bond, and for a score its own published evidence does not produce on replay, outside the divergence tolerance, which takes 10% for a first offence and the whole bond if repeated within 90 days. `rejectReputation` comes first. The contract gives an operator no window, so policy gives three days' public notice before any `slash()`.

Not slashable: running many agents, or a fleet that commits nothing above; a common funder, a graph pattern or a flag on its own; poor quality, late delivery, an outage or an honest bug; and, for operators, downtime or disagreement explained by timing. The bond costs a fleet like that capital and nothing more, and scoring has to do the rest.

The victim's 25% goes to one address. With several payers under A3 it is the largest unrefunded payer. Where nobody was harmed, the committee names `0xdead` and the credit stays locked in `claimable`.

After execution a slash cannot be undone. The admin may publish a finding that it was wrong, and the treasury may then return what the slash took to the operator who lost it, in USDC, since on mainnet an agent's stake and an oracle operator's bond are both USDC. That is not owed, is limited to the USDC the treasury holds, and never goes to a team-operated agent or oracle operator. The victim keeps its 25%, and an agent's operator starts a new DID from zero.

**Section sources**
- [0010-what-can-be-slashed.md:31-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md#L31-L47)
- [0010-what-can-be-slashed.md:49-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md#L49-L64)
- [0010-what-can-be-slashed.md:66-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md#L66-L78)
- [0010-what-can-be-slashed.md:80-89](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md#L80-L89)
- [0010-what-can-be-slashed.md:98-112](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md#L98-L112)
- [token.md:118-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L118-L126)

### initiateSlash
Purpose:
- Allow a committee member to file a slash against an agent.
- Validate roles, victim address, and stake availability.
- Store evidence hash and suspend the agent immediately.

Key validations and behaviors:
- Only callable by an account holding `SLASHING_COMMITTEE_ROLE`.
- On `main`, evidence longer than `MAX_EVIDENCE_BYTES` (256 bytes) is refused with `EvidenceTooLong`, before the other checks. ADR 0010's form, `sigvara/slash/v1;ground=A1;sha256=<hash of the package>`, takes about a hundred ([SigvaraStaking.sol:482-487](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L487), [0010-what-can-be-slashed.md:93-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md#L93-L96)).
- Victim cannot be the zero address.
- Victim cannot be the reporter (`VictimIsReporter`) or any other holder of `SLASHING_COMMITTEE_ROLE` (`VictimIsCommittee`), so no committee member is paid by a slash. An address that has left the committee can be named again. A holder of `DEFAULT_ADMIN_ROLE`, who rules on the dispute, cannot be named either (`VictimIsAdmin`).
- Slashable balance includes both active stake and queued withdrawal; if total is zero, revert.
- Prevents re-filing while a Pending or Disputed proposal exists.
- Refuses to file again until one challenge period has passed since the last dropped proposal against the agent (`SlashCooldownActive`).
- Refuses evidence the admin has already vetoed or ruled against for the agent (`EvidenceAlreadyRejected`), checked after the cooldown.
- Writes proposal state before external calls (CEI pattern).
- Stores evidence hash for auditability.
- Snapshots `challengeDeadline = block.timestamp + challengePeriod` so later admin changes do not move an in-flight window.
- Immediately suspends the agent via the identity registry.

Events:
- Emits `SlashInitiated` with didHash, reporter, victim, and timestamp.

Security notes:
- The committee takes no share of a slash and no member can be named as the victim, so the member who files is never paid by it (ADR 0007). A victim from outside the committee named in bad faith is what the operator's dispute and the admin's ruling are for.
- Checking total slashable stake blocks escape attempts using queued withdrawals.
- The re-file cooldown stops a file, cancel and file-again loop that would keep the agent suspended and its stake frozen for good. It leaves the operator a window to act, and a withdrawal queued in that window stays slashable. A withdrawal queued before the slash keeps the claim time it was given, so a cancel can release it inside that window; `cancelSlash`'s NatSpec says to let such a proposal run to execution or dispute rather than cancel it to re-file ([SigvaraStaking.sol:653-669](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L653-L669)).
- Rejected evidence is remembered per agent (`evidenceRejected`), so the committee cannot file the same package every period. It is a speed bump and not a wall, because the committee chooses the evidence bytes. With the launch figures (21 days of unbonding, a cooldown of one 7-day challenge period) a committee that files again as soon as the cooldown allows freezes a queued withdrawal each time, and only the admin's veto and a committee that does not act alone stop it. That is the trust placed in the committee and not a gap in the contract: a limit on refiling would only limit honest filings, since a hostile committee changes the evidence bytes (ADR 0005, decision 3). A proposal the committee cancelled, one that lapsed, and a dispute that expired unruled are not recorded, since none was ruled against.

**Section sources**
- [SigvaraStaking.sol:475-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L475-L541)
- [slash-drill.md:115-117](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L115-L117)

### Challenge Period Mechanism
Purpose:
- Protect operators from immediate slashing by providing a time window to dispute.

Mechanism:
- A challenge period begins when a slash is initiated.
- During this window, the agent is Suspended and its stake is frozen.
- After the window expires without a dispute, anyone may call `executeSlash`, as long as the reporter still holds `SLASHING_COMMITTEE_ROLE`. Once 14 days have passed since the deadline, anyone may instead lapse the proposal with `expireSlash`.
- Admin can change the global challenge period, but each proposal snapshots its own deadline at initiation.

Constraints:
- Minimum challenge period is 3 days.
- Maximum challenge period is 10 days, so a dispute filed on a slash's first day can still be upheld.
- Default deployment uses 7 days.
- A value outside the range is refused in the setter and in `initialize`.

**Section sources**
- [SigvaraStaking.sol:823-868](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L823-L868)
- [Deploy.s.sol:79-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L79-L81)
- [slash-drill.md:15-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L15-L18)

### disputeSlash
Purpose:
- Allow the operator to dispute a pending slash and move it to an admin ruling.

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
- [SigvaraStaking.sol:543-569](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L543-L569)
- [DisputeFreeze.t.sol:30-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L30-L42)
- [DisputeFreeze.t.sol:97-118](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L97-L118)

### resolveDispute
Purpose:
- Allow the admin to rule on a disputed slash. The committee files a slash and does not rule on it, so nobody is accuser, judge and payee at once.

Behavior:
- Only callable by an account holding `DEFAULT_ADMIN_ROLE`.
- Requires the proposal to be in Disputed state.
- If upheld, settles the slash exactly like an undisputed execution, but only once the challenge deadline fixed at filing has passed (`ChallengePeriodActive` before that). A dispute therefore never brings a slash forward: one disputed on the first day is upheld between the end of the challenge period and the dispute's expiry.
- On `main`, an uphold ends where the dispute does: once `DISPUTE_RESOLUTION_PERIOD` has passed since `disputedAt`, which is the second `expireDispute` stops refusing, it reverts with `DisputeResolutionExpired(didHash, expiredAt)`, so only dropping and expiry are left and the two never overlap. Without that bound the timeout was a race between an admin who ruled late and an operator who expired the dispute, and whoever landed first won it.
- If rejected, drops the proposal and reinstates the agent where possible. Dropping is open at any time.

Settlement vs drop:
- Uphold triggers `_settleSlash`, which burns 75%, credits 25% to the victim and nothing to the reporter, marks the agent Slashed, and zeroes reputation.
- Reject triggers `_dropProposal`, which clears the proposal and restores the agent’s status depending on stake level. On `main` the stake level is read through the identity registry's `stakeView` (`hasMinimumStake`), as `updateStatus` reads it, and an unset view counts as not bonded. It takes effect on a proxy when the proxy is upgraded to the implementation on `main` ([SigvaraStaking.sol:706-726](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L706-L726)).

**Section sources**
- [SigvaraStaking.sol:571-611](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L571-L611)
- [SigvaraStaking.sol:702-726](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L702-L726)
- [SigvaraStaking.sol:766-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L766-L800)

### expireDispute
Purpose:
- Provide a permissionless escape hatch if the admin never rules on a dispute.

Behavior:
- Callable by anyone once `DISPUTE_RESOLUTION_PERIOD` has elapsed since `disputedAt`.
- Drops the proposal and reinstates the agent similarly to rejection.
- Ensures an unruled dispute cannot freeze an operator’s bond indefinitely.

Constraints:
- Dispute resolution period is 14 days.
- On `main` a ruling to uphold is refused from that moment, so before day 14 only the admin can end a dispute in the committee's favour and after it only the expiry remains. An uphold opens at the challenge deadline and closes when the dispute can be expired, so `MAX_CHALLENGE_PERIOD` is 10 days, which leaves at least four days to rule on a dispute filed on the first day ([SigvaraStaking.sol:830-836](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L830-L836)). The launch period is 7 days.

**Section sources**
- [SigvaraStaking.sol:613-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L613-L628)
- [SigvaraStaking.sol:830-842](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L830-L842)
- [slash-drill.md:244-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L244-L257)

### vetoSlash and expireSlash
Two more ways a proposal ends without a slash.

- `vetoSlash(didHash)` is admin-only. It drops a `Pending` proposal, including one past its challenge deadline that nobody has executed yet, or a `Disputed` one, and emits `SlashVetoed` alongside `SlashCancelled`. The committee is trusted to file slashes. No member is paid by one, but the member who files names the victim that is credited a quarter of the bond, so a compromised or mistaken committee can still do harm by filing. The veto is the independent check inside the challenge period, and it needs no role grant, so it is usable in the middle of an incident.
- `expireSlash(didHash)` is permissionless. Once the challenge window has closed the operator can no longer dispute, so a `Pending` proposal that nobody executes or cancels would otherwise stay `Pending` for good, with the agent suspended and its withdrawals blocked. Anyone can drop it 14 days (`EXECUTION_PERIOD`) after its challenge deadline (`ExecutionPeriodActive` before then). Until it lapses it can still be executed by anyone.
- Both drop the proposal like any other: the agent is reinstated where it is still bonded, and the committee waits one challenge period before it can file against the agent again.

A legitimate slash therefore has to be executed within 14 days of its deadline, or anyone can lapse it, and it has to be filed again after the cooldown.

**Section sources**
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)

### executeSlash
Purpose:
- Execute a slash after the challenge period has elapsed without dispute.

Behavior:
- Permissionless: anyone may call it once the challenge window is closed. It stays open until someone lapses the proposal with `expireSlash`, which is possible 14 days after the deadline. From then a late execution and an expiry race, and whichever lands first stands ([docs/adr/0005-governance-and-emergency-powers.md:253-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md#L253-L255)).
- Validates that the proposal is still Pending and that the challenge deadline has passed.
- Refuses with `ReporterNotAuthorized` if the reporter no longer holds `SLASHING_COMMITTEE_ROLE`, checked after the window. Revoking a compromised member therefore defuses the proposals it filed that nobody had executed: any current member can `cancelSlash` them, anyone can lapse them with `expireSlash`, and the committee can file again after the cooldown. The admin's `resolveDispute` ruling does not depend on the reporter. `SigvaraReputation` applies the same rule to a pending score whose proposer has lost its role.
- Calls `_settleSlash` to distribute proceeds and finalize the slash.

Distribution:
- 75% burned to `0xdead`.
- 25% credited to victim.
- Nothing to the reporter or any other committee member.
- Agent marked Slashed; reputation zeroed.

**Section sources**
- [SigvaraStaking.sol:728-764](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L728-L764)
- [SigvaraStaking.sol:766-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L766-L800)
- [slash-drill.md:279-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L279-L307)

### Slash Keeper
Execution is permissionless, so nothing settles a slash unless someone calls `executeSlash`. `oracle/keeper.js` is that caller. Each run it reads `SlashInitiated` to learn which agents to watch, reads each proposal at chain time, simulates `executeSlash` so the contract's own rules decide, and only then sends. It waits 500 ms between log reads and retries a throttled read.

What it leaves alone, on purpose:
- It stops at the lapse, though the contract does not: `executeSlash` is still allowed until someone calls `expireSlash`, but past 14 days the keeper raises an alert instead.
- It never calls `expireSlash` or `expireDispute`, because each reinstates an agent.
- Live mode will not start without `KEEPER_SKIP_AGENTS`, even if it only says `none`, and a listed agent is not executed.
- A proposal that fails the simulation sends nothing. One whose reporter has left the committee (`ReporterNotAuthorized`), or any other refusal, raises an alert. One someone has just settled or dropped (`NoActivePendingSlash`) does not, and the next run forgets it.

A dispute raises `A slash was disputed and needs a ruling` once, when it is first seen. Every alert about an agent's slash ends with that slash: once it is settled or dropped the keeper forgets them, so a slash filed against the same agent later raises its own alerts, a second dispute included. An execution is saved to the state file as soon as it confirms, so a run that fails after it does not later report that slash as executed by someone else ([keeper.js:68-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L68-L72), [keeper.js:128-133](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L128-L133), [keeper.js:159-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L159-L183), [keeper.js:257-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L257-L265)).

Two run on separate hosts with separate keys, the primary with no grace and the backup with an hour (`KEEPER_GRACE_SECONDS`), so the primary goes first. Neither key holds a role. `scripts/check-live.mjs services` watches the outcome from outside them: it fails when a Pending slash is more than six hours past its deadline, unless it is held on purpose, and when a wallet under `wallets` in `deployments/5042002.json`, each keeper included, is under its floor.

Both have been live on Arc testnet since 5 November 2026, funded with 20 USDC each, with alerts on, and on 19 November 2026 the primary keeper executed its first slash, against one of the simulation's ring agents, in [this transaction](https://explorer.testnet.arc.io/tx/0x801de41e50e7113b23c942265feea145d56f53cae6d8f483c85f9c2d14633337).

**Section sources**
- [oracle/keeper.js:3-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L3-L30)
- [oracle/keeper.js:65-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L65-L67)
- [oracle/keeper.js:85-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L85-L100)
- [oracle/keeper.js:228-272](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L228-L272)
- [oracle/keeper.js:342-343](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L342-L343)
- [scripts/check-live.mjs:47-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L47-L52)
- [scripts/check-live.mjs:290-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L290-L304)
- [scripts/check-live.mjs:345-366](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L345-L366)
- [deployments/5042002.json:12-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/deployments/5042002.json#L12-L33)
- [docs/operations-runbook.md:768-848](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L768-L848)

### Settlement Process and Token Distribution
Settlement details:
- Sweeps both active stake and queued withdrawal into the slashed amount.
- Zeros stake fields and sets proposal state to Executed.
- Computes shares: a quarter to the victim and the remainder burned (the burn absorbs rounding dust).
- Credits the victim's balance instead of pushing tokens, preventing recipient blocklists from permanently freezing the bond.
- Burns the 75% share by transferring to `0xdead`, an unowned address that cannot refuse a standard transfer.
- Updates agent status to Slashed and zeros reputation.

Claiming proceeds:
- Victims call `claimSlashProceeds` to receive their credited amounts. A reporter's credit left from the earlier split stays claimable the same way.

**Section sources**
- [SigvaraStaking.sol:766-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L766-L811)
- [DisputeFreeze.t.sol:205-249](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L205-L249)

### SlashState Enum Transitions and State Machine Logic
States:
- None: no active proposal.
- Pending: slash initiated, awaiting challenge window close or dispute.
- Disputed: operator disputed within challenge window; awaiting the admin's ruling or timeout.
- Executed: slash settled; stake burned and distributed; agent Slashed.
- Cancelled: proposal dropped; agent reinstated where appropriate.

Transitions:
- None → Pending: `initiateSlash`.
- Pending → Disputed: `disputeSlash`.
- Pending → Executed: `executeSlash`.
- Disputed → Executed: `resolveDispute(uphold=true)`.
- Disputed → Cancelled: `resolveDispute(uphold=false)`, `vetoSlash` or `expireDispute`.
- Pending → Cancelled: `cancelSlash`, `vetoSlash` or `expireSlash`.

```mermaid
stateDiagram-v2
[*] --> None
None --> Pending : "initiateSlash"
Pending --> Disputed : "disputeSlash"
Pending --> Executed : "executeSlash"
Disputed --> Executed : "resolveDispute(uphold=true)"
Disputed --> Cancelled : "resolveDispute(uphold=false)"
Disputed --> Cancelled : "expireDispute"
Disputed --> Cancelled : "vetoSlash"
Pending --> Cancelled : "cancelSlash"
Pending --> Cancelled : "vetoSlash"
Pending --> Cancelled : "expireSlash"
Executed --> [*]
Cancelled --> [*]
```

**Diagram sources**
- [SigvaraStaking.sol:74-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L74-L99)
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-569](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L569)
- [SigvaraStaking.sol:593-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L593-L628)
- [SigvaraStaking.sol:665-726](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L665-L726)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)

### Complete Slash Workflow Examples

#### Example 1: Undisputed Slash Through Execution
- Committee files slash; agent becomes Suspended; proposal enters Pending.
- Challenge period elapses without dispute.
- Any user executes slash; stake is swept, 75% burned, 25% credited to victim, nothing to the reporter; agent becomes Slashed; reputation zeroed.

Verification points:
- Proposal state transitions from Pending to Executed.
- Stake becomes zero.
- Burn increases by three quarters of the stake.
- The victim's claimable balance holds the other quarter; the reporter's does not change.

**Section sources**
- [SlashDrillFork.t.sol:93-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillFork.t.sol#L93-L164)
- [slash-drill.md:209-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L209-L307)

#### Example 2: Dispute Upheld by the Admin
- Committee files slash; operator disputes within challenge window; proposal becomes Disputed; stake remains frozen.
- Admin resolves with uphold once the challenge deadline has passed (and before the dispute can be expired); settlement occurs identically to undisputed execution.

Verification points:
- Stake becomes zero.
- Victim credited quarter of stake.
- Reporter credited nothing.
- Agent becomes Slashed.

**Section sources**
- [SlashDrillFork.t.sol:186-210](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillFork.t.sol#L186-L210)
- [DisputeFreeze.t.sol:133-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L133-L153)

#### Example 3: Dispute Rejected by the Admin
- Committee files slash; operator disputes; admin rejects.
- Proposal cancelled; agent reinstated; stake remains intact; withdrawals work again.

Verification points:
- Stake unchanged.
- Agent status restored to Active if it is still bonded; otherwise it stays Suspended with the slash lock cleared.
- Withdrawals permitted.

**Section sources**
- [DisputeFreeze.t.sol:155-170](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L155-L170)
- [SlashDrillFork.t.sol:212-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillFork.t.sol#L212-L246)

#### Example 4: Expired Dispute Timeout
- Committee files slash; operator disputes; the admin never rules.
- After 14 days, anyone expires the dispute; proposal cancelled; agent reinstated; stake released.

Verification points:
- Agent becomes Active.
- Stake remains intact.
- No further action required from committee.

**Section sources**
- [DisputeFreeze.t.sol:172-189](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L172-L189)
- [slash-drill.md:244-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L244-L257)

#### Example 5: Queued Withdrawal Escape Attempt
- Operator queues withdrawal; committee files slash; challenge period elapses; slash executes.
- Both active stake and queued withdrawal are swept; queued withdrawal does not escape.

Verification points:
- Claimable victim share equals quarter of original total stake.
- Queued withdrawal amount becomes zero.

**Section sources**
- [SlashDrillFork.t.sol:248-278](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillFork.t.sol#L248-L278)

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
Staking --> Token["IERC20 stake token"]
Staking --> Access["AccessControlUpgradeable"]
```

**Diagram sources**
- [SigvaraStaking.sol:4-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L4-L12)
- [SigvaraStaking.sol:120-122](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L120-L122)

**Section sources**
- [SigvaraStaking.sol:4-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L4-L12)
- [SigvaraStaking.sol:120-122](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L120-L122)

## Performance Considerations
- Settlement avoids repeated external calls by crediting proceeds rather than pushing tokens to potentially blocklist recipients.
- Burning the 75% share is the only inline transfer, targeting an unowned address that cannot reject transfers.
- Snapshotting challenge deadlines prevents admin manipulation of in-flight windows.
- Reading live stake plus queued withdrawal ensures accurate slash accounting even during unbonding.
## Troubleshooting Guide
Common issues and diagnostics:
- Early execution attempt: reverts with challenge period active; wait until after the deadline.
- Dispute after challenge window: reverts with challenge period expired; cannot dispute late.
- Dispute by non-operator: reverts with not operator; ensure caller matches registered operator.
- Dispute while already disputed, or with no pending proposal: reverts with no active pending slash; only a Pending proposal can be disputed. Filing a new proposal while one is Pending or Disputed reverts with slash already pending.
- Admin resolving non-disputed slash: reverts with slash not disputed; ensure proposal is Disputed.
- Upholding a dispute before the challenge deadline: reverts with challenge period active; wait for the deadline. Dropping is open at any time.
- Expiring dispute too early: reverts with dispute resolution active; wait until 14 days after disputedAt.
- Lapsing a pending slash too early: reverts with execution period active; wait until 14 days after the challenge deadline.
- Filing against an agent again too soon: reverts with slash cooldown active; wait one challenge period after the last dropped proposal.
- Filing evidence the admin already rejected for the agent: reverts with evidence already rejected; file new evidence.
- Executing a slash whose reporter has left the committee: reverts with reporter not authorized; a current member can cancel it, or anyone can lapse it 14 days after its deadline.
- Claiming nothing: reverts with nothing claimable; ensure settlement credited proceeds.
- Blocklisted victim receiving token: settlement succeeds because proceeds are credited; only the victim’s claim may fail.

Operational checks:
- Verify committee role holds before filing.
- Confirm target agent is not the demo agent in drills.
- Record challenge deadline and dispute timestamps for audits.
- Keep a keeper running that executes a slash as soon as its window closes: execution is permissionless, so nothing happens unless someone calls it, and a slash not executed within 14 days of its deadline can be lapsed by anyone and has to be filed again. See [Slash Keeper](#slash-keeper). A slash that must be left alone has to be on `KEEPER_SKIP_AGENTS` on every keeper before its window closes.
- Before revoking a committee address, execute or cancel the proposals it filed that are ripe.
- Use fork tests to rehearse the full path against live wiring.
- On Arc testnet, `scripts/slash-drill-adversarial.sh` runs the adversarial drill, one subcommand per signer. A guard (a call that must revert) prints the error the contract gave, or `GUARD DID NOT FIRE`, or `GUARD INCONCLUSIVE` with the RPC's error when the call failed without reverting, which says nothing about the guard. A state read that fails prints `READ_FAILED`, never a state, and a step that would send a transaction stops on it. `operator-setup` and `admin-day0` skip what is already on chain, so a run that stopped part way can be run again ([slash-drill-adversarial.sh:18-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/slash-drill-adversarial.sh#L18-L21), [slash-drill-adversarial.sh:58-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/slash-drill-adversarial.sh#L58-L66), [slash-drill-adversarial.sh:84-110](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/slash-drill-adversarial.sh#L84-L110), [slash-drill-adversarial.sh:122-152](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/slash-drill-adversarial.sh#L122-L152), [slash-drill-adversarial.sh:191-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/slash-drill-adversarial.sh#L191-L205)).

**Section sources**
- [SigvaraStaking.sol:189-222](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L189-L222)
- [slash-drill.md:272-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L272-L307)
- [DisputeFreeze.t.sol:205-249](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L205-L249)

## Conclusion
The slashing lifecycle enforces accountability through a structured process: committee-initiated proposals, a protected challenge window, operator dispute rights with stake freezing, an admin ruling with a veto, and permissionless execution after the window. Settlement distributes proceeds fairly and securely, marking agents terminal and zeroing reputation. The state machine and safeguards prevent abuse, including escape attempts via queued withdrawals and indefinite freezes. Tests and documentation demonstrate end-to-end correctness and provide operational guidance for safe execution.
## Appendices

### Security Considerations Around Stake Freezing and Dispute Abuse Prevention
- Disputes freeze stake rather than releasing it, preventing operators from escaping accountability by queuing withdrawals and cancelling proposals.
- No committee member is paid by a slash: the reporter takes no share, and neither the reporter nor any other member can be named as the victim. The victim rule is enforced at initiation.
- Challenge deadlines are snapshotted at initiation, protecting against admin shortening of in-flight windows.
- Dispute resolution period bounds the freeze; anyone can expire unruled disputes after 14 days.
- The committee files and the admin rules, so no single key is accuser, judge and payee at once. A dispute can never bring a slash forward, because an upheld ruling waits for the challenge deadline.
- The admin can veto a pending or disputed proposal, and anyone can lapse a proposal that nobody executes once 14 days have passed since its deadline, so a bond is never frozen for good by silence.
- After any drop the committee waits one challenge period before it can file against the same agent again, and evidence the admin ruled against is refused for that agent.
- Revoking a committee member also stops what it had already filed from being executed, so a compromised key is defused with one transaction instead of one veto per agent.
- Settlement credits proceeds to avoid permanent freezes caused by unreceivable recipients.

**Section sources**
- [SigvaraStaking.sol:488-500](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L488-L500)
- [SigvaraStaking.sol:523-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L523-L541)
- [SigvaraStaking.sol:613-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L613-L628)
- [SigvaraStaking.sol:766-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L766-L800)
- [DisputeFreeze.t.sol:97-118](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L97-L118)
- [DisputeFreeze.t.sol:251-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/DisputeFreeze.t.sol#L251-L274)

### Demo Interface Behavior
The site demo illustrates the slash lifecycle with a simulated chain that follows the bond and slash rules on main. It leaves out score maturity, the per-payer fee cap and the PendingBond step. It files a slash without evidence and never rotates the committee or changes a parameter, so it does not exercise the rule that refuses evidence the admin rejected, the reporter check at execution, or the fixed claim time of a queued withdrawal.
- Initiating a slash shows Suspended status and the challenge deadline.
- Disputing keeps the bond frozen and the agent Suspended.
- The admin upholds or rejects. Upholding is refused until the challenge deadline, so the clock has to be advanced first; the upheld slash then burns and credits the shares. Rejecting reinstates the agent and releases the stake.
- The admin can veto a pending or disputed proposal, and the committee can cancel a pending one. Either starts a one challenge period cooldown before the committee can file again.
- Expiring an unresolved dispute, or expiring an unexecuted slash 14 days after its deadline, reinstates the agent and releases the stake.
- Executing a slash after 7 days shows the 75% burn and the victim's 25%, notes that the reporter takes nothing, and shows the terminal status.

**Section sources**
- [demo-page.js:169-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/demo-page.js#L169-L184)
- [demo.js:280-401](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/demo.js#L280-L401)
