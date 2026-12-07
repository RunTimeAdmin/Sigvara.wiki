# Economic Security Model and Incentives

<cite>
**Referenced Files in This Document**
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol)
- [StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)
- [whitepaper.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md)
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
This document explains the economic security model that makes Sigvara agent operators accountable through staked collateral, and shows how incentives align community participants with protocol safety. The system has two related but distinct bonding paths:

- Agent stake: `SigvaraStaking` holds the collateral for each registered agent, in the stake token (USDC on Arc mainnet, the faucet SVRToken on Arc testnet). It enforces minimum stake, unbonding, a challenge period, dispute freezing, and a fixed slash distribution.
- Operator bond: `SigvaraOracleBond` holds a separate performance bond for oracle operators who propose reputation scores. Governance can slash operator bonds for provably incorrect data, never for downtime, which costs an operator its reward instead ([ADR 0010](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0010-what-can-be-slashed.md)).

The design ensures that an agent cannot become Active without collateral, that slashing remains possible even during withdrawal, that victims are compensated while no committee member profits from a slash, and that reputation is only meaningful when backed by at-risk capital.

This page describes the contracts on `main`. The Arc testnet proxies run these contracts as of `4e8c56b`: identity and reputation since their upgrades to `949cc17` on 16 November 2026, the oracle bond since its upgrade to `44ff8e8` on 10 November, and staking since its upgrade to `4e8c56b` on 24 November, once the slash drill had ended (tag `arc-testnet-2026-11-24`). That upgrade brought the 10 day ceiling on the challenge period and the refusal of the admin as a slash's victim, of a withdrawal of zero and of slash evidence over 256 bytes. They keep the role administrators written by the September initialisation, so the timelocked grants described below do not apply there and the admin still grants the slasher, committee and staking-core roles.

## Project Structure
The economic security logic lives primarily in four contracts and one invariant test suite:

```mermaid
graph TB
Identity["SigvaraIdentity<br/>Agent registration, status, operator transfers"]
Staking["SigvaraStaking<br/>Agent stake, unbonding, slash proposals"]
Reputation["SigvaraReputation<br/>Optimistic score proposals, maturity, evidence roots"]
OracleBond["SigvaraOracleBond<br/>Operator performance bond, governance slash"]
Tests["StakingInvariant.t.sol<br/>Fuzzed custody and collateral invariants"]
Identity --> Staking
Staking --> Reputation
Reputation --> Identity
Reputation --> OracleBond
Tests --> Staking
Tests --> Identity
Tests --> Reputation
```

**Diagram sources**
- [SigvaraIdentity.sol:23-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L23-L108)
- [SigvaraStaking.sol:31-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L142)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)
- [StakingInvariant.t.sol:18-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L18-L44)

**Section sources**
- [SigvaraIdentity.sol:23-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L23-L108)
- [SigvaraStaking.sol:31-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L142)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)
- [StakingInvariant.t.sol:18-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L18-L44)

## Core Components
The economic model rests on five mechanisms:

| Mechanism | Contract | Purpose |
|---|---|---|
| Bond-before-trust | `SigvaraIdentity`, `SigvaraStaking` | Registration creates a `PendingBond` identity; only depositing at least `minimumStake` activates it. |
| Unbonding cooldown | `SigvaraStaking` | Withdrawals queue for `unbondingPeriod`; queued funds remain slashable until claimed. |
| Challenge and dispute | `SigvaraStaking` | A committee-initiated slash enters a challenge window; the operator may dispute, freezing the stake until the admin rules. The admin can also veto. |
| Slash distribution | `SigvaraStaking` | On execution, 75% of the stake is burned and 25% credited to the victim; the committee takes nothing. |
| Operator accountability | `SigvaraOracleBond` | Oracle operators post a separate bond; governance can slash and demote them if below the required amount. |

These components together prevent sybil-style free entry, make dishonest reporting costly, compensate harmed parties, and keep reputation tied to real economic exposure.

**Section sources**
- [SigvaraIdentity.sol:47-56](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L47-L56)
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [SigvaraStaking.sol:313-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L313-L369)
- [SigvaraStaking.sol:371-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L371-L469)
- [SigvaraStaking.sol:475-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L475-L800)
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)

## Architecture Overview
The end-to-end economic flow connects identity, stake, attestation, reputation, and consequences.

