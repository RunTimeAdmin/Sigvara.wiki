# Proposal Workflow and Challenge System

<cite>
**Referenced Files in This Document**
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [SigvaraReputation.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [chain.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.test.js)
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
This document explains the optimistic reputation proposal workflow: an oracle proposes a score, a challenge window opens, a slashing committee can reject bad proposals, and anyone can finalize once the window closes. It also documents the backup operator flow through `proposeIfEmpty`, the security model around bonding and scorability checks, and the finalization process that transitions a pending score into a live, matured reputation.

The system is intentionally permissionless for execution: oracles propose, the committee rejects, and anyone can finalize. This avoids liveness dependence on any single actor while keeping accountability through roles, bonds, and time-bound challenges.

## Project Structure
At the center of this workflow is the `SigvaraReputation` contract. The oracle network computes scores off-chain and calls into it; consumers read matured scores to gate trust. Tests and documentation describe the intended lifecycle, attack surface, and scoring model.

```mermaid
graph TB
Oracle["Oracle Network<br/>Computes scores"] --> Reputation["SigvaraReputation<br/>Propose / Finalize / Reject"]
Committee["Slashing Committee<br/>Rejects bad proposals"] --> Reputation
Consumer["On-chain Consumers<br/>Trust checks"] --> Reputation
Identity["SigvaraIdentity<br/>Agent registry"] --> Reputation
StakeView["Stake View<br/>Minimum stake check"] --> Identity
```

**Diagram sources**
- [SigvaraReputation.sol:23-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L75)
- [SigvaraReputation.sol:153-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L174-L197)
- [reputation-model.md:343-360](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L358-L375)

**Section sources**
- [SigvaraReputation.sol:23-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L75)
- [reputation-model.md:1-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L17)

## Core Components
- Optimistic scoring model: oracles propose scores that are not immediately live. A time-bound challenge window allows rejection before finalization.
- Roles:
  - `ORACLE_ROLE`: authorized to propose scores.
  - `SLASHING_COMMITTEE_ROLE`: can reject a pending proposal during its challenge window.
  - `STAKING_CORE_ROLE`: can zero reputation after a slash.
  - `UPGRADER_ROLE` and admin roles manage upgrades and configuration.
- Data structures:
  - `ReputationData`: six-factor score plus last update timestamp.
  - `PendingScore`: proposed data, proposal timestamp, existence flag, and evidence root.
- Maturity: finalized scores become spendable gradually at a configured rate per day; drops apply immediately.

Key responsibilities:
- Validate factor caps.
- Enforce agent registration, non-slashed status, and minimum stake.
- Open a challenge window on proposal.
- Allow committee rejection inside the window.
- Allow permissionless finalization after the window.
- Track evidence roots for third-party verification.

**Section sources**
- [SigvaraReputation.sol:23-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L15-L75)
- [SigvaraReputation.sol:129-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L141-L168)
- [SigvaraReputation.sol:153-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L174-L197)
- [SigvaraReputation.sol:583-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L696-L752)

## Architecture Overview
The lifecycle flows from proposal through challenge to finalization. The oracle writes a pending score; the committee may reject it; otherwise, anyone can finalize it after the window elapses.

```mermaid
sequenceDiagram
participant Oracle as "Oracle"
participant Rep as "SigvaraReputation"
participant Committee as "Slashing Committee"
participant Finalizer as "Anyone"
participant Identity as "SigvaraIdentity"
Oracle->>Rep : proposeReputation(didHash, data, evidenceRoot)
Rep->>Identity : getIdentity(didHash)
Rep->>Rep : validate factors and bond checks
Rep-->>Oracle : ScoreProposed event
Note over Rep : Challenge window open
alt Committee rejects
Committee->>Rep : rejectReputation(didHash)
Rep->>Rep : verify window active
Rep-->>Committee : delete pending proposal
Rep-->>Committee : ScoreRejected event
end
alt Window expires without rejection
Finalizer->>Rep : finalizeReputation(didHash)
Rep->>Rep : re-check scorability
Rep->>Rep : write live reputation and evidence root
Rep-->>Finalizer : ReputationUpdated event
end
```

**Diagram sources**
- [SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L448)
- [SigvaraReputation.sol:392-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L454-L504)
- [SigvaraReputation.sol:440-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L513-L523)

**Section sources**
- [SigvaraReputation.sol:326-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L523)

## Detailed Component Analysis

### Lifecycle: proposeReputation → challenge window → finalizeReputation
- `proposeReputation`:
  - Requires `ORACLE_ROLE`.
  - Validates each factor against its maximum.
  - Checks that the agent is registered, not slashed, and bonded via the identity registry’s stake view.
  - Writes a `PendingScore` with current block timestamp and evidence root.
  - Emits `ScoreProposed`.
- Challenge window:
  - Defined by `challengeWindow`; computed as `proposedAt + challengeWindow`.
  - During the window, the committee may call `rejectReputation`.
- `finalizeReputation`:
  - Permissionless.
  - Re-checks scorability (agent must still be valid).
  - Ensures no pending proposal exists and the window has elapsed.
  - Computes anchor from the previously spendable score, writes live reputation and evidence root, clears pending slot, and sets maturity anchors.
  - Emits `ReputationUpdated`.

```mermaid
flowchart TD
Start(["Start"]) --> Propose["proposeReputation()<br/>Validate role, factors,<br/>agent state, stake"]
Propose --> Pending["Write PendingScore<br/>Set proposedAt and evidenceRoot"]
Pending --> Window{"Challenge window active?"}
Window --> |Yes| RejectPath["rejectReputation() allowed"]
Window --> |No| FinalizePath["finalizeReputation() allowed"]
RejectPath --> Rejected["Delete pending proposal<br/>Emit ScoreRejected"]
Rejected --> End(["End"])
FinalizePath --> CheckScorable["Re-check agent scorable"]
CheckScorable --> WriteLive["Write live reputation<br/>Clear pending<br/>Set maturity anchors"]
WriteLive --> Updated["Emit ReputationUpdated"]
Updated --> End
```

**Diagram sources**
- [SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L448)
- [SigvaraReputation.sol:392-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L454-L504)
- [SigvaraReputation.sol:440-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L513-L523)

**Section sources**
- [SigvaraReputation.sol:326-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L504)
- [SigvaraReputation.sol:440-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L513-L523)

### Backup Operator Flow: proposeIfEmpty and Compare-and-Swap Semantics
`proposeIfEmpty` is designed for a checking operator covering a silent primary. It performs a compare-and-swap on the pending slot:
- If a pending proposal already exists, it reverts with `ScoreAlreadyPending`, including the existing `proposedAt` so the loser can identify whose proposal won.
- If the slot is empty, it proceeds to `_propose`, writing the backup proposal and opening a new window.

This prevents a checker from accidentally replacing a live primary proposal, which would restart the challenge window and erase divergence evidence.

```mermaid
flowchart TD
Start(["proposeIfEmpty Entry"]) --> ReadSlot["Read pendingScores[didHash]"]
ReadSlot --> Exists{"exists == true?"}
Exists --> |Yes| RevertRace["Revert ScoreAlreadyPending<br/>Include existing proposedAt"]
Exists --> |No| Propose["Call _propose()<br/>Validate and write PendingScore"]
Propose --> Event["Emit ScoreProposed"]
RevertRace --> End(["End"])
Event --> End
```

**Diagram sources**
- [SigvaraReputation.sol:355-362](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L408-L422)
- [SigvaraReputation.sol:367-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L427-L448)

**Section sources**
- [SigvaraReputation.sol:333-362](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L386-L422)
- [SigvaraReputation.sol:367-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L427-L448)

### Slashing Committee Role: rejectReputation
The slashing committee can reject a pending proposal during its challenge window:
- Requires `SLASHING_COMMITTEE_ROLE`.
- Verifies a pending proposal exists and the window is still active.
- Deletes the pending proposal without altering the agent’s finalized score.
- Emits `ScoreRejected` with the caller address.

This mirrors slash initiation in staking: the committee’s decision is the ruling, not a separate dispute step.

```mermaid
flowchart TD
Start(["rejectReputation Entry"]) --> HasPending{"pending.exists?"}
HasPending --> |No| RevertNoPending["Revert NoScorePending"]
HasPending --> |Yes| CheckWindow{"block.timestamp < proposedAt + challengeWindow?"}
CheckWindow --> |No| RevertExpired["Revert ChallengeWindowExpired"]
CheckWindow --> |Yes| DeletePending["Delete pendingScores[didHash]"]
DeletePending --> Emit["Emit ScoreRejected(committee)"]
Emit --> End(["End"])
RevertNoPending --> End
RevertExpired --> End
```

**Diagram sources**
- [SigvaraReputation.sol:440-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L513-L523)

**Section sources**
- [SigvaraReputation.sol:433-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L506-L523)

### Security Model: Scorability, Bonding, and Evidence
- Scorability checks:
  - Agent must be registered and not slashed.
  - Must hold minimum stake via the identity registry’s stake view.
- Optional bonded operator requirement:
  - When `operatorBond` is set, proposers must be active operators in the bonded operator set.
  - Unset means the check is disabled; this is intentional for single-operator setups.
- Evidence roots:
  - Each proposal commits to a Merkle root of evidence used to compute the score.
  - Third parties can verify individual leaves against the stored root.

These checks ensure that only accountable, bonded agents receive reputation and that proposals carry verifiable evidence.

```mermaid
classDiagram
class SigvaraReputation {
+proposeReputation(didHash, data, evidenceRoot)
+proposeIfEmpty(didHash, data, evidenceRoot)
+finalizeReputation(didHash)
+rejectReputation(didHash)
+getTotalScore(didHash) uint8
+verifyEvidence(didHash, leaf, proof) bool
-_requireScorable(didHash)
-_requireBondedOracle()
}
class SigvaraIdentity {
+getIdentity(didHash) AgentIdentity
+stakeView() IStakeView
}
class IOperatorSet {
+isActiveOperator(address) bool
}
SigvaraReputation --> SigvaraIdentity : "reads agent state"
SigvaraReputation --> IOperatorSet : "optional bonded operator check"
```

**Diagram sources**
- [SigvaraReputation.sol:367-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L427-L448)
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L600-L631)
- [SigvaraReputation.sol:534-548](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L637-L656)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L761-L769)

