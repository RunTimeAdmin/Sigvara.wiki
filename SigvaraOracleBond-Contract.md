# SigvaraOracleBond Contract

<cite>
**Referenced Files in This Document**   
- [SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [DeployOracleBond.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol)
- [SigvaraOracleBond.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [arc.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md)
- [tokenomics.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md)
- [RUNBOOK-second-operator.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/RUNBOOK-second-operator.md)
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
This document explains the SigvaraOracleBond contract, which manages oracle operator admission and performance bonding for the Sigvara oracle network. It is a separate accounting and slashing path from agent staking: it bonds oracle operators who propose reputation scores, not the agents whose scores are computed.

The contract defines a four-state lifecycle for operators: None, Bonded, Active, Exiting. Operators deposit SVR to become Bonded, governance admits them into the Active set, and they may initiate unbonding or be removed by governance. A designated slasher can slash active or exiting operators; slashing below the minimum bond demotes an operator out of the active set. The contract emits events for every state change and economic action, and its `isActiveOperator` view enforces both status and current bond level.

The broader system uses this registry as an optional gate on score proposals: when configured, only admitted, bonded operators with ORACLE_ROLE may propose reputation updates. Oracle scoring itself is off-chain; the on-chain layer stores proposed and finalized scores, evidence roots, maturity, and committee challenges.

**Section sources**
- [SigvaraOracleBond.sol:11-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L11-L33)
- [SigvaraReputation.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L70)
- [tokenomics.md:119-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md#L119-L130)

## Project Structure
The relevant codebase parts are:

- Core contracts under `src/`:
  - `SigvaraOracleBond.sol`: operator bonding, admission, slashing, and unbonding.
  - `SigvaraReputation.sol`: optimistic score proposal, challenge window, evidence roots, and optional operator-bond gating.
- Deployment script under `script/`:
  - `DeployOracleBond.s.sol`: deploys the proxy, initializes parameters, validates role separation, and records the proxy address.
- Tests under `test/`:
  - `SigvaraOracleBond.t.sol`: covers initialization, deposit/admit, slashing, unbonding, admin setters, incumbent behavior, and storage layout pinning.
- Documentation:
  - `docs/reputation-model.md`: describes the six-factor score, maturity, oracle epochs, and multi-operator design.
  - `docs/arc.md`: deployment runbook notes and operational guidance around bonding, admission order, and live behavior.
  - `archive/token-launch/docs/tokenomics.md`: high-level tokenomics context for oracle operator bonds.
  - `oracle/RUNBOOK-second-operator.md`: practical testnet operator onboarding, bond floor changes, and failure modes.

```mermaid
graph TB
subgraph "On-chain Contracts"
OB["SigvaraOracleBond"]
REP["SigvaraReputation"]
ID["SigvaraIdentity"]
STK["SigvaraStaking"]
SVR["SVR Token"]
end
subgraph "Off-chain"
ORA["Oracle Network<br/>Scoring + Evidence"]
GOV["Governance / Committee"]
end
SVR --> OB
GOV --> OB
ORA --> REP
REP --> OB
REP --> ID
STK --> REP
```

**Diagram sources**
- [SigvaraOracleBond.sol:11-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L11-L33)
- [SigvaraReputation.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L70)
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L511-L528)

**Section sources**
- [SigvaraOracleBond.sol:1-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L1-L327)
- [SigvaraReputation.sol:1-671](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L1-L671)
- [DeployOracleBond.s.sol:1-128](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L1-L128)
- [reputation-model.md:343-400](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L343-L400)

## Core Components
SigvaraOracleBond implements:

- Operator lifecycle management:
  - Deposit bond: moves SVR into the contract and sets operator to Bonded.
  - Admit: governance promotes a Bonded operator with sufficient bond to Active.
  - Initiate unbonding: operator signals exit and starts cooldown.
  - Withdraw bond: after cooldown, operator clears their record and receives remaining SVR.
  - Remove operator: governance forces an operator into Exiting.
- Slashing:
  - Slasher reduces an operator’s bond and transfers slashed tokens to the slash beneficiary.
  - If an Active operator falls below the required bond, they are demoted to Bonded and removed from the active count.
  - If the bond reaches zero, the operator record is reset to None.
- Governance parameters:
  - Minimum bond amount.
  - Unbonding period.
  - Slash beneficiary.
- Read-only checks:
  - `isActiveOperator(operator)` returns true only if the operator is Active and their bond meets the current requirement.
  - `bondOf(operator)` returns the recorded bond.

Key roles:
- DEFAULT_ADMIN_ROLE: admits/removes operators and updates parameters.
- SLASHER_ROLE: slashes operator bonds.
- UPGRADER_ROLE: authorizes UUPS upgrades.

Events emitted:
- BondDeposited
- OperatorAdmitted
- OperatorSlashed
- UnbondInitiated
- BondWithdrawn
- OperatorRemoved
- BondAmountUpdated
- UnbondingPeriodUpdated
- SlashBeneficiaryUpdated

Errors cover invalid addresses, zero amounts, wrong operator status, insufficient bond, slash exceeding bond, unbonding still active, and no bond.

**Section sources**
- [SigvaraOracleBond.sol:42-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L42-L98)
- [SigvaraOracleBond.sol:136-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L136-L200)
- [SigvaraOracleBond.sol:206-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L206-L261)
- [SigvaraOracleBond.sol:267-319](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L267-L319)

## Architecture Overview
The bonding contract is designed to work alongside SigvaraReputation and the identity/staking layers:

- SigvaraOracleBond owns the operator bond ledger and slashing logic.
- SigvaraReputation optionally requires proposers to be active operators through `IOperatorSet.isActiveOperator`.
- Governance controls admission and parameter changes.
- The oracle network computes scores off-chain and proposes them on-chain within a challenge window.
- The slash mechanism ensures operators have skin in the game for false or unreliable reporting.

```mermaid
sequenceDiagram
participant OP as "Oracle Operator"
participant OB as "SigvaraOracleBond"
participant GOV as "Governance"
participant REP as "SigvaraReputation"
participant SLP as "Slasher"
participant BEN as "Slash Beneficiary"
OP->>OB : "depositBond(amount)"
OB-->>OP : "BondDeposited"
GOV->>OB : "admit(operator)"
OB-->>GOV : "OperatorAdmitted"
OP->>REP : "proposeReputation(...)"
REP->>OB : "isActiveOperator(operator)"
OB-->>REP : "true/false"
REP-->>OP : "ScoreProposed"
SLP->>OB : "slash(operator, amount)"
OB->>BEN : "transfer slashed SVR"
OB-->>SLP : "OperatorSlashed(demoted?)"
```

**Diagram sources**
- [SigvaraOracleBond.sol:141-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L141-L164)
- [SigvaraOracleBond.sol:207-215](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L207-L215)
- [SigvaraOracleBond.sol:235-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L235-L261)
- [SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L326-L386)
- [SigvaraReputation.sol:511-515](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L511-L515)

## Detailed Component Analysis

### Operator Registration and Admission
An operator begins by approving SVR and calling `depositBond`. The contract credits the actual received amount, handles fee-on-transfer differences safely, and transitions the operator from None to Bonded. Governance then calls `admit`, which verifies that the operator is Bonded and has at least `bondAmount`. On success, the operator becomes Active and increments the active count.

Important operational detail: raising `bondAmount` does not retroactively remove incumbents’ status, but `isActiveOperator` re-reads the bond requirement live. Therefore, an incumbent below the new threshold immediately fails the active-operator check even though their stored status remains Active until explicitly removed or slashed.

```mermaid
flowchart TD
Start(["Operator Registration"]) --> Approve["Approve SVR to contract"]
Approve --> Deposit["Call depositBond(amount)"]
Deposit --> StatusCheck{"Status == Exiting?"}
StatusCheck --> |Yes| RevertDeposit["Revert WrongStatus"]
StatusCheck --> |No| Transfer["Transfer SVR into contract"]
Transfer --> Credit["Credit received amount"]
Credit --> SetBonded["Set status = Bonded if None"]
SetBonded --> EmitDeposit["Emit BondDeposited"]
EmitDeposit --> Admit["Governance calls admit(operator)"]
Admit --> CheckBonded{"Status == Bonded and bond >= bondAmount?"}
CheckBonded --> |No| RevertAdmit["Revert InsufficientBond or WrongStatus"]
CheckBonded --> |Yes| SetActive["Set status = Active<br/>activeCount++"]
SetActive --> EmitAdmit["Emit OperatorAdmitted"]
EmitAdmit --> End(["Operator can propose scores"])
```

**Diagram sources**
- [SigvaraOracleBond.sol:141-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L141-L164)
- [SigvaraOracleBond.sol:207-215](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L207-L215)
- [SigvaraOracleBond.sol:312-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L312-L315)

**Section sources**
- [SigvaraOracleBond.sol:136-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L136-L164)
- [SigvaraOracleBond.sol:206-215](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L206-L215)
- [SigvaraOracleBond.sol:302-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L302-L315)
- [arc.md:293-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L293-L310)

### Performance Monitoring and Scoring Context
SigvaraOracleBond does not compute oracle performance metrics directly. Instead, it provides the economic enforcement layer for operators who participate in the performance monitoring pipeline implemented off-chain by the oracle network and consumed by SigvaraReputation.

The reputation model defines six factors: fee activity, success rate, tenure, external trust, community standing, and trust propagation. Scores are proposed off-chain, committed on-chain with evidence roots, subject to a challenge window, and mature over time. When the operator-bond registry is configured, only admitted, bonded operators may propose scores.

```mermaid
flowchart TD
Scan["Oracle scans chain logs and attestations"] --> Compute["Compute six-factor score"]
Compute --> Evidence["Build Merkle evidence root"]
Evidence --> Propose["Call proposeReputation(...)"]
Propose --> Gate["SigvaraReputation checks ORACLE_ROLE"]
Gate --> BondGate["If configured, check isActiveOperator()"]
BondGate --> Pending["Store pending score + evidence root"]
Pending --> Challenge["Challenge window opens"]
Challenge --> Finalize["Anyone finalizes after window"]
Finalize --> Mature["Matured score grows toward earned score"]
```

**Diagram sources**
- [reputation-model.md:343-400](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L343-L400)
- [SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L326-L386)
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L511-L528)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L583-L627)

