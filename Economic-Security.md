# Economic Security

<cite>
**Referenced Files in This Document**
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [slash-drill.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md)
- [SigvaraStaking.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol)
- [SigvaraOracleBond.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol)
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
This document explains Sigvara’s economic security model: how stake and bonds back reputation claims, how misbehavior is punished, and how the system prevents operators from escaping accountability through withdrawals or exits. It covers two separate but complementary mechanisms:

- Agent staking: a slashable bond behind each agent identity that enables slashing when an operator makes false or harmful reputation claims.
- Oracle operator bonding: a performance bond for oracle participants that can be slashed for provably incorrect data or prolonged downtime, with demotion out of the active operator set if the bond falls below the required amount.

The design intentionally separates these paths so agent-level accountability and oracle-operator accountability are enforced independently.

## Project Structure
The economic security logic lives primarily in three contracts and supporting documentation:

- `SigvaraStaking.sol`: manages agent stake deposits, unbonding, slash proposals, dispute resolution, and slash execution.
- `SigvaraOracleBond.sol`: manages oracle operator bonds, admission, exit cooldowns, partial slashing, and active-set eligibility.
- `SigvaraReputation.sol`: stores and matures reputation scores, gates proposal rights on bonded oracles, and zeroes scores after slashing.
- `docs/reputation-model.md` and `docs/slash-drill.md` describe scoring incentives and provide an end-to-end slash drill.

```mermaid
graph TB
Staking["SigvaraStaking.sol"]
Bond["SigvaraOracleBond.sol"]
Reputation["SigvaraReputation.sol"]
Identity["SigvaraIdentity.sol"]
SVR["SVR Token (ERC-20)"]
Staking --> Identity
Staking --> Reputation
Staking --> SVR
Bond --> SVR
Reputation --> Identity
Reputation --> Bond
```

**Diagram sources**
- [SigvaraStaking.sol:11-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L121)
- [SigvaraOracleBond.sol:11-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L94)
- [SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)

**Section sources**
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L44)
- [SigvaraOracleBond.sol:11-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L45)
- [SigvaraReputation.sol:22-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L75)

## Core Components
- **Agent stake**: Operators deposit SVR to back an agent identity. The stake must meet a minimum to activate the agent. Stake remains slashable even while queued for withdrawal during the unbonding period.
- **Slash lifecycle**: A committee member initiates a slash; the agent is suspended; a challenge window opens; the operator may dispute; if undisputed, anyone can execute the slash. Execution burns half the stake and credits the other half to victim and reporter.
- **Dispute resolution**: Disputes freeze the stake and move the proposal into committee resolution. If the committee does not resolve within a bounded period, anyone can expire the dispute to unfreeze the bond.
- **Unbonding**: Withdrawals are queued and become claimable only after the unbonding period. During this time, they remain slashable.
- **Oracle operator bond**: Separate from agent stake. Operators post a bond, get admitted by governance, and can be partially slashed. Slashing can demote an operator below the required bond amount.
- **Reputation gating**: Only bonded agents can be scored. When an operator set is configured, only admitted bonded oracles may propose scores. Slashing zeros the agent’s reputation.

**Section sources**
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L44)
- [SigvaraStaking.sol:250-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L286-L429)
- [SigvaraStaking.sol:399-602](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L435-L709)
- [SigvaraOracleBond.sol:11-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L45)
- [SigvaraOracleBond.sol:136-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L205-L378)
- [SigvaraReputation.sol:22-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L75)
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L369-L557)

## Architecture Overview
The economic security architecture ties three layers together:

1. **Identity layer**: Determines whether an agent exists and its status (Active, PendingBond, Suspended, Slashed).
2. **Economic layer**: Holds collateral behind behavior.
   - Agent stake backs identity activity and reputation claims.
   - Oracle operator bond backs the correctness and availability of the oracle network.
3. **Reputation layer**: Stores scores proposed by authorized oracles, enforces maturity, and zeroes scores after slashing.