**Section sources**
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L600-L631)
- [SigvaraReputation.sol:534-548](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L637-L656)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L761-L769)

### Examples: Proposal Races, Challenges, and Finalization

#### Proposal Race Between Primary and Checker
- Primary proposes first; checker later attempts `proposeIfEmpty`.
- Expected outcome: checker reverts with `ScoreAlreadyPending`, preserving the primary’s proposal and its original challenge window.

Test reference:
- [SigvaraReputation.t.sol:253-276](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L253-L276)

#### Committee Rejects a Bad Proposal
- Committee calls `rejectReputation` within the challenge window.
- Expected outcome: pending proposal deleted; finalized score unchanged; `ScoreRejected` emitted.

Test references:
- [SigvaraReputation.t.sol:399-403](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L399-L403)
- [SigvaraReputation.t.sol:420-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L420-L443)

#### Finalization After Window Elapses
- Anyone calls `finalizeReputation` after `proposedAt + challengeWindow`.
- Expected outcome: pending cleared, live reputation written, maturity anchors set, `ReputationUpdated` emitted.

Test references:
- [SigvaraReputation.t.sol:326-339](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L326-L339)
- [SigvaraReputation.t.sol:341-354](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L341-L354)

**Section sources**
- [SigvaraReputation.t.sol:253-276](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L253-L276)
- [SigvaraReputation.t.sol:326-354](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L326-L354)
- [SigvaraReputation.t.sol:399-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraReputation.t.sol#L399-L443)

### Conceptual Overview
The optimistic model trades immediate finality for a bounded challenge period. Oracles propose; the community and committee can contest; finalizers execute once safe. Maturity ensures trust cannot be spent instantly, reducing farm-and-cash-out incentives.

```mermaid
stateDiagram-v2
[*] --> Proposed
Proposed --> Rejected : "committee rejects"
Proposed --> Finalized : "window expires"
Rejected --> Proposed : "new proposal"
Finalized --> [*]
```
## Dependency Analysis
The reputation contract depends on:
- Access control roles for proposing, rejecting, and zeroing.
- Identity registry for agent state and stake view.
- Optional bonded operator registry for proposer eligibility.
- Merkle proof utilities for evidence verification.

```mermaid
graph LR
Rep["SigvaraReputation"] --> AC["AccessControlUpgradeable"]
Rep --> UUPS["UUPSUpgradeable"]
Rep --> Identity["SigvaraIdentity"]
Rep --> Bond["IOperatorSet"]
Rep --> Merkle["MerkleProof"]
```

**Diagram sources**
- [SigvaraReputation.sol:4-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L4-L11)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraReputation.sol:153-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L174-L197)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L761-L769)