**Section sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [reputation-model.md:222-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L222-L257)
- [reputation-model.md:343-400](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L343-L400)
- [SigvaraReputation.sol:24-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L24-L78)
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L326-L431)

### Penalty Mechanisms and Slashing
Slashing is the primary penalty mechanism enforced by SigvaraOracleBond. A slasher can reduce an operator’s bond for provably incorrect reputation data or extended downtime. Slashed SVR is transferred to the slash beneficiary.

Key behaviors:
- Slashing is permissioned to SLASHER_ROLE.
- Slashing cannot exceed the operator’s bond.
- If an Active operator’s bond drops below `bondAmount`, they are demoted to Bonded and removed from the active set.
- If slashing reduces the bond to zero, the operator record is cleared to None.
- Slashing works during unbonding, preventing operators from escaping accountability simply by initiating withdrawal.

```mermaid
flowchart TD
SlashStart["Slasher calls slash(operator, amount)"] --> Validate["Validate bond > 0, amount > 0, amount <= bond"]
Validate --> Reduce["Reduce operator.bond by amount"]
Reduce --> DemoteCheck{"Status == Active and bond < bondAmount?"}
DemoteCheck --> |Yes| Demote["Set status = Bonded<br/>activeCount--"]
DemoteCheck --> |No| KeepStatus["Keep current status"]
KeepStatus --> ZeroCheck{"bond == 0?"}
Demote --> ZeroCheck
ZeroCheck --> |Yes| ClearRecord["Set status = None<br/>unbondingAt = 0"]
ZeroCheck --> |No| Transfer["Transfer amount to slashBeneficiary"]
ClearRecord --> Transfer
Transfer --> Emit["Emit OperatorSlashed"]
Emit --> SlashEnd(["Penalty applied"])
```