```mermaid
sequenceDiagram
participant Operator as "Agent Operator"
participant Identity as "SigvaraIdentity"
participant Staking as "SigvaraStaking"
participant Oracle as "Oracle Network"
participant Reputation as "SigvaraReputation"
participant Committee as "Slashing Committee"
participant Admin as "Admin"
participant Victim as "Victim"
Operator->>Identity : "registerAgent(agentAddress, ed25519PubKey, signature)"
Identity-->>Operator : "didHash in PendingBond"
Operator->>Staking : "depositStake(didHash, amount >= minimumStake)"
Staking->>Identity : "updateStatus(didHash, Active)"
Oracle->>Reputation : "proposeReputation(didHash, data, evidenceRoot)"
Reputation-->>Oracle : "challenge window opens"
Note over Reputation : "Committee may reject bad proposal"
Committee->>Staking : "initiateSlash(didHash, victim, evidenceHash)"
Staking->>Identity : "updateStatus(didHash, Suspended)"
Operator->>Staking : "disputeSlash(didHash)"
Staking-->>Operator : "stake frozen while disputed"
Admin->>Staking : "resolveDispute(didHash, uphold=true)"
Staking->>Staking : "_settleSlash(didHash)"
Staking->>Identity : "updateStatus(didHash, Slashed)"
Staking->>Reputation : "zeroReputation(didHash)"
Staking-->>Victim : "credit 25% slash proceeds"
Staking->>Staking : "burn 75% slash proceeds"
```

**Diagram sources**
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [SigvaraReputation.sol:528-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L528-L593)

## Detailed Component Analysis

### Agent Stake and Slashing Flow
`SigvaraStaking` is the core economic escrow for agents. Its key properties are:

- Only the operator of a registered agent can deposit or withdraw.
- Deposits accumulate and activate a `PendingBond` agent once the balance reaches `minimumStake`.
- Withdrawals are queued for `unbondingPeriod`; they remain slashable until claimed.
- A slash proposal suspends the agent immediately and starts a challenge window.
- Disputing freezes the stake rather than canceling the proposal.
- The admin, not the committee, rules on a dispute, and cannot uphold it before the challenge deadline or once it can be expired. The admin can also veto a proposal, and one that nobody executes can be lapsed by anyone 14 days after its deadline.
- After any dropped proposal the committee waits one challenge period before filing against the same agent again.
- Execution burns 75% of the total slashed amount and credits 25% to the victim. The reporter takes nothing.

```mermaid
flowchart TD
Start(["Slash Initiation"]) --> CheckStake["Check active stake + queued withdrawal > 0"]
CheckStake --> |No| RevertNoStake["Revert: NoStake"]
CheckStake --> |Yes| CreateProposal["Create pending slash proposal"]
CreateProposal --> SuspendAgent["Set agent status to Suspended"]
SuspendAgent --> ChallengeWindow{"Challenge period expired?"}
ChallengeWindow --> |No| DisputePath["Operator disputes -> stake frozen"]
DisputePath --> Resolve["Admin rules: uphold or drop"]
Resolve --> |Uphold| Settle["_settleSlash()"]
Resolve --> |Drop| DropProposal["Cancel proposal, possibly clear suspension"]
ChallengeWindow --> |Yes| Execute["executeSlash()"]
Execute --> Settle
Settle --> Sweep["Zero active stake and queued withdrawal"]
Sweep --> Distribute["Burn 75%, credit victim 25%"]
Distribute --> MarkTerminal["Mark agent Slashed and zero reputation"]
MarkTerminal --> End(["Slash Complete"])
```

**Diagram sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)

**Section sources**
- [SigvaraStaking.sol:313-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L313-L369)
- [SigvaraStaking.sol:371-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L371-L469)
- [SigvaraStaking.sol:475-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L475-L800)

### Minimum Stake Requirements and Sybil Resistance
Minimum stake prevents cheap identity creation from being economically equivalent to operating a trusted agent:

- Registration alone does not make an agent Active; it creates `PendingBond`.
- An agent becomes Active only after its stake reaches `minimumStake`.
- While Active, an operator cannot drain the stake below `minimumStake` unless it first suspends itself.
- Even during unbonding, queued withdrawals remain slashable.
- If a slash drops an agent’s stake to zero, the agent becomes terminal and cannot be reactivated.

This means sybil attacks must pay real capital per agent, and malicious behavior risks that capital.

```mermaid
flowchart TD
Register["Register agent"] --> PendingBond["Status = PendingBond"]
PendingBond --> Deposit["Deposit stake"]
Deposit --> MeetsFloor{"Stake >= minimumStake?"}
MeetsFloor --> |No| StayPending["Remain PendingBond"]
MeetsFloor --> |Yes| Activate["Activate Active"]
Activate --> Operate["Operate under slash risk"]
Operate --> Withdraw["Initiate withdrawal"]
Withdraw --> Queue["Queue unbondingAmount"]
Queue --> Slashable{"Slash initiated?"}
Slashable --> |Yes| StillSlashable["Queued funds still slashable"]
Slashable --> |No| Claim["Claim after unbondingPeriod"]
```

