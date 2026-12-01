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

## Introduction
This document explains Sigvara’s economic security model: how stake and bonds back reputation claims, how misbehavior is punished, and how the system prevents operators from escaping accountability through withdrawals or exits. It covers two separate but complementary mechanisms:

- Agent staking: a slashable bond behind each agent identity that enables slashing when an operator makes false or harmful reputation claims.
- Oracle operator bonding: a performance bond for oracle participants that can be slashed for provably incorrect data but not for downtime, with demotion out of the active operator set if the bond falls below the required amount.

The design intentionally separates these paths so agent-level accountability and oracle-operator accountability are enforced independently.

This page describes the contracts on `main`. The Arc testnet proxies run these contracts as of `4e8c56b`: identity and reputation since their upgrades to `949cc17` on 16 November 2026, the oracle bond since its upgrade to `44ff8e8` on 10 November, and staking since its upgrade to `4e8c56b` on 24 November, once the slash drill had ended (tag `arc-testnet-2026-11-24`). That upgrade brought the 10 day ceiling on the challenge period and the refusal of the admin as a slash's victim, of a withdrawal of zero and of slash evidence over 256 bytes. They keep the role administrators written by the September initialisation, so the timelocked grants described below do not apply there and the admin still grants the slasher, committee and staking-core roles.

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
SVR["Bond token (USDC on Arc mainnet)"]
Staking --> Identity
Staking --> Reputation
Staking --> StakeToken["Stake token (USDC on Arc mainnet)"]
Bond --> SVR
Reputation --> Identity
Reputation --> Bond
```

**Diagram sources**
- [SigvaraStaking.sol:12-122](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L122)
- [SigvaraOracleBond.sol:14-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L99)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)

**Section sources**
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)

## Core Components
- **Agent stake**: Operators deposit the stake token (USDC on Arc mainnet, the faucet SVRToken on Arc testnet) to back an agent identity. The stake must meet a minimum to activate the agent. Stake remains slashable even while queued for withdrawal during the unbonding period.
- **Slash lifecycle**: A committee member initiates a slash; the agent is suspended; a challenge window opens; the operator may dispute; if undisputed, anyone can execute the slash. Execution burns three quarters of the stake and credits the remaining quarter to the victim; the committee takes nothing. The admin can veto a proposal at any point, and one that nobody executes can be lapsed by anyone 14 days after its deadline. Two slash keepers execute a slash that falls due; as of 5 November 2026 both are live on Arc testnet and have not yet had one to execute ([keeper.js:3-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L3-L27), [operations-runbook.md:831-832](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L831-L832)).
- **Dispute resolution**: Disputes freeze the stake and move the proposal to an admin ruling. If the admin does not rule within a bounded period, anyone can expire the dispute to unfreeze the bond.
- **Unbonding**: Withdrawals are queued and become claimable only after the unbonding period. During this time, they remain slashable.
- **Oracle operator bond**: Separate from agent stake. Operators post a bond, get admitted by governance, and can be partially slashed. Slashing can demote an operator below the required bond amount. An operator can name a signer, so the key that signs scores need not be the key that holds the bond.
- **Reputation gating**: Only bonded agents can be scored. When an operator set is configured, only admitted bonded oracles, or the signers they have named, may propose scores. Slashing zeros the agent’s reputation.

**Section sources**
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [SigvaraStaking.sol:313-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L313-L469)
- [SigvaraStaking.sol:475-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L475-L811)
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)
- [SigvaraOracleBond.sol:235-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L235-L442)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
- [SigvaraReputation.sol:375-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L593)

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
participant Admin as "Admin"
participant Staking as "SigvaraStaking"
participant Identity as "SigvaraIdentity"
participant Operator as "Operator"
participant Reputation as "SigvaraReputation"
Committee->>Staking : "initiateSlash(didHash, victim, evidence)"
Staking->>Identity : "updateStatus(Suspended)"
Note over Staking,Identity : "Challenge window starts"
Operator->>Staking : "disputeSlash(didHash)"
Staking-->>Operator : "Proposal frozen"
Admin->>Staking : "resolveDispute(uphold)"
alt Uphold
Staking->>Staking : "_settleSlash()"
Staking->>Identity : "updateStatus(Slashed)"
Staking->>Reputation : "zeroReputation()"
else Reject
Staking->>Identity : "clearSlashSuspension()"
end
```