**Diagram sources**
- [SigvaraOracleBond.sol:235-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L235-L261)

**Section sources**
- [SigvaraOracleBond.sol:230-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L230-L261)
- [tokenomics.md:127-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md#L127-L130)

### Governance Controls for Trusted Oracle Networks
Governance controls operator admission and key parameters:

- Admitting operators: DEFAULT_ADMIN_ROLE calls `admit(operator)`.
- Removing operators: DEFAULT_ADMIN_ROLE calls `removeOperator(operator)`.
- Setting minimum bond: DEFAULT_ADMIN_ROLE calls `setBondAmount(newBondAmount)`.
- Adjusting unbonding period: DEFAULT_ADMIN_ROLE calls `setUnbondingPeriod(newPeriod)`.
- Changing slash beneficiary: DEFAULT_ADMIN_ROLE calls `setSlashBeneficiary(newBeneficiary)`.

The contract also supports UUPS upgrades via UPGRADER_ROLE.

In the broader system, SigvaraReputation can be pointed at the operator-bond registry via `setOperatorBond`. Once enabled, proposing a score requires the caller to hold ORACLE_ROLE and pass `isActiveOperator`. This is the integration point where trusted oracle networks are enforced economically.

**Section sources**
- [SigvaraOracleBond.sol:206-296](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L206-L296)
- [SigvaraReputation.sol:534-548](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L534-L548)
- [arc.md:293-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L293-L310)

### Examples

#### Operator Onboarding
A typical onboarding flow is:

1. Operator acquires SVR and approves the bond contract.
2. Operator calls `depositBond(amount)`.
3. Governance calls `admit(operator)`.
4. Governance grants ORACLE_ROLE on SigvaraReputation and/or SigvaraEpochFees.
5. Operator begins proposing reputation scores.

Operational guidance emphasizes ordering: raise the bond floor only after ensuring existing operators remain above the new threshold, because `isActiveOperator` evaluates live.

**Section sources**
- [SigvaraOracleBond.sol:141-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L141-L164)
- [SigvaraOracleBond.sol:207-215](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L207-L215)
- [RUNBOOK-second-operator.md:164-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/RUNBOOK-second-operator.md#L164-L208)
- [arc.md:293-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L293-L310)

#### Performance Evaluation
Performance evaluation is primarily off-chain. The oracle network computes six-factor scores, proposes them on-chain, and commits evidence roots. Consumers read matured scores via `getTotalScore`. Disagreements between operators are intended to surface during the challenge window, enabling committee intervention.

**Section sources**
- [reputation-model.md:343-400](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L343-L400)
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L326-L431)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L583-L627)