```mermaid
sequenceDiagram
participant Committee as "Committee"
participant Staking as "SigvaraStaking"
participant Identity as "SigvaraIdentity"
participant Operator as "Operator"
participant Reputation as "SigvaraReputation"
Committee->>Staking : "initiateSlash(didHash, victim, evidence)"
Staking->>Identity : "updateStatus(Suspended)"
Note over Staking,Identity : "Challenge window starts"
Operator->>Staking : "disputeSlash(didHash)"
Staking-->>Operator : "Proposal frozen"
Committee->>Staking : "resolveDispute(uphold)"
alt Uphold
Staking->>Staking : "_settleSlash()"
Staking->>Identity : "updateStatus(Slashed)"
Staking->>Reputation : "zeroReputation()"
else Reject
Staking->>Identity : "clearSlashSuspension()"
end
```

**Diagram sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L488)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L500-L566)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)
- [SigvaraReputation.sol:452-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L536-L557)

## Detailed Component Analysis

### Agent Staking and Slash Lifecycle
The staking contract implements a complete slash lifecycle:

- Deposit stake to activate or top up an agent.
- Queue withdrawals with an unbonding cooldown.
- Initiate a slash against an agent with evidence.
- Allow the operator to dispute, freezing the stake.
- Let the committee uphold or reject the dispute.
- Execute the slash after the challenge window if undisputed.
- Distribute proceeds: burn half, credit victim and reporter.

```mermaid
flowchart TD
Start(["Slash Entry"]) --> CheckPending{"Proposal already pending?"}
CheckPending --> |Yes| RevertPending["Revert: SlashAlreadyPending"]
CheckPending --> |No| CheckStake{"Total stake + queued > 0?"}
CheckStake --> |No| RevertNoStake["Revert: NoStake"]
CheckStake --> |Yes| CreateProposal["Create SlashProposal<br/>Snapshot challengeDeadline"]
CreateProposal --> SuspendAgent["Suspend agent in Identity"]
SuspendAgent --> WindowOpen["Challenge window open"]
WindowOpen --> Dispute{"Operator disputes?"}
Dispute --> |Yes| Freeze["Move to Disputed<br/>Freeze stake"]
Dispute --> |No| WaitWindow["Wait until challengeDeadline"]
Freeze --> Resolve{"Committee resolves?"}
Resolve --> |Uphold| Settle["_settleSlash()"]
Resolve --> |Reject| Drop["_dropProposal()"]
Resolve --> |Timeout| Expire["expireDispute()"]
WaitWindow --> Execute["executeSlash()"]
Execute --> Settle
Settle --> Burn["Burn 50%"]
Settle --> CreditVictim["Credit 25% to victim"]
Settle --> CreditReporter["Credit 25% to reporter"]
Settle --> MarkSlashed["Mark agent Slashed<br/>Zero reputation"]
Drop --> Restore["Restore Active if still bonded"]
Expire --> Drop
```

**Diagram sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L488)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L500-L566)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)

Key behaviors validated by tests:

- Deposits accumulate and can activate a PendingBond agent.
- Active agents cannot withdraw to zero; full exit requires suspension first.
- Queued withdrawals remain slashable; executing a slash sweeps both active and queued amounts.
- Disputes freeze stakes and keep the agent suspended.
- Early execution before the challenge window reverts.
- Slash proceeds are credited and must be claimed separately.

**Section sources**
- [SigvaraStaking.sol:250-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L286-L429)
- [SigvaraStaking.sol:399-602](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L435-L709)
- [SigvaraStaking.t.sol:116-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L116-L218)
- [SigvaraStaking.t.sol:229-429](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L229-L440)
- [SigvaraStaking.t.sol:435-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L446-L655)

### Unbonding Periods and Withdrawal Safety
Withdrawals are not instant:

- An operator queues a withdrawal amount.
- The amount becomes claimable only after `unbondingPeriod`.
- While queued, the amount remains slashable.
- A slash in progress blocks claiming.
- Admin parameters enforce minimum unbonding periods to prevent trivial escape windows.