**Diagram sources**
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)
- [SigvaraStaking.sol:383-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L383-L469)

**Section sources**
- [SigvaraIdentity.sol:47-56](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L47-L56)
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)
- [SigvaraStaking.sol:383-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L383-L469)

### Victim Compensation and the Burn
When a slash executes, the contract distributes the total slashed amount as follows:

| Share | Recipient | Rationale |
|---|---|---|
| 75% | Burn address `0xdead` | Prevents profit from slashing, the committee's included, and removes tokens permanently. |
| 25% | Victim | Partially compensates the harmed counterparty. |
| 0% | Reporter | The committee member who files the slash takes nothing, and no member can be named as the victim (ADR 0007). |

Proceeds are credited to accounts and withdrawn later via `claimSlashProceeds`. This pull-based payout avoids locking settlement behind recipients that cannot receive the token.

```mermaid
flowchart TD
TotalSlashed["Total slashed = active stake + queued withdrawal"] --> Burn["Burn 75%"]
TotalSlashed --> VictimShare["Credit 25% to victim"]
VictimShare --> ClaimVictim["Victim claims proceeds"]
```

**Diagram sources**
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)
- [SigvaraStaking.sol:805-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L805-L811)

**Section sources**
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)
- [SigvaraStaking.sol:805-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L805-L811)

### Operator Bonds and Oracle Accountability
`SigvaraOracleBond` manages a separate bond for oracle operators who propose reputation scores. Its lifecycle is:

1. Deposit bond → `Bonded`.
2. Governance admits, which needs a bond of at least `bondAmount` → `Active`.
3. Operator exits or is removed → `Exiting` with an unbonding cooldown whose end is fixed at that moment.
4. After cooldown, withdraw remaining bond.

Governance with `SLASHER_ROLE` can partially slash an operator’s bond. If slashing drops an active operator below `bondAmount`, it is demoted out of the active set. This separates operator misconduct from agent misconduct: an oracle can lose its right to propose scores even if the agent stake path is different.

The slasher role is granted through the timelock, and the registry never lets one address be both the slasher and the slash beneficiary, so no key can take a bond and pay itself. An operator can also name a signer, the key an oracle service signs with: it answers for the operator in `isActiveOperator` but cannot start an unbond or withdraw the bond, and the operator can clear it at once.