#### Penalty Enforcement
When misbehavior is established:

1. Slasher calls `slash(operator, amount)`.
2. Contract reduces the bond and transfers slashed tokens to the slash beneficiary.
3. If the operator was Active and now falls below the bond requirement, they are demoted.
4. If the bond reaches zero, the operator record is cleared.
5. Events allow off-chain monitoring of penalties and demotions.

**Section sources**
- [SigvaraOracleBond.sol:235-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L235-L261)
- [SigvaraOracleBond.t.sol:117-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L117-L161)

### Economic Model and Skin in the Game
The economic model ties oracle credibility to a bond of SVR:

- Operators must post a defined bond before being admitted.
- Misreporting or prolonged downtime can trigger slashing.
- Slashed bonds reduce the operator’s ability to propose scores if they fall below the minimum.
- The unbonding period prevents operators from withdrawing collateral before accountability is resolved.
- The bond is separate from agent stakes, ensuring oracle misconduct is penalized independently of agent misconduct.

The tokenomics documentation states that each oracle operator must stake a defined amount of SVR as a performance bond, managed via this dedicated contract. Slashing applies for provably incorrect reputation data or extended downtime.

**Section sources**
- [tokenomics.md:119-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md#L119-L130)
- [SigvaraOracleBond.sol:11-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L11-L33)
- [SigvaraOracleBond.sol:166-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L166-L200)

### Event Emissions for Status and Metrics
SigvaraOracleBond emits clear events for all state and economic transitions:

- BondDeposited(operator, amount, newBond)
- OperatorAdmitted(operator)
- OperatorSlashed(operator, amount, remaining, demoted)
- UnbondInitiated(operator, claimableAt)
- BondWithdrawn(operator, amount)
- OperatorRemoved(operator)
- BondAmountUpdated(newBondAmount)
- UnbondingPeriodUpdated(newPeriod)
- SlashBeneficiaryUpdated(newBeneficiary)

These events enable off-chain monitoring dashboards, alerting systems, and audit trails for operator status changes and penalty enforcement.

**Section sources**
- [SigvaraOracleBond.sol:73-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L73-L85)
- [SigvaraOracleBond.sol:141-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L141-L164)
- [SigvaraOracleBond.sol:170-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L170-L200)
- [SigvaraOracleBond.sol:207-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L207-L261)
- [SigvaraOracleBond.sol:281-296](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L281-L296)

### Decentralization Considerations
The design balances quality assurance with openness:

- Quality assurance:
  - Only admitted, bonded operators may propose scores when the registry is configured.
  - Slashing removes economic incentives for false reporting.
  - Challenge windows and evidence roots allow verification and committee intervention.
- Openness:
  - Any party meeting technical requirements and posting the required bond can apply for admission.
  - Governance admits operators rather than a single deployer controlling the entire set.
  - The operator-bond requirement is optional: leaving the registry unset allows a single-operator mode, while enabling it introduces multi-operator accountability.

The architecture encourages multiple bonded operators, with one proposer per epoch and others recomputing from committed evidence to detect divergence.

**Section sources**
- [tokenomics.md:127-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md#L127-L130)
- [reputation-model.md:343-400](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L343-L400)
- [SigvaraReputation.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L70)

### Security Analysis of the Bonding Mechanism

#### Collusion Scenarios
Potential collusion risks include:

- Multiple operators coordinating to submit inflated scores.
- Wash trading to inflate fee activity or success metrics.
- Colluding counterparties to boost propagation or external trust.

Mitigations:

- Bonds create direct economic loss for malicious operators.
- Slashing removes colluders from the active set.
- Reputation scoring includes decay, caps, priors, and external trust dependencies that resist simple wash cycles.
- Challenge windows and evidence roots allow independent verification.
- Propagation deliberately inherits only external trust, reducing reflexivity.

However, collusion is not fully eliminated. The documentation acknowledges that weights bound cheap attacks, while only an executing slashing path bounds expensive ones. Multi-operator disagreement and committee oversight are part of the defense-in-depth strategy.

**Section sources**
- [SigvaraReputation.sol:98-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L98-L116)
- [reputation-model.md:131-220](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L131-L220)
- [reputation-model.md:366-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L366-L399)

#### Attack Vectors and Safeguards
- Fee-on-transfer tokens: `depositBond` reads balance delta instead of trusting the requested amount, preventing over-crediting.
- Zero bond edge case: slashing to zero resets the operator record to avoid permanently bricking the address.
- Unbonding safety: slashing remains possible during unbonding, preventing escape from accountability.
- Live bond checks: `isActiveOperator` enforces current bond level, so raising the requirement binds immediately on the gating call.
- Admin safeguards: zero bond amount is rejected; zero slash beneficiary address is rejected.
- Role separation: deployment script warns or rejects on mainnet if deployer holds slasher and beneficiary roles simultaneously.

**Section sources**
- [SigvaraOracleBond.sol:146-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L146-L164)
- [SigvaraOracleBond.sol:250-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L250-L261)
- [SigvaraOracleBond.sol:267-296](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L267-L296)
- [DeployOracleBond.s.sol:80-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L80-L99)

## Dependency Analysis
SigvaraOracleBond depends on:

- OpenZeppelin upgradeable access control and UUPS upgradeability.
- ERC20 interfaces for SVR.
- SafeERC20 for secure token transfers.
- ReentrancyGuard for protection against reentrant calls.

It integrates with:

- SigvaraReputation via IOperatorSet interface.
- Governance through DEFAULT_ADMIN_ROLE and SLASHER_ROLE.
- Deployment scripts for proxy setup and parameter initialization.

```mermaid
classDiagram
class SigvaraOracleBond {
+address svr
+uint256 bondAmount
+uint256 unbondingPeriod
+address slashBeneficiary
+uint256 activeCount
+depositBond(amount)
+initiateUnbond()
+withdrawBond()
+admit(operator)
+removeOperator(operator)
+slash(operator, amount)
+setBondAmount(newBondAmount)
+setUnbondingPeriod(newPeriod)
+setSlashBeneficiary(newBeneficiary)
+isActiveOperator(operator) bool
+bondOf(operator) uint256
}
class SigvaraReputation {
+proposeReputation(...)
+finalizeReputation(...)
+rejectReputation(...)
+setOperatorBond(address)
+getTotalScore(bytes32) uint8
}
class SVRToken {
+balanceOf(address) uint256
+safeTransferFrom(...)
+safeTransfer(...)
}
SigvaraOracleBond --> SVRToken : "uses IERC20"
SigvaraReputation --> SigvaraOracleBond : "checks IOperatorSet.isActiveOperator"
```

**Diagram sources**
- [SigvaraOracleBond.sol:34-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L34-L39)
- [SigvaraOracleBond.sol:66-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L66-L71)
- [SigvaraOracleBond.sol:141-319](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L141-L319)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L18-L20)
- [SigvaraReputation.sol:511-515](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L511-L515)

**Section sources**
- [SigvaraOracleBond.sol:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L1-L39)
- [SigvaraOracleBond.sol:66-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L66-L71)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L18-L20)
- [SigvaraReputation.sol:511-515](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L511-L515)