**Section sources**
- [SigvaraReputation.sol:4-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L4-L11)
- [SigvaraReputation.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)
- [SigvaraReputation.sol:153-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L174-L197)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L761-L769)

## Performance Considerations
- Factor validation occurs at proposal time; finalization reads and writes minimal storage.
- Maturity accrues on read, allowing growth even if oracles stop proposing.
- Evidence verification uses Merkle proofs, enabling efficient third-party audits without trusting oracle files.
## Troubleshooting Guide
Common issues and their causes:
- `ScoreAlreadyPending`:
  - A checker attempted to cover when a primary proposal was already live.
  - Action: inspect the returned `proposedAt` to identify the winning proposal; do not retry blindly.
- `ChallengeWindowActive`:
  - Finalization attempted too early.
  - Action: wait until `proposedAt + challengeWindow`.
- `ChallengeWindowExpired`:
  - Committee tried to reject after the window closed.
  - Action: use finalization instead; rejection is no longer possible.
- `NoScorePending`:
  - Finalization or rejection called without a pending proposal.
  - Action: ensure a proposal exists and has not been rejected or finalized.
- `AgentNotRegistered` / `AgentSlashed` / `AgentNotBonded`:
  - Scorability checks failed.
  - Action: confirm agent registration, non-slashed status, and minimum stake.