**Diagram sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)
- [SigvaraReputation.sol:572-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L572-L593)

## Detailed Component Analysis

### Agent Staking and Slash Lifecycle
The staking contract implements a complete slash lifecycle:

- Deposit stake to activate or top up an agent.
- Queue withdrawals with an unbonding cooldown.
- Initiate a slash against an agent with evidence.
- Allow the operator to dispute, freezing the stake.
- Let the admin uphold (once the challenge deadline has passed, and on `main` before the dispute can be expired) or reject the dispute.
- Let the admin veto a pending or disputed proposal, and let anyone lapse one that nobody executes.
- Execute the slash after the challenge window if undisputed.
- Distribute proceeds: burn 75%, credit 25% to the victim.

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
Freeze --> Resolve{"Admin rules?"}
Resolve --> |Uphold| Settle["_settleSlash()"]
Resolve --> |Reject| Drop["_dropProposal()"]
Resolve --> |Timeout| Expire["expireDispute()"]
WaitWindow --> Execute["executeSlash()"]
Execute --> Settle
Settle --> Burn["Burn 75%"]
Settle --> CreditVictim["Credit 25% to victim"]
Settle --> MarkSlashed["Mark agent Slashed<br/>Zero reputation"]
Drop --> Restore["Restore Active if still bonded"]
Expire --> Drop
```

**Diagram sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)

Key behaviors validated by tests:

- Deposits accumulate and can activate a PendingBond agent.
- Active agents cannot withdraw to zero; full exit requires suspension first.
- Queued withdrawals remain slashable; executing a slash sweeps both active and queued amounts.
- Disputes freeze stakes and keep the agent suspended.
- Early execution before the challenge window reverts.
- Slash proceeds are credited and must be claimed separately.

**Section sources**
- [SigvaraStaking.sol:313-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L313-L469)
- [SigvaraStaking.sol:475-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L475-L811)
- [SigvaraStaking.t.sol:123-225](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L123-L225)
- [SigvaraStaking.t.sol:236-447](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L236-L447)
- [SigvaraStaking.t.sol:453-724](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L453-L724)

### Unbonding Periods and Withdrawal Safety
Withdrawals are not instant:

- An operator queues a withdrawal amount.
- The amount becomes claimable only after `unbondingPeriod`.
- While queued, the amount remains slashable.
- A slash in progress blocks claiming.
- Admin parameters enforce minimum unbonding periods to prevent trivial escape windows, and a maximum (90 days) so one value cannot lock every queued exit.

```mermaid
flowchart TD
Init(["initiateWithdrawal"]) --> Validate["Check stake, nonzero amount,<br/>operator, no pending slash,<br/>remaining >= minimum"]
Validate --> Queue["Queue unbondingAmount<br/>Set unbondingAt"]
Queue --> Wait["Wait unbondingPeriod"]
Wait --> ClaimCheck{"Slash pending?"}
ClaimCheck --> |Yes| BlockClaim["Block claim"]
ClaimCheck --> |No| Transfer["Transfer queued amount to operator"]
```

**Diagram sources**
- [SigvaraStaking.sol:371-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L371-L469)
- [SigvaraStaking.sol:823-876](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L823-L876)

**Section sources**
- [SigvaraStaking.sol:371-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L371-L469)
- [SigvaraStaking.sol:823-876](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L823-L876)
- [SigvaraStaking.t.sol:236-447](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L236-L447)

### Dispute Resolution and Recovery
When a slash is disputed:

- The proposal moves to Disputed.
- The stake remains frozen.
- The agent stays Suspended.
- The admin calls `resolveDispute` to uphold or drop the proposal. Upholding waits for the challenge deadline and, on `main`, ends when the dispute can be expired; dropping is open at any time.
- If the admin never rules, anyone can call `expireDispute` after a fixed timeout.
- The admin can also `vetoSlash` a pending or disputed proposal, and anyone can `expireSlash` a pending one 14 days after its deadline.
- Dropping a proposal restores the agent to Active only if it still meets the minimum stake, and the committee then waits one challenge period before it can file against the agent again.

```mermaid
stateDiagram-v2
[*] --> Pending
Pending --> Disputed : "operator disputes"
Pending --> Executed : "challenge expires<br/>executeSlash"
Pending --> Cancelled : "cancelSlash, vetoSlash<br/>or expireSlash"
Disputed --> Executed : "admin uphold"
Disputed --> Cancelled : "admin reject or vetoSlash"
Disputed --> Cancelled : "timeout expireDispute"
Cancelled --> ActiveOrSuspended : "restore if bonded"
Executed --> Slashed : "agent terminal"
```

**Diagram sources**
- [SigvaraStaking.sol:553-726](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L726)

**Section sources**
- [SigvaraStaking.sol:553-726](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L726)
- [slash-drill.md:230-270](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L230-L270)

### Oracle Operator Bonds
The oracle bond registry is separate from agent staking:

- Operators deposit the bond token (USDC on Arc mainnet, the faucet SVRToken on Arc testnet) to become Bonded.
- Governance admits Bonded operators into Active.
- Operators can initiate unbonding or be removed by governance.
- After the unbonding cooldown, operators withdraw their remaining bond. The cooldown's end is fixed when the operator starts to leave, so a later change to the period does not move it.
- A slasher can partially slash an operator’s bond.
- If an Active operator’s bond drops below the required amount, it is demoted out of the active set.
- Bonds in the unbonding cooldown remain slashable.
- An Active operator can name one signer; the signer answers for it in `isActiveOperator` but cannot start an unbond or withdraw the bond, and the operator can clear it at once.
- The slasher role is granted through the timelock and can never be held by the slash beneficiary.

```mermaid
classDiagram
class SigvaraOracleBond {
+depositBond(amount)
+admit(operator)
+initiateUnbond()
+withdrawBond()
+setSigner(signer)
+clearSigner()
+releaseSigner()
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
- [SigvaraOracleBond.sol:79-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L79-L99)
- [SigvaraOracleBond.sol:235-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L235-L442)
- [SigvaraOracleBond.sol:502-514](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L502-L514)

Test coverage confirms:

- Partial slashing transfers funds to the slash beneficiary, which on mainnet is the treasury timelock: nothing leaves it without 48 hours of notice.
- Slashing below the bond threshold demotes the operator.
- Slashing works during unbonding.
- Raising the bond requirement immediately affects incumbents via `isActiveOperator`.

**Section sources**
- [SigvaraOracleBond.sol:235-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L235-L442)
- [SigvaraOracleBond.sol:462-514](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L462-L514)
- [SigvaraOracleBond.t.sol:119-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L119-L163)
- [SigvaraOracleBond.t.sol:267-302](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L267-L302)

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
- [SigvaraReputation.sol:375-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L593)
- [SigvaraReputation.sol:656-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L656-L667)
- [SigvaraReputation.sol:732-805](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L805)
- [reputation-model.md:330-389](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L330-L389)

**Section sources**
- [SigvaraReputation.sol:375-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L593)
- [SigvaraReputation.sol:656-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L656-L667)
- [SigvaraReputation.sol:732-805](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L805)
- [reputation-model.md:330-389](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L330-L389)

### Penalty Structures and Slash Distribution
Slash penalties are designed to deter misbehavior and compensate harmed parties:

- Three quarters of the slashable stake is burned.
- One quarter goes to the victim.
- The reporter, like every other committee member, gets nothing (ADR 0007).
- What can be slashed is policy, listed in [ADR 0010](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md). A fleet of agents that breaks none of its rules is not slashable, so the bond costs that fleet capital and scoring has to do the rest.
- The agent becomes Slashed and its reputation is zeroed.
- Both active stake and queued withdrawal are swept.

This distribution is enforced in settlement and checked by tests, including `test/SlashDrillFork.t.sol` against the live testnet deployment. The slash drill of 3 October 2026 ran on the earlier split: 50% burned, 25% to the victim and 25% to the reporter.

**Section sources**
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)
- [SigvaraStaking.t.sol:635-657](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L635-L657)
- [slash-drill.md:279-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L279-L307)