## Performance Considerations
- Constant-time operator index lookup: operator mapping access is O(1).
- Live bond checks: `isActiveOperator` avoids unbounded loops by reading current bond and status.
- Gas efficiency: slashing and withdrawals use SafeERC20 and emit events for off-chain tracking.
- Storage layout pinning: tests verify slot positions to prevent accidental upgrade-related storage corruption.
- Off-chain scoring: heavy computation is intentionally kept off-chain; on-chain logic focuses on verification, governance, and economic enforcement.

Recommendations:
- Monitor event emissions for operator status changes and slashing.
- Track active operator count and bond levels.
- Ensure RPC providers support the required log ranges and receipt horizons for oracle operations.
- Avoid lowering LOG_CHUNK_SIZE unnecessarily; provider throttling is better addressed by pacing.

**Section sources**
- [SigvaraOracleBond.sol:312-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L312-L315)
- [SigvaraOracleBond.t.sol:315-339](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L315-L339)
- [RUNBOOK-second-operator.md:45-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/RUNBOOK-second-operator.md#L45-L141)

## Troubleshooting Guide
Common issues and resolutions:

- Operator cannot propose scores after bond floor increase:
  - Check `isActiveOperator`; if false, top up the bond before raising the floor.
  - Verify the operator’s bond meets the new requirement.
- Operator stuck in Exiting state:
  - Wait until `block.timestamp >= unbondingAt + unbondingPeriod`.
  - Call `withdrawBond` to clear the record.
- Slashing reverts:
  - Ensure slasher has SLASHER_ROLE.
  - Ensure slash amount does not exceed operator bond.
- Zero bond after slashing:
  - Operator record is reset to None; operator must redeposit and be readmitted.
- Deployment warnings:
  - If deployer also holds slasher and slash beneficiary roles, mainnet deployment is rejected; separate roles are required.

**Section sources**
- [RUNBOOK-second-operator.md:164-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/RUNBOOK-second-operator.md#L164-L208)
- [SigvaraOracleBond.sol:170-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L170-L200)
- [SigvaraOracleBond.sol:235-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L235-L261)
- [DeployOracleBond.s.sol:80-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L80-L99)

## Conclusion
SigvaraOracleBond provides the economic backbone for oracle operator accountability. It separates operator bonding from agent staking, enforces admission through governance, and enables slashing for misbehavior. Combined with SigvaraReputation’s optimistic scoring, evidence roots, challenge windows, and maturity mechanics, the system balances decentralization with quality assurance.

Operators must post meaningful collateral, maintain active status, and face economic penalties for false or unreliable reporting. Governance retains control over admission and parameters, while the live bond check ensures that policy changes bind immediately. Event emissions and tests provide transparency and reliability for operators, consumers, and auditors.

## Appendices

### API Summary

| Function | Access | Purpose | Key Behavior |
|---|---|---|---|
| `depositBond(amount)` | Operator | Post or top up bond | Transfers SVR, sets Bonded, emits BondDeposited |
| `initiateUnbond()` | Operator | Signal exit | Sets Exiting, starts cooldown, emits UnbondInitiated |
| `withdrawBond()` | Operator | Claim bond after cooldown | Clears record, transfers remaining SVR |
| `admit(operator)` | DEFAULT_ADMIN_ROLE | Admit bonded applicant | Requires Bonded and sufficient bond, sets Active |
| `removeOperator(operator)` | DEFAULT_ADMIN_ROLE | Force exit | Sets Exiting, emits OperatorRemoved |
| `slash(operator, amount)` | SLASHER_ROLE | Partially slash bond | Transfers to beneficiary, demotes if needed |
| `setBondAmount(newBondAmount)` | DEFAULT_ADMIN_ROLE | Update minimum bond | Rejects zero, emits BondAmountUpdated |
| `setUnbondingPeriod(newPeriod)` | DEFAULT_ADMIN_ROLE | Update cooldown | Emits UnbondingPeriodUpdated |
| `setSlashBeneficiary(newBeneficiary)` | DEFAULT_ADMIN_ROLE | Update payee | Rejects zero address, emits SlashBeneficiaryUpdated |
| `isActiveOperator(operator)` | View | Check active and bonded | Returns true only if Active and bond >= bondAmount |
| `bondOf(operator)` | View | Read bond | Returns operator bond |

**Section sources**
- [SigvaraOracleBond.sol:141-319](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L141-L319)

### Test Coverage Highlights
- Initialization and role assignment.
- Deposit and admit flows.
- Slashing reductions, demotions, and beneficiary transfers.
- Unbonding cooldown and withdrawal.
- Admin-only setters and zero-value guards.
- Incumbent behavior under bond changes.
- Storage layout pinning for upgrade safety.

**Section sources**
- [SigvaraOracleBond.t.sol:54-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L54-L60)
- [SigvaraOracleBond.t.sol:66-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L66-L111)
- [SigvaraOracleBond.t.sol:117-161](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L117-L161)
- [SigvaraOracleBond.t.sol:167-217](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L167-L217)
- [SigvaraOracleBond.t.sol:223-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L223-L255)
- [SigvaraOracleBond.t.sol:265-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L265-L300)
- [SigvaraOracleBond.t.sol:315-339](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraOracleBond.t.sol#L315-L339)
