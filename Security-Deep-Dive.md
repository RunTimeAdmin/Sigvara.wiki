# Security Deep Dive

<cite>
**Referenced Files in This Document**
- [SECURITY.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/SECURITY.md)
- [site/SECURITY.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/SECURITY.md)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md)
- [src/SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [src/SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [src/SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [src/SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol)
- [test/SecurityFixes.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SecurityFixes.t.sol)
- [test/StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)
- [oracle/adversarial.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js)
- [src/TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
- [src/InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [docs/adr/0004-operator-custody.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0004-operator-custody.md)
- [docs/adr/0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)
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
This document provides a comprehensive security deep dive for Sigvara, focusing on advanced threat models, vulnerability assessment methodologies, mitigation strategies, formal verification approaches, and operational security guidance. It synthesizes the protocol’s smart contract design, off-chain oracle behavior, SDK responsibilities, and audit findings into an actionable security reference for developers, auditors, operators, and consumers.

Sigvara is a computed reputation and staked slashing layer built on top of ERC-8004 identity. The system combines:
- On-chain identity anchoring with Ed25519 public key storage.
- Off-chain scoring that proposes six-factor reputation scores.
- A challenge window before finalization.
- Staked bonds with committee-initiated slashing and dispute handling.
- Optional operator performance bonding for oracle participants.

The repository includes a published security policy, site-specific security guidance, and a mainnet readiness review that an AI coding agent wrote on 17 September 2026 at the maintainer's request, which is not a third-party audit. It identified gaps such as missing external audits, centralized oracle operation, and governance hardening requirements, and its header says which have closed since.

This page describes the contracts on `main`. The Arc testnet proxies run these contracts as of `8f5e34a`: identity and reputation since their upgrades to `8f5e34a` on 7 December 2026, the oracle bond since its upgrade to `44ff8e8` on 10 November, and staking since its upgrade to `4e8c56b` on 24 November, once the slash drill had ended. That upgrade brought the 10 day ceiling on the challenge period and the refusal of the admin as a slash's victim, of a withdrawal of zero and of slash evidence over 256 bytes. Every testnet contract is source-verified on the Arc explorer, and every one but the staking implementation matches a build of `8f5e34a` (tag `arc-testnet-2026-12-07`, on the commit that records the identity and reputation upgrades). The staking implementation runs the same code and matches a build of its own recorded commit, `4e8c56b`. They keep the role administrators written by the September initialisation, so the timelocked grants of the fund-moving roles do not apply there, and every privileged role on testnet is a single EOA.

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:98-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L98-L116)
- [SECURITY.md:3-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/SECURITY.md#L3-L15)
- [site/SECURITY.md:3-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/SECURITY.md#L3-L15)

## Project Structure
The security-relevant structure centers around four core Solidity contracts, an off-chain oracle implementation, and extensive test suites covering unit tests, fuzzing, invariants, adversarial scenarios, and regression fixes.

```mermaid
graph TB
subgraph "On-Chain Contracts"
Identity["SigvaraIdentity.sol"]
Reputation["SigvaraReputation.sol"]
Staking["SigvaraStaking.sol"]
OracleBond["SigvaraOracleBond.sol"]
end
subgraph "Off-Chain"
Oracle["oracle/index.js<br/>adversarial.test.js"]
end
subgraph "Tests"
Unit["test/*.t.sol"]
Invariant["test/StakingInvariant.t.sol"]
Fixes["test/SecurityFixes.t.sol"]
end
Identity --> Reputation
Identity --> Staking
Reputation --> Staking
Reputation --> OracleBond
Oracle --> Reputation
Unit --> Identity
Unit --> Reputation
Unit --> Staking
Unit --> OracleBond
Invariant --> Staking
Fixes --> Identity
Fixes --> Reputation
Fixes --> Staking
Fixes --> OracleBond
```

**Diagram sources**
- [src/SigvaraIdentity.sol:22-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L32)
- [src/SigvaraReputation.sol:14-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L78)
- [src/SigvaraStaking.sol:31-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L52)
- [src/SigvaraOracleBond.sol:14-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L48)
- [oracle/adversarial.test.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L29)
- [test/StakingInvariant.t.sol:18-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L18-L23)
- [test/SecurityFixes.t.sol:21-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SecurityFixes.t.sol#L21-L28)

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:118-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L118-L147)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:717-761](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L717-L761)

## Core Components
Sigvara’s security model relies on clear separation between identity, reputation, staking, and optional operator bonding. Each component has specific roles, state transitions, and attack surfaces.

Key components:
- **SigvaraIdentity**: Anchors agent identities, manages operator control, status transitions, and Ed25519 keys.
- **SigvaraReputation**: Stores six-factor reputation scores, enforces challenge windows, maturity, and evidence roots.
- **SigvaraStaking**: Manages stake bonds, slashing initiation/dispute/execution, unbonding queues, and proceeds distribution.
- **SigvaraOracleBond**: Tracks operator performance bonds, active set admission, slashing, and demotion logic.

Security properties include:
- Role-based access control using OpenZeppelin upgradeable patterns.
- Reentrancy guards and CEI (Checks-Effects-Interactions) ordering.
- Bond enforcement to ensure slashability before scoring or activation.
- Challenge windows and dispute mechanisms to prevent unilateral score changes.
- Maturity gating to prevent farm-and-cash-out attacks.
- Grants of the roles that move funds or change an agent's standing wait for the timelock, while the admin can still revoke them at once.
- A second key (the admin) rules on disputed slashes and can veto a slash, so the committee that files is not also the judge.
- A guardian can pause new inflows for three days at a time and nothing else.
- Floors and ceilings on the parameters the admin can change at once.

**Section sources**
- [src/SigvaraIdentity.sol:22-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L64)
- [src/SigvaraReputation.sol:14-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L78)
- [src/SigvaraStaking.sol:31-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L52)
- [src/SigvaraOracleBond.sol:14-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L48)

## Architecture Overview
The architecture follows an optimistic scoring model where off-chain computation proposes scores that are anchored on-chain after a challenge period. Slashing and reputation zeroing are coordinated through role-gated interactions.

```mermaid
sequenceDiagram
participant Agent as "Agent Operator"
participant Oracle as "Reputation Oracle"
participant Reputation as "SigvaraReputation"
participant Identity as "SigvaraIdentity"
participant Staking as "SigvaraStaking"
participant Committee as "Slashing Committee"
participant Admin as "Admin"
Agent->>Identity : registerAgent()
Agent->>Staking : depositStake(didHash, amount)
Oracle->>Reputation : proposeReputation(didHash, data, evidenceRoot)
Reputation->>Identity : _requireScorable(didHash)
Reputation-->>Oracle : ScoreProposed event
Committee->>Reputation : rejectReputation(didHash)
Reputation-->>Committee : ScoreRejected event
Oracle->>Reputation : finalizeReputation(didHash)
Reputation->>Identity : read status via stakeView
Reputation-->>Consumers : ReputationUpdated event
Committee->>Staking : initiateSlash(didHash, victim, evidenceHash)
Staking->>Identity : updateStatus(Suspended)
Staking-->>Committee : SlashInitiated event
Agent->>Staking : disputeSlash(didHash)
Staking-->>Agent : SlashDisputed event
Admin->>Staking : resolveDispute(didHash, uphold)
Staking->>Identity : updateStatus(Slashed)
Staking->>Reputation : zeroReputation(didHash)
```

**Diagram sources**
- [src/SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [src/SigvaraReputation.sol:460-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L518)
- [src/SigvaraReputation.sol:528-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L528-L538)
- [src/SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [src/SigvaraStaking.sol:553-569](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L569)
- [src/SigvaraStaking.sol:593-611](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L593-L611)
- [src/SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:118-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L118-L147)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:222-249](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L222-L249)

## Detailed Component Analysis

### Reputation Contract Security Model
The reputation contract implements an optimistic proposal system with strict factor caps, identity binding, bond checks, and evidence roots. It also introduces maturity to prevent immediate spendability of newly earned scores.

Key security features:
- Factor cap validation prevents out-of-range inputs.
- Identity registry binding ensures only registered, non-slashed agents can be scored.
- Minimum stake requirement enforced via stake view prevents unslashable reputation farming.
- Evidence root commitment enables third-party verification of payment-backed scoring.
- Maturity rate per day controls how quickly earned scores become spendable. A finalize keeps the time built up toward the next point, so how often an agent is finalized does not change how fast it matures.
- A proposal remembers who made it, and finalization (still permissionless) refuses one whose proposer has since lost ORACLE_ROLE or, when an operator registry is configured, its standing as an active operator or signer, so removing a key also ends what it has pending.
- The review window is fixed when a score is proposed (`finalizableAt`), so changing the window later does not move the end of a pending proposal.
- A score's age runs from its proposal (`lastUpdated` is `proposedAt`), so a finalize, which anyone can call at any time after the window, does not change it. A score a late finalize makes live reads as old as it is.
- The challenge window (1 hour to 7 days) and the maturity rate (above 0, at most 100 points a day) have floors and ceilings.

```mermaid
flowchart TD
Start(["proposeReputation Entry"]) --> CheckRole["Check ORACLE_ROLE"]
CheckRole --> RequireScorable["_requireScorable(didHash)"]
RequireScorable --> ValidateCaps["Validate factor caps"]
ValidateCaps --> StorePending["Store PendingScore + evidenceRoot"]
StorePending --> EmitEvent["Emit ScoreProposed"]
EmitEvent --> End(["Exit"])
subgraph "Finalize Flow"
FinalizeStart["finalizeReputation Entry"] --> CheckWindow["Check challenge window<br/>and that the proposer is still authorized"]
CheckWindow --> AnchorScore["Anchor matured score"]
AnchorScore --> WriteReputation["Write finalized ReputationData"]
WriteReputation --> ResetMaturity["Set maturity anchor, keeping the time toward the next point"]
ResetMaturity --> EmitUpdate["Emit ReputationUpdated"]
EmitUpdate --> FinalizeEnd(["Exit"])
end
```

**Diagram sources**
- [src/SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [src/SigvaraReputation.sol:460-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L518)
- [src/SigvaraReputation.sol:656-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L656-L667)

**Section sources**
- [src/SigvaraReputation.sol:14-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L78)
- [src/SigvaraReputation.sol:132-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L132-L137)
- [src/SigvaraReputation.sol:433-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L433-L454)
- [src/SigvaraReputation.sol:656-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L656-L667)

### Staking and Slashing Mechanics
The staking contract manages stake bonds, unbonding queues, slashing initiation, dispute resolution, and proceeds distribution. It enforces minimum stake floors, refuses the reporter, any other committee member or the admin as the victim, pays the committee nothing from a slash, and ensures slashed agents remain terminal.

Critical security properties:
- Dispute-freeze mechanism prevents bond release during disputes.
- Unbonding queue remains slashable until claimed.
- Challenge period floor prevents instant slashes.
- Proceeds are credited, not pushed, to avoid recipient failures blocking settlement.
- Burn address accumulation invariant ensures slashed value cannot be recovered.
- The committee files and the admin rules, so no single key is accuser, judge and payee. An upheld ruling waits for the challenge deadline, so a dispute never brings a slash forward, and is refused once the dispute can be expired. The admin can also veto a pending or disputed proposal.
- A proposal nobody executes can be lapsed by anyone 14 days after its deadline (`expireSlash`), and after any dropped proposal the committee waits one challenge period before filing against the same agent again.
- Two slash keepers execute a slash that falls due. Each key holds no role and only a little gas, so a stolen one can do only what anyone can. They stop at the lapse and never call `expireSlash` or `expireDispute`. Both have been live on Arc testnet since 5 November 2026, and on 19 November 2026 the primary keeper executed its first slash, against one of the simulation's ring agents, in [this transaction](https://explorer.testnet.arc.io/tx/0x801de41e50e7113b23c942265feea145d56f53cae6d8f483c85f9c2d14633337) ([keeper.js:3-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L3-L27), [operations-runbook.md:831-832](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L832-L833)).
- The challenge period (3 to 10 days, so a dispute filed on a slash's first day can still be upheld) and the unbonding period (1 to 90 days) have floors and ceilings, in the initializer as well as the setters, and the minimum stake cannot be zero.
- A guardian pause closes new stake deposits and nothing else: withdrawals, claims, disputes, rulings and slash execution are never covered.

```mermaid
stateDiagram-v2
[*] --> Active
Active --> Suspended : "initiateSlash()"
Suspended --> Disputed : "disputeSlash()"
Disputed --> Executed : "resolveDispute(uphold=true)"
Disputed --> Cancelled : "resolveDispute(uphold=false) or vetoSlash()"
Disputed --> Expired : "expireDispute()"
Suspended --> Cancelled : "vetoSlash() or expireSlash()"
Executed --> [*]
Cancelled --> Active : "_dropProposal()"
Expired --> Cancelled : "_dropProposal()"
Active --> Suspended : "self-suspend"
Suspended --> Active : "operator self-resume"
```

**Diagram sources**
- [src/SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [src/SigvaraStaking.sol:553-569](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L569)
- [src/SigvaraStaking.sol:593-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L593-L628)
- [src/SigvaraStaking.sol:706-726](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L706-L726)

**Section sources**
- [src/SigvaraStaking.sol:31-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L52)
- [src/SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [src/SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)

### Identity and Operator Transfer Security
The identity contract anchors agent identities, manages operator control, and enforces collateral checks during status transitions. It also supports secure operator transfers with handover tracking to restart score maturity.

Security highlights:
- Registration requires agent-signed digest bound to chain and registry.
- Status transitions enforce collateral via stake view.
- Slash suspension lock prevents operator self-reinstatement mid-challenge.
- The stake view that decides who counts as bonded can only be repointed through the timelock (`setStakeView` needs `UPGRADER_ROLE`), and the staking-core role is granted through it too, since a contract that answers yes for everyone would switch the collateral gate off.
- Operator transfer requires recipient acceptance and collateral check.
- Handover tracking restarts maturity to prevent liquid reputation trading.

```mermaid
classDiagram
class SigvaraIdentity {
+registerAgent(agentAddress, ed25519PubKey, signature) bytes32
+rotatePublicKey(didHash, newEd25519PubKey) void
+updateStatus(didHash, newStatus) void
+offerOperatorTransfer(didHash, newOperator) void
+acceptOperatorTransfer(didHash) void
+computeDidHash(agentAddress) bytes32
-_pushToOperatorIndex(operator, didHash) void
-_removeFromOperatorIndex(operator, didHash) void
}
class SigvaraStaking {
+depositStake(didHash, amount) void
+initiateSlash(didHash, victim, evidenceHash) void
+disputeSlash(didHash) void
+executeSlash(didHash) void
+claimSlashProceeds() uint256
}
class SigvaraReputation {
+proposeReputation(didHash, data, evidenceRoot) void
+finalizeReputation(didHash) void
+zeroReputation(didHash) void
+getTotalScore(didHash) uint8
}
SigvaraIdentity --> SigvaraStaking : "status updates"
SigvaraStaking --> SigvaraIdentity : "slash status"
SigvaraReputation --> SigvaraIdentity : "scorable checks"
```

**Diagram sources**
- [src/SigvaraIdentity.sol:297-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L297-L323)
- [src/SigvaraIdentity.sol:330-338](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L330-L338)
- [src/SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [src/SigvaraIdentity.sol:412-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L412-L470)
- [src/SigvaraStaking.sol:325-369](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L325-L369)
- [src/SigvaraReputation.sol:656-667](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L656-L667)

**Section sources**
- [src/SigvaraIdentity.sol:22-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L64)
- [src/SigvaraIdentity.sol:242-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L242-L255)
- [src/SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [src/SigvaraIdentity.sol:412-470](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L412-L470)

### Oracle Bond and Operator Accountability
The oracle bond contract manages operator performance bonds, active set admission, slashing, and demotion. It ensures operators cannot dodge accountability by exiting during unbonding.

Key security mechanisms:
- Bond deposits require approval and credit actual received amount.
- Active operators must maintain minimum bond; slashing below threshold triggers demotion.
- Unbonding period keeps bonds slashable during exit cooldown, and the cooldown's end is fixed when the operator starts to leave, so a later change to the period does not move it.
- Zero-bond operators are cleared to allow re-registration.
- The key an oracle service signs with can be separated from the key that holds the bond: an operator names a signer, which answers for it in `isActiveOperator` but cannot start an unbond or withdraw the bond, and the operator clears it in one transaction. Since 3 November 2026 a cleared key stays bound to that operator, so no other operator can name it and revive its pending proposals.
- The slasher role is granted through the timelock, and the registry never lets one address be both the slasher and the slash beneficiary. Changing the beneficiary is a timelocked call.
- The unbonding period is held between 1 and 90 days, and a guardian pause closes only new bond deposits.

```mermaid
flowchart TD
Deposit["depositBond(amount)"] --> CreditReceived["Credit actual received amount"]
CreditReceived --> UpdateStatus["Set Bonded if None"]
UpdateStatus --> Admit["admit(operator) -> Active"]
Admit --> Monitor["Monitor activity/slashing"]
Monitor --> Slash{"slash(operator, amount)?"}
Slash --> |Yes| Deduct["Deduct bond"]
Deduct --> Demote{"bond < bondAmount?"}
Demote --> |Yes| Demoted["Demote to Bonded"]
Demote --> |No| KeepActive["Keep Active"]
Slash --> |No| Unbond["initiateUnbond()"]
Unbond --> ExitCooldown["Unbonding cooldown"]
ExitCooldown --> Withdraw["withdrawBond()"]
```

**Diagram sources**
- [src/SigvaraOracleBond.sol:240-271](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L240-L271)
- [src/SigvaraOracleBond.sol:277-290](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L277-L290)
- [src/SigvaraOracleBond.sol:413-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L413-L442)

**Section sources**
- [src/SigvaraOracleBond.sol:14-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L48)
- [src/SigvaraOracleBond.sol:240-271](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L240-L271)
- [src/SigvaraOracleBond.sol:413-442](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L413-L442)

## Dependency Analysis
The contracts have carefully managed dependencies to avoid circular imports while maintaining necessary cross-contract interactions.

```mermaid
graph LR
Identity["SigvaraIdentity.sol"] --> Staking["SigvaraStaking.sol"]
Identity --> Reputation["SigvaraReputation.sol"]
Staking --> Identity
Reputation --> Identity
Reputation --> OracleBond["SigvaraOracleBond.sol"]
OracleBond -.-> Reputation
```

**Diagram sources**
- [src/SigvaraIdentity.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L12-L20)
- [src/SigvaraStaking.sol:14-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L14-L29)
- [src/SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)

**Section sources**
- [src/SigvaraIdentity.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L12-L20)
- [src/SigvaraStaking.sol:14-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L14-L29)
- [src/SigvaraReputation.sol:12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)

## Performance Considerations
Security and performance are balanced through several optimizations:
- Efficient struct packing for reputation factors.
- View functions for maturity calculation to avoid write costs.
- Paged operator agent queries to handle large operator portfolios.
- Gas-aware removal operations using index tracking.

Recommendations:
- Monitor gas usage for batch operations.
- Use pagination for large data sets.
- Optimize oracle proposal batching to reduce per-agent costs.
## Troubleshooting Guide
Common security issues and their mitigations:

### Vulnerability Reporting
- Report vulnerabilities privately to security@sigvara.xyz.
- Include affected component, impact, reproduction steps, and suggested mitigation.
- Avoid public disclosure before fix availability.

**Section sources**
- [SECURITY.md:3-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/SECURITY.md#L3-L15)
- [site/SECURITY.md:3-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/SECURITY.md#L3-L15)

### Common Attack Vectors and Mitigations
- **Sybil Attacks**: Mitigated through per-payer caps, tenure requirements, and external trust factors.
- **Wash Trading**: Bounded by fee/success caps and time-decayed tenure scoring.
- **Slashing Dodge**: Fixed by including unbonding amounts in slashable balance.
- **Self-Victimization**: Prevented by rejecting the reporter, or any other holder of the committee role, as the victim in slash initiation (`VictimIsReporter`, `VictimIsCommittee`). The admin, who rules on the dispute, is refused too (`VictimIsAdmin`).
- **Zero-Bond Operators**: Cleared to allow re-registration after full slash.
- **Compromised or conflicted committee**: No member is paid by a slash (ADR 0007), but the member who files names the victim that is credited a quarter of the bond, so the admin rules on disputes and can veto, an upheld ruling waits for the challenge deadline, and a dropped proposal starts a one-period re-file cooldown. Revoking a compromised member also stops what it had already filed from being executed, because a slash is executed only while its reporter still holds the role.
- **Stolen oracle signing key**: The signer cannot move the bond, and the operator clears it at once; finalization refuses what a removed or cleared key proposed.
- **Admin key compromise**: A compromised admin Safe can still grant itself `ORACLE_ROLE` or `GUARDIAN_ROLE` and move a parameter within its bounds at once (the minimum stake and the bond amount have a floor of one and no ceiling). It cannot upgrade, install a slasher or committee member, repoint the stake view, reputation's operator registry or the slash beneficiary, or pay anything out of the treasury, without 48 hours of public notice. It also cannot shorten a withdrawal that is already queued, or an oracle operator's exit already started, because each one's claim time is fixed when it starts. ADR 0005 records the first part as a stated trust assumption.
- **Live bug while a fix is built**: The guardian pauses new registrations, deposits, score proposals and bond deposits for three days, which outlasts the 48 hour upgrade delay.

**Section sources**
- [oracle/adversarial.test.js:96-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L150)
- [test/SecurityFixes.t.sol:98-128](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SecurityFixes.t.sol#L98-L128)
- [test/SecurityFixes.t.sol:155-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SecurityFixes.t.sol#L155-L183)

### Formal Verification Approaches
- **Invariant Testing**: Solvency, conservation, and collateralization invariants. There are 22 invariants across five campaigns: seven on staking, seven on the operator bond registry's signer mappings, bindings and accounting, and eight on the score store, the fee registry and the identity registry.
- **Fuzzing**: 1000/5000 runs for contract tests.
- **Adversarial Scoring Tests**: Measure attack costs against scoring caps.
- **Regression Tests**: Pin specific security fixes.

**Section sources**
- [test/StakingInvariant.t.sol:271-377](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L271-L377)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:153-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L153-L158)
- [oracle/adversarial.test.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L29)

## Conclusion
Sigvara demonstrates strong engineering fundamentals with clear architecture, comprehensive testing, and thoughtful security considerations. However, mainnet deployment requires addressing critical gaps including external audits, decentralized oracle consensus, governance timelocks, and operational hardening. The protocol’s design effectively balances security with functionality through bond enforcement, challenge windows, and maturity gating.

Key recommendations:
- Complete external security audit before mainnet.
- Implement multi-oracle consensus.
- Deploy governance timelock for admin roles.
- Harden oracle key management with HSM.
- Integrate dispute arbitration (UMA/Kleros).
- Establish incident response procedures.
## Appendices

### Mainnet Readiness Checklist
Based on the security review, the following items must be addressed before mainnet deployment:

| Category | Item | Status |
|----------|------|--------|
| Security | External audit completed | ❌ Not performed |
| Security | All Critical/High findings resolved | ❌ Multiple open |
| Deployment | Governance timelock configured | ❌ Not deployed |
| Deployment | Committee multisig deployed | ❌ Not deployed |
| Operations | Oracle monitoring/alerting | ⚠️ Partial |
| Operations | Incident response plan | ❌ Not documented |

The table follows the 17 September review. Since then ADR 0005 has recorded the split of upgrade and admin authority, the guardian pause and the launch floors and ceilings, ADR 0004 has recorded the operator signer registry, and a public challenge watcher has run since 20 September, which makes monitoring partial: the watcher alerts when the checker disagrees with the primary, while the primary's own epoch failures show on `/health` and `/metrics`, and `scripts/check-live.mjs services`, run on a schedule from outside, reads `/health`. As of 5 November 2026 that check also fails when the event index is 80% full, when a Pending slash is more than six hours past its deadline unless it is held on purpose, and when a wallet under `wallets` in `deployments/5042002.json` is below its floor ([check-live.mjs:202-228](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L202-L228), [check-live.mjs:280-284](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L280-L284), [check-live.mjs:310-314](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L310-L314)). Incident response is documented for the operators: a stolen operator key in `docs/incident-operator-key.md` (24 October 2026), and keeping and restoring state and two operators disagreeing in `docs/operations-runbook.md` (1 November 2026). The governance timelock and the committee multisig are still not deployed on a live network (the handover is rehearsed on a fork of the testnet), and no external audit has been completed.

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:621-674](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L621-L674)

### Cryptographic and Key Management Best Practices
- Use HSM-backed key management for oracle private keys.
- Keep the bond off the signing key: have the operator name the key on the host as its signer (`setSigner`), so a stolen server key can speak but cannot start an unbond or withdraw the bond.
- Keep the ERC-8004 publisher's key off the publisher's host. It signs through a policy signer on another host that signs only Sigvara's own feedback calls, its `answer` and `retire` calls to `SigvaraValidator`, and its `agentWallet` message, at the publisher's next nonce, under gas, fee and hourly caps, with every request HMAC-signed, so a compromised publisher host can post wrong scores as feedback, and delay or retire validation answers, at the capped rate and nothing else ([signer.js:16-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L16-L23), [signer.js:85-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L85-L174), [signer.js:215-217](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L215-L217), [signer-auth.js:1-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer-auth.js#L1-L46)). On testnet the key is an encrypted software keystore; mainnet needs a KMS or HSM ([signer.js:25-26](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L25-L26)). The publisher reaches the signer only through an SSH tunnel, from a dedicated key that works from the publisher's address alone and may forward only to the signer ([operations-runbook.md:471-472](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L472-L473), [sshd_config.signer-tunnel:10-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/sshd_config.signer-tunnel#L10-L20)). If its host is compromised, the first step is to delete that key's line, which refuses any new connection ([operations-runbook.md:492-493](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L493-L494)). sshd reads the key only when a connection authenticates, so a tunnel already open stays up until `pkill -u sigvara-tunnel` ends it on the signer's host, and the runbook does both.
- Implement threshold signatures for critical operations.
- Rotate keys without service interruption.
- Validate RPC endpoints and consider running own nodes.
- Secure API authentication with per-client keys and request signing.

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:349-365](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L349-L365)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:391-411](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L391-L411)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:414-429](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L414-L429)
- [signer.js:16-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L16-L23)