```mermaid
classDiagram
class SigvaraOracleBond {
+address svr
+uint256 bondAmount
+uint256 unbondingPeriod
+address slashBeneficiary
+uint256 activeCount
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
- [SigvaraOracleBond.sol:79-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L79-L99)
- [SigvaraOracleBond.sol:240-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L240-L312)
- [SigvaraOracleBond.sol:383-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L383-L442)
- [SigvaraOracleBond.sol:502-514](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L502-L514)

**Section sources**
- [SigvaraOracleBond.sol:14-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L47)
- [SigvaraOracleBond.sol:240-312](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L240-L312)
- [SigvaraOracleBond.sol:383-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L383-L442)
- [SigvaraOracleBond.sol:502-514](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L502-L514)

### Bond-to-Reputation Relationship
Reputation is not just a score; it is a spendable trust signal backed by collateral:

- Scores are proposed off-chain and committed on-chain with a Merkle root over evidence.
- A proposed score sits open during a challenge window.
- Only agents with `minimumStake` can be scored.
- When an agent is slashed, its reputation is zeroed.
- Maturity delays the release of earned reputation, preventing farm-and-cash-out behavior.
- Operator handovers restart maturity so buyers cannot instantly spend inherited reputation.

```mermaid
flowchart TD
Evidence["Off-chain payment evidence"] --> Root["Merkle evidence root"]
Root --> Propose["Oracle proposes reputation"]
Propose --> Window["Challenge window"]
Window --> Finalize["Finalize reputation"]
Finalize --> Earned["Earned score stored"]
Earned --> Mature["Matured score released over time"]
Mature --> Spend["Consumers read matured score"]
Slash["Agent slashed"] --> ZeroRep["Reputation zeroed"]
```

**Diagram sources**
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [SigvaraReputation.sol:460-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L518)
- [SigvaraReputation.sol:577-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L577-L593)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)

**Section sources**
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [SigvaraReputation.sol:460-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L518)
- [SigvaraReputation.sol:577-593](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L577-L593)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)

### Economic Trade-offs: Stake Size, Slashing Severity, Participation
The model exposes several trade-offs:

| Parameter | Effect of Increasing | Risk of Too High |
|---|---|---|
| `minimumStake` | Raises sybil cost and per-agent accountability | Reduces operator participation; smaller operators may exit. |
| `bondAmount` (oracle) | Increases operator accountability for false scoring | Reduces oracle supply; fewer operators proposing scores. |
| Slash severity | Makes dishonesty more expensive | May increase false-positive pressure on committees; higher stakes needed to absorb losses. |
| Challenge period | Gives operators more time to dispute | Delays justice and keeps agents suspended longer. |
| Unbonding period | Extends accountability window for queued withdrawals | Locks operator capital longer; reduces liquidity. |
| Maturity rate | Slows reputation spendability | Honest agents take longer to realize trust value. |

The code explicitly documents these tensions. For example, the slash distribution burns three quarters of the stake and credits the rest to the victim, so no one, the committee that files it included, profits from slashing.

The admin tunes these values within fixed bounds: the slash challenge period between 3 and 10 days, the unbonding period between 1 and 90 days (for both stake and operator bonds), the reputation challenge window between 1 hour and 7 days, and the maturity rate at most 100 points a day. The minimum stake and the bond amount only have to be above zero.

**Section sources**
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)
- [SigvaraStaking.sol:826-876](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L826-L876)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)
- [whitepaper.md:123-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/whitepaper.md#L123-L141)

### Attack Vectors and Built-in Countermeasures
| Attack Vector | Countermeasure |
|---|---|
| Free sybil identities | Agents start as `PendingBond`; only collateralized agents become Active. |
| Draining stake before slash | Queued withdrawals remain slashable; slash checks both active and queued amounts. |
| Escaping accountability by withdrawing | Unbonding period plus slash sweep prevents immediate escape. |
| Self-payment farming | Attestation rules require on-chain payments verified by the oracle; self-payment is refused. |
| Farm-and-cash-out reputation | Maturity releases earned reputation gradually; operator handover restarts maturity. |
| Bad oracle scoring | Optional bonded operator requirement plus governance slash path for oracle bonds. |
| Frozen stake during unresolved dispute | Dispute resolution period allows anyone to expire an unresolved freeze. |
| Pending proposal nobody executes | Two slash keepers execute a slash that falls due; both have been live on Arc testnet since 5 November 2026, and on 19 November 2026 the primary keeper executed its first, against one of the simulation's ring agents, in [this transaction](https://explorer.testnet.arc.io/tx/0x801de41e50e7113b23c942265feea145d56f53cae6d8f483c85f9c2d14633337). `scripts/check-live.mjs services` fails when a Pending slash is more than six hours past its deadline, unless it is held on purpose. From 14 days after its challenge deadline `expireSlash` lets anyone drop it. Until someone does it can still be executed, and whichever lands first stands. |
| Compromised or conflicted committee | No member is paid by a slash or can be named its victim; the admin rules on disputes and can veto; a dispute cannot bring a slash forward; a dropped proposal starts a one-period re-file cooldown. |
| Slasher paying itself | The slasher role is granted through the timelock and can never be held by the slash beneficiary. |
| Stolen oracle signing key | The signer cannot start an unbond or withdraw the bond, and the operator clears it in one transaction; finalization refuses what a removed or cleared key proposed. |
| Live bug while a fix is built | A guardian can pause new registrations, deposits, score proposals and bond deposits for three days at a time; exits, rulings and slash execution are never covered. |
| Admin shortening windows | Challenge and unbonding periods have minimum bounds enforced by the admin setters and the initializers, and maximum bounds so one value cannot lock every exit. A queued withdrawal and an oracle operator's exit each keep the time fixed when they started, so a later change moves neither. |
| Recipient unable to receive slash proceeds | Proceeds are credited and pulled, not pushed. |

**Section sources**
- [SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [SigvaraStaking.sol:383-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L383-L469)
- [SigvaraStaking.sol:482-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L628)
- [SigvaraStaking.sol:737-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L811)
- [SigvaraReputation.sol:624-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L624-L667)
- [SigvaraReputation.sol:732-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L732-L811)
- [SigvaraOracleBond.sol:408-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L408-L442)

## Dependency Analysis
The contracts form a directed dependency graph where identity is the anchor, staking controls collateral and status transitions, reputation depends on both identity and staking, and oracle bonding is optional but strengthens oracle accountability.

```mermaid
graph LR
StakeToken["Stake token (USDC on Arc mainnet)"] --> Staking["SigvaraStaking"]
SVR["Bond token (USDC on Arc mainnet)"] --> OracleBond["SigvaraOracleBond"]
Identity["SigvaraIdentity"] --> Staking
Staking --> Identity
Staking --> Reputation["SigvaraReputation"]
Reputation --> Identity
Reputation --> OracleBond
```

**Diagram sources**
- [SigvaraStaking.sol:105-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L105-L142)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraOracleBond.sol:91-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L91-L99)

**Section sources**
- [SigvaraStaking.sol:105-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L105-L142)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraOracleBond.sol:91-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L91-L99)

## Performance Considerations
Economic security also has gas and liveness implications:

- **Fee-on-transfer tokens:** Both staking and oracle bond deposits measure actual received balances rather than trusting caller-provided amounts, protecting accounting integrity at the cost of extra balance reads.
- **Pull-based payouts:** Slash proceeds are credited and claimed, avoiding stuck settlements but requiring users to claim separately.
- **Unbounded operator lists:** `getOperatorAgents` returns an unbounded array; consumers should page using `operatorAgentCount` and `getOperatorAgentsPaged`.
- **View calls on external registries:** Reputation maturity reads operator change timestamps via a raw staticcall fallback to avoid breaking on older registry versions.
- **Admin-minimum guards:** Challenge and unbonding periods cannot be set below protocol-defined floors or above protocol-defined ceilings, reducing liveness risk from misconfiguration.
## Troubleshooting Guide
Common economic-security issues and their likely causes:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Agent cannot become Active after deposit | Deposit did not reach `minimumStake` | Top up stake to meet the floor. |
| Withdrawal reverts with insufficient stake | Attempting to leave active agent below `minimumStake` | Suspend first or reduce withdrawal amount. |
| Slash cannot be initiated | Agent has no active stake and no queued withdrawal, or a proposal against it was dropped less than one challenge period ago | Ensure stake exists; note that queued funds count toward slashability. Otherwise wait out the re-file cooldown. |
| Disputed stake never unfreezes | The admin did not rule within the dispute resolution period | Use `expireDispute` after the deadline. |
| Slash proceeds cannot be claimed | No proceeds were credited to the caller | Verify the caller is the victim; a slash credits nobody else. |
| Reputation cannot be finalized | Challenge window still active, agent became slashed, or the proposer no longer holds ORACLE_ROLE or an active operator slot | Wait for window, check identity status, or have an authorized proposer propose again. |
| Oracle cannot propose reputation | Caller is not an admitted bonded operator (or the signer of one), or an inflow pause is running | Deposit bond and get admitted through `SigvaraOracleBond.admit`, or wait for the pause to end. |

**Section sources**
- [SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)
- [SigvaraStaking.sol:383-469](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L383-L469)
- [SigvaraStaking.sol:482-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L628)
- [SigvaraStaking.sol:805-811](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L805-L811)
- [SigvaraReputation.sol:460-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L518)
- [SigvaraReputation.sol:624-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L624-L667)
- [SigvaraOracleBond.sol:383-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L383-L442)

## Conclusion
Sigvara’s economic security model ties agent credibility to real capital. Registration is cheap, but operation is not: agents must stake, operate under slash risk, and face terminal consequences when slashed. Reputation is meaningful because it is backed by stake, delayed by maturity, and verifiable through evidence roots. Oracle operators face a separate accountability layer through bonded operator status and governance slashing.

The invariant tests validate that custody balances, token conservation, slash terminality, dispute freezing, and active-agent collateralization hold across randomized sequences of actions. Together, these mechanisms make honest reporting cheaper than dishonesty and give the community aligned incentives to monitor, report, and compensate harm.
## Appendices

### Invariant Testing Summary
The invariant test suite drives the staking workflow through randomized operations and asserts:

- Custody equals recorded obligations: active stake, queued withdrawals, and unclaimed slash proceeds.
- Token conservation: deposits equal held balance plus claimed withdrawals plus burned and claimed slash proceeds.
- Slashed agents are fully zeroed: no stake, no queued withdrawal, and identity agrees.
- Burned balance only grows.
- Disputed agents retain a non-zero bond at risk.
- Active agents always have at least `minimumStake` across active and queued stake.

These invariants provide mathematical guarantees about solvency, terminality, and collateralization under adversarial fuzzing.

**Section sources**
- [StakingInvariant.t.sol:18-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L18-L44)
- [StakingInvariant.t.sol:271-377](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L271-L377)
