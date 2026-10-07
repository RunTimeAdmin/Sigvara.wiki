# Community Flag Processing

<cite>
**Referenced Files in This Document**
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [0003-evidence-intake.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md)
- [slash-drill.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md)
- [watcher.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js)
- [watcher-policy.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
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
This document explains how community flag processing and governance work in Sigvara. It covers:
- How community members can submit flags against agents for suspicious behavior or policy violations.
- The end-to-end workflow from flag intake to dispute state, committee evaluation, slashing proposal generation, and economic penalties.
- Rate limiting, evidence validation, appeal paths, and integration with watchdog scanners and automated monitoring systems.

The system combines on-chain contracts with off-chain oracle scoring and a watcher that escalates disagreements before time-sensitive windows close.

## Project Structure
Community flag processing spans three layers:
- On-chain governance and enforcement: `SigvaraStaking`, `SigvaraIdentity`, and `SigvaraReputation`.
- Off-chain scoring and divergence detection: the primary oracle, checker, and watcher.
- Evidence handling: payment scanning and attestation intake.

```mermaid
graph TB
subgraph "On-chain"
ST["SigvaraStaking"]
ID["SigvaraIdentity"]
REP["SigvaraReputation"]
end
subgraph "Off-chain"
ORA["Primary Oracle"]
CHK["Checker"]
WAT["Watcher"]
WD["Watchdog Scanners"]
end
WD --> |"flags"| ORA
ORA --> |"propose score + evidence root"| REP
CHK --> |"record disagreement"| REP
WAT --> |"alert committee"| REP
ST --> |"slash · suspend · zero reputation"| ID
ST --> |"zero reputation"| REP
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L30-L43)
- [SigvaraReputation.sol:22-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L22-L78)

**Section sources**
- [architecture.md:1-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L136)

## Core Components
- **SigvaraStaking**: Manages agent bonds, slash proposals, challenge/dispute windows, and economic settlement (burn, victim reward, reporter reward).
- **SigvaraIdentity**: Anchors agent identities, enforces status transitions, and locks operator actions during slash disputes.
- **SigvaraReputation**: Stores computed scores, accepts oracle proposals, exposes Merkle-backed evidence roots, and allows committee rejection during challenge windows.
- **Oracle Watcher**: Polls checker divergences, re-validates chain state, and alerts the committee while rejection is still possible.
- **Evidence Intake**: Pulls payment evidence from chain logs and validates attestations; negative outcomes remain credential-gated.

Key responsibilities:
- Flags reduce community standing and can trigger divergence when operators disagree.
- Committee-initiated slashes immediately suspend agents and freeze stakes.
- Disputes move proposals into a resolution state where the committee upholds or drops them.
- Finalized slash execution burns stake and zeroes reputation.

**Section sources**
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L30-L43)
- [SigvaraIdentity.sol:20-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L20-L29)
- [SigvaraReputation.sol:22-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L22-L78)
- [watcher.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L1-L29)
- [0003-evidence-intake.md:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L1-L29)

## Architecture Overview
Community flags flow through the following stages:

1. **Flag intake**: Watchdog scanners report flags to the primary oracle.
2. **Scoring impact**: The oracle incorporates flags into the community factor and may lower the total score.
3. **Proposal and challenge window**: The oracle proposes a score update with an evidence root. During the challenge window, the committee can reject it.
4. **Divergence detection**: A checker recomputes the score independently. If it disagrees, it records a divergence rather than overwriting the live proposal.
5. **Committee alerting**: The watcher reads divergences, verifies they are still actionable, and notifies the committee before the window closes.
6. **Slashing path**: The committee can initiate a slash against an agent. This suspends the agent, freezes stake, and opens a challenge period.
7. **Dispute and resolution**: The operator may dispute, moving the proposal to a disputed state. The committee then upholds or drops the slash.
8. **Settlement**: If upheld or undisputed after the window, anyone can execute the slash. Stake is split (burn, victim, reporter), identity becomes slashed, and reputation is zeroed.

```mermaid
sequenceDiagram
participant WD as "Watchdog Scanner"
participant ORA as "Primary Oracle"
participant REP as "SigvaraReputation"
participant CHK as "Checker"
participant WAT as "Watcher"
participant CMT as "Committee"
participant ST as "SigvaraStaking"
participant ID as "SigvaraIdentity"
WD->>ORA : "Submit flags"
ORA->>REP : "Propose score + evidence root"
CHK->>REP : "Record divergence if disagreeing"
WAT->>WAT : "Poll checker /divergence"
WAT->>REP : "Read pending score"
WAT-->>CMT : "Alert to reject before window closes"
CMT->>ST : "initiateSlash(didHash, victim, evidenceHash)"
ST->>ID : "Suspend agent"
ST->>ST : "Freeze stake + open challenge window"
CMT->>REP : "rejectReputation(didHash) (optional)"
ST->>ST : "executeSlash() after window"
ST->>ID : "Mark Slashed"
ST->>REP : "Zero reputation"
```

**Diagram sources**
- [architecture.md:42-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L42-L80)
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L326-L386)
- [watcher.js:121-196](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L121-L196)

## Detailed Component Analysis

### Flag Submission Workflow
- **Who submits**: Community members operate watchdog scanners that detect suspicious activity (e.g., rug patterns, abuse signals) and send flags to the primary oracle.
- **Where flags enter**: The architecture documents that watchdog scanners feed flags into the oracle, which influences the community factor and overall score.
- **What happens next**: The oracle proposes a new score with an evidence root. During the challenge window, the committee can reject the proposal outright.

Rate limiting and abuse prevention:
- Negative outcomes require credentials to prevent free denial-of-service attacks. Positive payment-backed attestations are open because the transfer itself acts as proof.
- Payment evidence is pulled from chain logs by each operator independently, closing the gap where unreported work was previously invisible.

```mermaid
flowchart TD
Start(["Flag observed"]) --> Scan["Watchdog scanner detects anomaly"]
Scan --> Submit["Submit flags to primary oracle"]
Submit --> Score["Oracle computes community factor impact"]
Score --> Propose["Oracle proposes score + evidence root"]
Propose --> Window{"Challenge window open?"}
Window --> |Yes| Review["Committee reviews and may reject"]
Window --> |No| Finalize["Anyone finalizes score"]
Review --> Decision{"Committee rejects?"}
Decision --> |Yes| Drop["Proposal dropped"]
Decision --> |No| Finalize
```

**Diagram sources**
- [architecture.md:42-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L42-L80)
- [0003-evidence-intake.md:52-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L52-L90)

**Section sources**
- [architecture.md:42-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L42-L80)
- [0003-evidence-intake.md:52-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L52-L90)

### Evidence Validation Requirements
- **Payment evidence**: Each operator scans ERC-20 `Transfer` logs to registered agent addresses and credits what it finds. Attestation endpoints act as hints and success indicators.
- **Outcome validation**: Success/failure remains push-based via CounterAudit; negative outcomes require credentials.
- **Merkle evidence roots**: The oracle commits a Merkle root over the evidence set at proposal time. Consumers can verify individual leaves against the chain and compare with the stored root.

Validation rules include:
- Self-payments refused.
- Per-payer caps enforced.
- Volume decay applied.
- Payer identity read from transfer logs.
- Deduplication keyed by transaction, recipient, and sender to avoid ambiguity across multi-recipient batches.

**Section sources**
- [0003-evidence-intake.md:52-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L52-L90)
- [0003-evidence-intake.md:120-180](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L120-L180)
- [SigvaraReputation.sol:178-199](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L178-L199)
- [SigvaraReputation.sol:636-644](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L636-L644)

### Dispute State and Committee Evaluation
When a slash is initiated:
- The agent is immediately suspended.
- The stake is frozen.
- A challenge window begins.
- The operator may dispute, moving the proposal to a disputed state without releasing the bond.
- The committee resolves the dispute by upholding or dropping it.
- If unresolved, anyone can expire the dispute after a fixed period so the freeze does not last forever.

```mermaid
stateDiagram-v2
[*] --> Pending : "committee initiates slash"
Pending --> Disputed : "operator disputes"
Pending --> Executed : "challenge window expires"
Disputed --> Executed : "committee upholds"
Disputed --> Cancelled : "committee drops"
Disputed --> Expired : "dispute resolution period ends"
Executed --> [*]
Cancelled --> [*]
Expired --> [*]
```

**Diagram sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L455-L506)
- [slash-drill.md:202-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L202-L238)

**Section sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L455-L506)
- [slash-drill.md:202-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L202-L238)

### Slashing Proposal Generation and Economic Penalties
- **Initiation**: Only the slashing committee role can initiate a slash. The call includes the agent DID hash, victim address, and an evidence hash referencing off-chain evidence.
- **Suspension and freeze**: The agent is suspended and its stake is frozen during the challenge window.
- **Execution**: After the challenge window, anyone can execute the slash.
- **Distribution**: 50% burned, 25% to the victim, 25% to the reporter. Proceeds are credited and must be claimed.
- **Consequences**: Identity becomes permanently slashed; reputation is zeroed.

```mermaid
flowchart TD
File["Committee files slash"] --> Suspend["Agent suspended + stake frozen"]
Suspend --> Window{"Challenge window active?"}
Window --> |No| Execute["Anyone executes slash"]
Window --> |Yes| Dispute{"Operator disputes?"}
Dispute --> |Yes| Resolve["Committee resolves dispute"]
Dispute --> |No| Execute
Resolve --> Uphold{"Uphold?"}
Uphold --> |Yes| Execute
Uphold --> |No| Drop["Proposal dropped"]
Execute --> Split["Burn 50%, pay victim/reporter 25% each"]
Split --> Terminal["Identity slashed, reputation zeroed"]
```

**Diagram sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L545-L591)
- [slash-drill.md:252-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L252-L277)

**Section sources**
- [SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L443)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L545-L591)
- [slash-drill.md:252-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L252-L277)

### Appeal Process for False Positives
Appeal mechanisms exist at two levels:

- **Score appeals**: During the reputation challenge window, the committee can reject a proposed score. If rejected, the existing finalized score remains untouched.
- **Slash appeals**: An operator can dispute a slash, freezing the stake and moving the proposal to a disputed state. The committee then upholds or drops the slash. If the committee never resolves, anyone can expire the dispute after the resolution period, lifting the freeze.

Important constraints:
- Disputing does not cancel the slash automatically and does not reinstate the agent.
- The stake remains locked while the dispute is open.
- ExpireDispute prevents indefinite committee lockups.

**Section sources**
- [SigvaraReputation.sol:433-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L433-L450)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L455-L506)
- [slash-drill.md:223-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L223-L238)

### Integration with Watchdog Scanners and Automated Monitoring
- **Watchdog scanners**: Report flags to the primary oracle, influencing the community factor and potentially lowering the total score.
- **Checker**: Recomputes scores independently and records divergences when it disagrees with the primary’s proposal. It does not overwrite live proposals.
- **Watcher**: Polls the checker for divergences, re-reads chain state to confirm whether a proposal is still actionable, and sends alerts to the committee before the challenge window closes. It also emits final warnings as the window nears expiration.

```mermaid
sequenceDiagram
participant WD as "Watchdog Scanner"
participant ORA as "Primary Oracle"
participant CHK as "Checker"
participant WAT as "Watcher"
participant CMT as "Committee"
WD->>ORA : "Flags"
ORA->>CHK : "Proposed score"
CHK-->>CHK : "Recompute and compare"
CHK->>CHK : "Record divergence if disagreeing"
WAT->>CHK : "Poll /divergence"
WAT->>WAT : "Classify actionable/expired/superseded/closed"
WAT-->>CMT : "Alert to reject before window closes"
```

**Diagram sources**
- [architecture.md:92-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L92-L125)
- [watcher.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L1-L29)
- [watcher-policy.js:23-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L23-L44)

**Section sources**
- [architecture.md:92-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L92-L125)
- [watcher.js:121-196](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L121-L196)
- [watcher-policy.js:23-114](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L23-L114)

### Rate Limiting and Abuse Prevention
- **Negative outcome gating**: Negative attestations require credentials to prevent free denial-of-service attacks.
- **Pull-based evidence**: Operators scan chain logs independently, reducing reliance on a single delivery channel and mitigating silent failures.
- **Per-payer caps and deduplication**: Prevent wash trading and double-counting across multi-recipient transfers.
- **Watcher safeguards**: The watcher treats checker silence as a finding and warns when the checker is unhealthy or too slow to see proposals before they expire.

**Section sources**
- [0003-evidence-intake.md:52-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L52-L90)
- [0003-evidence-intake.md:120-180](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L120-L180)
- [watcher-policy.js:57-88](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L57-L88)

## Dependency Analysis
The flag-processing pipeline depends on coordinated interactions between contracts and off-chain services:

```mermaid
graph LR
WD["Watchdog Scanners"] --> ORA["Primary Oracle"]
ORA --> REP["SigvaraReputation"]
CHK["Checker"] --> REP
WAT["Watcher"] --> REP
CMT["Committee"] --> ST["SigvaraStaking"]
ST --> ID["SigvaraIdentity"]
ST --> REP
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L30-L43)
- [SigvaraReputation.sol:22-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L22-L78)