```mermaid
flowchart TD
Init(["initiateWithdrawal"]) --> Validate["Check stake, operator,<br/>no pending slash,<br/>remaining >= minimum"]
Validate --> Queue["Queue unbondingAmount<br/>Set unbondingAt"]
Queue --> Wait["Wait unbondingPeriod"]
Wait --> ClaimCheck{"Slash pending?"}
ClaimCheck --> |Yes| BlockClaim["Block claim"]
ClaimCheck --> |No| Transfer["Transfer queued amount to operator"]
```

**Diagram sources**
- [SigvaraStaking.sol:307-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L343-L429)
- [SigvaraStaking.sol:613-637](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L721-L758)

**Section sources**
- [SigvaraStaking.sol:307-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L343-L429)
- [SigvaraStaking.sol:613-637](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L721-L758)
- [SigvaraStaking.t.sol:229-429](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L229-L440)

### Dispute Resolution and Recovery
When a slash is disputed:

- The proposal moves to Disputed.
- The stake remains frozen.
- The agent stays Suspended.
- The committee calls `resolveDispute` to uphold or drop the proposal.
- If the committee never resolves, anyone can call `expireDispute` after a fixed timeout.
- Dropping a proposal restores the agent to Active only if it still meets the minimum stake.

```mermaid
stateDiagram-v2
[*] --> Pending
Pending --> Disputed : "operator disputes"
Pending --> Executed : "challenge expires<br/>executeSlash"
Disputed --> Executed : "committee uphold"
Disputed --> Cancelled : "committee reject"
Disputed --> Cancelled : "timeout expireDispute"
Cancelled --> ActiveOrSuspended : "restore if bonded"
Executed --> Slashed : "agent terminal"
```

**Diagram sources**
- [SigvaraStaking.sol:455-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L500-L644)

**Section sources**
- [SigvaraStaking.sol:455-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L500-L644)
- [slash-drill.md:223-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L224-L256)

### Oracle Operator Bonds
The oracle bond registry is separate from agent staking:

- Operators deposit SVR to become Bonded.
- Governance admits Bonded operators into Active.
- Operators can initiate unbonding or be removed by governance.
- After the unbonding cooldown, operators withdraw their remaining bond.
- A slasher can partially slash an operator’s bond.
- If an Active operator’s bond drops below the required amount, it is demoted out of the active set.
- Bonds in the unbonding cooldown remain slashable.

```mermaid
classDiagram
class SigvaraOracleBond {
+depositBond(amount)
+admit(operator)
+initiateUnbond()
+withdrawBond()
+removeOperator(operator)
+slash(operator, amount)
+isActiveOperator(operator) bool
+bondOf(operator) uint256
}
class Operator {
+uint256 bond
+Status status
+uint256 unbondingAt
}
class Status {
<<enum>>
None
Bonded
Active
Exiting
}
SigvaraOracleBond --> Operator : "tracks"
Operator --> Status : "has"
```

**Diagram sources**
- [SigvaraOracleBond.sol:54-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L77-L94)
- [SigvaraOracleBond.sol:136-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L205-L378)
- [SigvaraOracleBond.sol:312-319](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L435-L447)

Test coverage confirms:

- Partial slashing transfers funds to the slash beneficiary.
- Slashing below the bond threshold demotes the operator.
- Slashing works during unbonding.
- Raising the bond requirement immediately affects incumbents via `isActiveOperator`.

**Section sources**
- [SigvaraOracleBond.sol:136-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L205-L378)
- [SigvaraOracleBond.sol:281-319](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L398-L447)
- [SigvaraOracleBond.t.sol:117-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L119-L163)
- [SigvaraOracleBond.t.sol:265-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L267-L302)

### Relationship Between Stake Amounts and Reputation Influence
Reputation influence is constrained by economic backing:

- Only agents with at least `minimumStake` can receive reputation updates.
- New agents start with no score and must post stake before any meaningful reputation can accrue.
- Maturity delays make earned reputation spendable gradually, preventing farm-and-cash-out strategies.
- Slashing zeros all reputation factors and marks the agent as Slashed, which is terminal.

```mermaid
flowchart TD
Register["Register agent"] --> PendingBond["Status: PendingBond"]
PendingBond --> Deposit["Deposit stake >= minimumStake"]
Deposit --> Active["Status: Active"]
Active --> ScorePropose["Oracle proposes score"]
ScorePropose --> Challenge["Challenge window"]
Challenge --> Finalize["Finalize score"]
Finalize --> Mature["Matured score climbs toward earned score"]
Mature --> Use["Consumers gate on getTotalScore"]
Active --> SlashRisk["Misbehavior risk"]
SlashRisk --> Slash["executeSlash()"]
Slash --> ZeroRep["zeroReputation()"]
Slash --> Terminal["Status: Slashed"]
```

**Diagram sources**
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L369-L557)
- [SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)
- [reputation-model.md:258-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L266-L323)

**Section sources**
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L369-L557)
- [SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)
- [reputation-model.md:258-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L266-L323)

### Penalty Structures and Slash Distribution
Slash penalties are designed to deter misbehavior and compensate harmed parties:

- Half of the slashable stake is burned.
- One quarter goes to the victim.
- One quarter goes to the reporter.
- The agent becomes Slashed and its reputation is zeroed.
- Both active stake and queued withdrawal are swept.

This distribution is enforced in settlement and verified by tests and the slash drill.

**Section sources**
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)
- [SigvaraStaking.t.sol:554-576](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L565-L587)
- [slash-drill.md:252-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L265-L290)

### Recovery Mechanisms
Recovery depends on the outcome of dispute resolution:

- If a slash is rejected or expired, the agent can return to Active only if it still holds enough stake.
- If the stake is below the minimum after a dropped proposal, the agent remains Suspended until the operator tops up.
- For oracle operators, topping up the bond can restore Active status without requiring a new admission.

**Section sources**
- [SigvaraStaking.sol:520-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L626-L644)
- [SigvaraOracleBond.sol:230-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L346-L378)
- [SigvaraOracleBond.t.sol:265-290](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L267-L292)

### Examples of Stake Management Operations
Representative operations include:

- Deposit stake to activate or increase backing.
- Initiate withdrawal to queue an amount for later claim.
- Claim withdrawal after the unbonding period.
- Initiate slash as a committee member.
- Dispute a slash as the operator.
- Resolve a dispute as the committee.
- Execute slash after the challenge window.
- Claim slash proceeds as victim or reporter.
- Deposit oracle bond and get admitted.
- Slash an oracle operator’s bond.
- Remove an operator or let them unbond.

These flows are exercised in the test suites and documented in the slash drill.

**Section sources**
- [SigvaraStaking.t.sol:116-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L116-L218)
- [SigvaraStaking.t.sol:229-429](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L229-L440)
- [SigvaraStaking.t.sol:435-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L446-L655)
- [SigvaraOracleBond.t.sol:66-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L68-L113)
- [SigvaraOracleBond.t.sol:117-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L119-L163)
- [slash-drill.md:200-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L201-L290)

### Slashing Scenarios
Common scenarios covered by implementation and tests:

- Undisputed slash executes after the challenge window.
- Operator disputes a slash, freezing the stake.
- Committee upholds or rejects a dispute.
- Committee fails to resolve; dispute expires.
- Operator tries to dodge slash by queuing entire stake; slash still initiable and sweeps queued funds.
- Active agent cannot drain stake to zero; full exit requires suspension.
- Oracle operator slashed below bond threshold is demoted.
- Oracle operator slashed during unbonding remains accountable.

**Section sources**
- [SigvaraStaking.t.sol:331-429](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L342-L440)
- [SigvaraStaking.t.sol:489-539](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L500-L550)
- [SigvaraOracleBond.t.sol:117-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L119-L163)

### Economic Attack Vectors Defended Against
The system defends against several attack patterns:

- **Farm-and-cash-out**: Reputation maturity and bond requirements make quick farming less profitable and more detectable.
- **Sybil wash trading**: Fee and success factors are capped per payer and decayed; external trust and propagation rely on independent standing.
- **Exit evasion**: Queued withdrawals remain slashable; slash initiation checks total stake including queued amounts.
- **Veto abuse**: Disputes freeze rather than cancel slashes; committee liveness is bounded by dispute expiration.
- **Admin manipulation**: Minimum challenge and unbonding periods prevent instant slashes or instant withdrawals.
- **Fee-on-transfer accounting attacks**: Deposits measure actual received balance delta rather than trusting caller-supplied amounts.

**Section sources**
- [SigvaraReputation.sol:98-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L110-L128)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)
- [SigvaraStaking.sol:102-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L104-L119)
- [SigvaraStaking.sol:307-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L343-L429)
- [SigvaraStaking.sol:415-419](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L451-L455)
- [SigvaraStaking.sol:613-637](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L721-L758)

## Dependency Analysis
The economic security contracts depend on each other and on shared roles:

- `SigvaraStaking` reads agent identity and calls reputation zeroing on slash.
- `SigvaraReputation` reads identity to validate scorable agents and optionally reads the operator bond registry to require bonded oracles.
- `SigvaraOracleBond` is optional for reputation proposals but essential for multi-oracle safety.
- All three use OpenZeppelin upgradeable access control and UUPS proxies.

```mermaid
graph LR
Staking["SigvaraStaking"] --> Identity["SigvaraIdentity"]
Staking --> Reputation["SigvaraReputation"]
Reputation --> Identity
Reputation --> Bond["SigvaraOracleBond"]
Bond --> SVR["SVR Token"]
Staking --> SVR
```

**Diagram sources**
- [SigvaraStaking.sol:11-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L121)
- [SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraOracleBond.sol:11-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L94)

**Section sources**
- [SigvaraStaking.sol:11-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L121)
- [SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraOracleBond.sol:11-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L94)

## Performance Considerations
- Slash settlement uses pull-based payouts for victim and reporter shares to avoid blocking settlement on recipient token behavior.
- Reputation maturity is computed on read, allowing scores to mature even if oracles stop proposing.
- Storage layout is append-only across upgrades to preserve live proxy mappings.
- Tests pin storage slots to detect accidental layout changes.
## Troubleshooting Guide
Common issues and their causes:

- **Cannot initiate slash**: Agent has no stake or slash already pending.
- **Cannot dispute slash**: Challenge window expired or caller is not the operator.
- **Cannot claim withdrawal**: Unbonding period not elapsed or slash is pending.
- **Cannot finalize reputation**: No pending score or challenge window still active.
- **Cannot propose reputation**: Agent not registered, slashed, or not bonded; oracle not admitted/bonded when operator set is configured.
- **Oracle operator not active**: Bond below required amount or not admitted.
- **Slash proceeds not received**: Proceeds are credited and must be claimed explicitly.

Operational guidance includes verifying roles, checking timestamps, and following the slash drill rehearsal before live action.

**Section sources**
- [SigvaraStaking.sol:167-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L173-L195)
- [SigvaraStaking.sol:307-393](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L343-L429)
- [SigvaraStaking.sol:405-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L566)
- [SigvaraReputation.sol:218-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L239-L260)
- [SigvaraReputation.sol:317-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L369-L557)
- [SigvaraOracleBond.sol:91-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L126-L145)
- [slash-drill.md:24-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L24-L41)

## Conclusion
Sigvara’s economic security model ties reputation to capital. Agent stakes and oracle operator bonds create real financial consequences for misbehavior. The slash lifecycle includes a challenge window, dispute freezing, committee resolution, and permissionless execution. Unbonding periods prevent immediate escape, and reputation maturity prevents rapid exploitation of newly built trust. Together, these mechanisms align operator incentives with honest behavior and protect consumers relying on reputation-gated decisions.