- `OracleNotBonded`:
  - Proposer not an active bonded operator when `operatorBond` is set.
  - Action: ensure the oracle is admitted and bonded in the operator set.

Operational notes:
- Oracle index logs distinguish between losing a race (`isSlotTaken`) and other errors, helping operators avoid false alarms.
- Chain helpers expose `getPendingScore` and `getChallengeWindow` for off-chain monitoring.

**Section sources**
- [SigvaraReputation.sol:218-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L239-L260)
- [SigvaraReputation.sol:355-362](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L408-L422)
- [SigvaraReputation.sol:392-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L454-L504)
- [SigvaraReputation.sol:440-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L513-L523)
- [SigvaraReputation.sol:511-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L600-L631)
- [index.js:873-899](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1091-L1130)
- [chain.test.js:196-221](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/chain.test.js#L198-L223)

## Conclusion
The proposal workflow centers on an optimistic scoring model with a bounded challenge window. Oracles propose scores backed by evidence; the slashing committee can reject bad proposals; and anyone can finalize once the window closes. `proposeIfEmpty` enables backup operators to cover gaps safely using compare-and-swap semantics. Scorability and bonding checks ensure only accountable agents receive reputation, while maturity prevents instant spending of newly earned trust. Together, these mechanisms balance liveness, security, and economic accountability.