### Recovery Mechanisms
Recovery depends on the outcome of dispute resolution:

- If a slash is rejected or expired, the agent can return to Active only if it still holds enough stake.
- If the stake is below the minimum after a dropped proposal, the agent remains Suspended until the operator tops up.
- For oracle operators, topping up the bond restores an operator that is still Active but below a raised requirement, without a new admission. One demoted to Bonded by a slash must top up and be admitted again.

**Section sources**
- [SigvaraStaking.sol:702-726](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L702-L726)
- [SigvaraOracleBond.sol:408-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L408-L442)
- [SigvaraOracleBond.t.sol:267-292](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L267-L292)

### Examples of Stake Management Operations
Representative operations include:

- Deposit stake to activate or increase backing.
- Initiate withdrawal to queue an amount for later claim.
- Claim withdrawal after the unbonding period.
- Initiate slash as a committee member.
- Dispute a slash as the operator.
- Resolve a dispute as the admin.
- Execute slash after the challenge window.
- Claim slash proceeds as the victim.
- Deposit oracle bond and get admitted.
- Slash an oracle operator’s bond.
- Remove an operator or let them unbond.

These flows are exercised in the test suites and documented in the slash drill. The adversarial drill took the dispute, veto, expiry and re-file paths through on the live Arc testnet deployment from 3 to 24 November 2026, rehearsed first by `test/SlashDrillAdversarialFork.t.sol` against a fork of it ([SlashDrillAdversarialFork.t.sol:64-179](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SlashDrillAdversarialFork.t.sol#L64-L179), [slash-drill.md:335-351](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L335-L351)).

**Section sources**
- [SigvaraStaking.t.sol:123-225](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L123-L225)
- [SigvaraStaking.t.sol:236-447](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L236-L447)
- [SigvaraStaking.t.sol:453-724](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L453-L724)
- [SigvaraOracleBond.t.sol:68-113](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L68-L113)
- [SigvaraOracleBond.t.sol:119-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L119-L163)
- [slash-drill.md:207-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L207-L307)

### Slashing Scenarios
Common scenarios covered by implementation and tests:

- Undisputed slash executes after the challenge window.
- Operator disputes a slash, freezing the stake.
- Admin upholds or rejects a dispute.
- Admin does not rule; dispute expires.
- Admin vetoes a pending slash, or nobody executes it and anyone lapses it after 14 days.
- Operator tries to dodge slash by queuing entire stake; slash still initiable and sweeps queued funds.
- Active agent cannot drain stake to zero; full exit requires suspension.
- Oracle operator slashed below bond threshold is demoted.
- Oracle operator slashed during unbonding remains accountable.

**Section sources**
- [SigvaraStaking.t.sol:349-447](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L349-L447)
- [SigvaraStaking.t.sol:570-620](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraStaking.t.sol#L570-L620)
- [SigvaraOracleBond.t.sol:119-163](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L119-L163)

### Economic Attack Vectors Defended Against
The system defends against several attack patterns:

- **Farm-and-cash-out**: Reputation maturity and bond requirements make quick farming less profitable and more detectable.
- **Sybil wash trading**: Fee and success factors are capped per payer and decayed; external trust and propagation rely on independent standing.
- **Exit evasion**: Queued withdrawals remain slashable; slash initiation checks total stake including queued amounts.
- **Veto abuse**: Disputes freeze rather than cancel slashes; the freeze is bounded by dispute expiration and by the lapse of an unexecuted proposal.
- **Admin manipulation**: Minimum challenge and unbonding periods prevent instant slashes or instant withdrawals, ceilings stop one value from locking every exit, and the roles that move funds are granted through the timelock. A queued withdrawal and an oracle operator's exit each keep the time fixed when they started, so changing the period moves neither.
- **Committee abuse**: No member is paid by a slash, but the member who files names the victim that is credited a quarter of the bond, so a compromised or mistaken committee can still do harm by filing. The admin can veto, the admin and not the committee rules on disputes, after a dropped proposal the committee waits one challenge period before filing again, and the admin can revoke a compromised member at once: a slash is executed only while its reporter still holds the role, so what that member had filed cannot land.
- **Stolen oracle key**: A signer cannot start an unbond or withdraw the bond, and finalization refuses a proposal whose proposer has been removed or had its signer cleared.
- **Live bug**: A guardian can pause new registrations, deposits, score proposals and bond deposits for three days at a time. Exits, claims, disputes, rulings and slash execution are never covered by the pause.
- **Fee-on-transfer accounting attacks**: Deposits measure actual received balance delta rather than trusting caller-supplied amounts.

**Section sources**
- [SigvaraReputation.sol:112-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L112-L130)
- [SigvaraReputation.sol:732-805](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L805)
- [SigvaraStaking.sol:105-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L105-L120)
- [SigvaraStaking.sol:371-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L371-L469)
- [SigvaraStaking.sol:496-500](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L496-L500)
- [SigvaraStaking.sol:823-876](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L823-L876)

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
Bond --> SVR["Bond token (USDC on Arc mainnet)"]
Staking --> StakeToken["Stake token (USDC on Arc mainnet)"]
```

**Diagram sources**
- [SigvaraStaking.sol:12-122](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L122)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraOracleBond.sol:14-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L99)

**Section sources**
- [SigvaraStaking.sol:12-122](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L12-L122)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraOracleBond.sol:14-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L99)

## Performance Considerations
- Slash settlement uses a pull-based payout for the victim's share to avoid blocking settlement on recipient token behavior.
- Reputation maturity is computed on read, allowing scores to mature even if oracles stop proposing.
- Storage layout is append-only across upgrades to preserve live proxy mappings.
- Tests pin storage slots to detect accidental layout changes.
## Troubleshooting Guide
Common issues and their causes:

- **Cannot initiate slash**: Agent has no stake, a slash is already pending, or a proposal against the agent was dropped less than one challenge period ago.
- **Cannot dispute slash**: Challenge window expired or caller is not the operator.
- **Cannot claim withdrawal**: Unbonding period not elapsed or slash is pending.
- **Cannot finalize reputation**: No pending score, the challenge window is still active, or the proposer no longer holds ORACLE_ROLE or an active operator slot (`ProposerNotAuthorized`).
- **Cannot propose reputation**: Agent not registered, slashed, or not bonded; oracle not admitted/bonded when operator set is configured; or an inflow pause is running.
- **Oracle operator not active**: Bond below required amount or not admitted.
- **Slash proceeds not received**: Proceeds are credited and must be claimed explicitly.

Operational guidance includes verifying roles, checking timestamps, and following the slash drill rehearsal before live action.

**Section sources**
- [SigvaraStaking.sol:189-222](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L189-L222)
- [SigvaraStaking.sol:371-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L371-L469)
- [SigvaraStaking.sol:482-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L628)
- [SigvaraReputation.sol:244-266](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L244-L266)
- [SigvaraReputation.sol:375-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L375-L593)
- [SigvaraOracleBond.sol:152-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L152-L175)
- [slash-drill.md:30-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L30-L47)

## Conclusion
Sigvara’s economic security model ties reputation to capital. Agent stakes and oracle operator bonds create real financial consequences for misbehavior. The slash lifecycle includes a challenge window, dispute freezing, an admin ruling with a veto, and permissionless execution. Unbonding periods prevent immediate escape, and reputation maturity prevents rapid exploitation of newly built trust. Together, these mechanisms align operator incentives with honest behavior and protect consumers relying on reputation-gated decisions.