**Section sources**
- [architecture.md:1-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L136)

## Performance Considerations
- **Chain log scanning**: Pulling payment evidence requires per-operator log queries. Backoff and pacing are used to respect RPC rate limits.
- **Watcher polling**: The watcher polls at configurable intervals and avoids noisy notifications by tracking alert keys and escalation states.
- **Divergence pruning**: Divergences older than a maximum age are pruned to keep storage bounded and ensure only relevant evidence is considered.

Recommendations:
- Ensure all operators enable pull-based payment scanning consistently to avoid asymmetry.
- Tune watcher poll intervals and final warning thresholds to match the challenge window cadence.
- Monitor checker health and epoch completion to avoid false assurance from stale data.

**Section sources**
- [0003-evidence-intake.md:80-86](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L80-L86)
- [watcher.js:34-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L34-L48)
- [store.js:481-516](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L481-L516)

## Troubleshooting Guide
Common issues and resolutions:

- **Committee cannot reject a score**: Verify the proposal is still within the challenge window. Once expired, the committee loses the ability to reject.
- **Dispute freeze persists**: Check whether the committee resolved the dispute or whether the dispute resolution period has elapsed. Anyone can expire an unresolved dispute after the period.
- **Slash execution fails early**: Ensure the challenge window has fully elapsed before calling executeSlash.
- **Proceeds not received**: Slash proceeds are credited, not pushed. Victims and reporters must claim their shares.
- **Watcher not alerting**: Confirm the checker is healthy, completing epochs, and fast enough to see proposals before they expire. Also verify webhook configuration and payload compatibility.

Operational checks:
- Read pending score state and challenge window from `SigvaraReputation`.
- Inspect slash proposal state and deadlines from `SigvaraStaking`.
- Validate identity status and slash suspension lock from `SigvaraIdentity`.

**Section sources**
- [SigvaraReputation.sol:392-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L392-L450)
- [SigvaraStaking.sol:455-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L455-L506)
- [SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L332-L385)
- [watcher.js:79-107](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L79-L107)

## Conclusion
Community flag processing in Sigvara integrates watchdog-scanner inputs, oracle scoring, Merkle-backed evidence, and a robust governance path. Flags influence community standing and can lead to divergence detection, committee review, and, ultimately, slashing when warranted. The design emphasizes verifiability, time-bound windows, and economic accountability: bonds are frozen, stakeholders are rewarded, and misbehaving agents face terminal consequences. Automated monitoring ensures human decision-makers receive timely alerts, while evidence integrity and rate-limiting measures protect the system from abuse.
