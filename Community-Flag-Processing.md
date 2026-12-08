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
CHK --> |"reads pending score, records disagreement off chain"| REP
WAT --> |"alert committee"| REP
ST --> |"slash · suspend · zero reputation"| ID
ST --> |"zero reputation"| REP
```

**Diagram sources**
- [architecture.md:12-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L42)
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)

**Section sources**
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)

## Core Components
- **SigvaraStaking**: Manages agent bonds, slash proposals, challenge/dispute windows, and economic settlement (a burn and the victim's share; the committee takes nothing).
- **SigvaraIdentity**: Anchors agent identities, enforces status transitions, and locks operator actions during slash disputes.
- **SigvaraReputation**: Stores computed scores, accepts oracle proposals, exposes Merkle-backed evidence roots, and allows committee rejection during challenge windows.
- **Oracle Watcher**: Polls checker divergences, re-validates chain state, and alerts the committee while rejection is still possible.
- **Evidence Intake**: Pulls payment evidence from chain logs and validates attestations; an outcome needs the payer's signature or a credential.

Key responsibilities:
- Flags reduce community standing and can trigger divergence when operators disagree.
- Committee-initiated slashes immediately suspend agents and freeze stakes.
- Disputes move proposals into a resolution state where the committee upholds or drops them; on main the admin rules, and can also veto a pending slash.
- Finalized slash execution burns stake and zeroes reputation.

**Section sources**
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [SigvaraIdentity.sol:22-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L31)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)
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
7. **Dispute and resolution**: The operator may dispute, moving the proposal to a disputed state. The committee then upholds or drops the slash; on main the admin rules instead, and an upheld ruling waits for the challenge deadline and is refused once the dispute can be expired.
8. **Settlement**: An undisputed slash can be executed by anyone once the window closes. An upheld ruling settles the slash itself, so there is nothing left to execute. Stake is split (75% burned, 25% to the victim), identity becomes slashed, and reputation is zeroed.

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
CHK->>REP : "Read pending score, record divergence off chain if disagreeing"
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
- [architecture.md:44-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L44-L87)
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraReputation.sol:384-454](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L384-L454)
- [watcher.js:155-276](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L155-L276)

## Detailed Component Analysis

### Flag Submission Workflow
- **Who submits**: Community members operate watchdog scanners that detect suspicious activity (e.g., rug patterns, abuse signals) and send flags to the primary oracle.
- **Where flags enter**: The architecture documents that watchdog scanners feed flags into the oracle, which influences the community factor and overall score. A scanner raises one with `POST /flag`, which needs a write credential (scope `flag`); the oracle logs which credential raised it.
- **How a flag counts**: Each flag is stored with its timestamp and decays on a half-life (`FLAG_HALF_LIFE_DAYS`, 30 by default, 0 turns decay off). The community factor is `max(0, floor(5 - 2 × decayed flags))`. `POST /flag/resolve` clears flags, newest first, and one too old to move the score is pruned each epoch. A credential clears only the flags it raised. `admin` clears any, and is the only credential that can clear a flag with no recorded raiser, such as one raised before flags recorded who raised them. With no credentials configured, every caller clears any flag ([store.js:40-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L40-L48), [index.js:4226-4228](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4226-L4228)).
- **When the state file cannot be written**: `POST /flag` and `POST /flag/resolve` answer 202 with `durable: false` instead of 200. The change is held in memory and written by the next save that works, so a restart before then loses it. Resend one only with the `requestId` it was first sent with: without one, a flag sent twice is two flags, and a resolve sent twice clears another one.
- **Resending safely**: Both routes take an optional `requestId`, 1 to 128 characters (`null` counts as none), and answer 400 to any other value. The oracle keeps the reply to a request that carried one for a day, per credential, route and agent, in memory only, so not across a restart. The same request again is answered with its first reply and `"replayed": true`, and raises or clears nothing ([index.js:3434-3465](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3434-L3465), [index.js:4176-4180](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4176-L4180), [index.js:4220-4224](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L4220-L4224)).
- **What happens next**: The oracle proposes a new score with an evidence root. During the challenge window, the committee can reject the proposal outright.

Rate limiting and abuse prevention:
- Every outcome requires a credential or the payer's own signature (an oracle with no credential configured, which only a loopback bind may run, records every caller's outcome). A stranger’s positive attestation with a verified payment is accepted, but it only credits the payment, because a settlement hash is public and says nothing about how the work went. A negative outcome cannot be filed without a credential, which prevents free denial-of-service attacks.
- Writes are limited to 60 requests per caller per minute, counted before the credential is checked.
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
- [architecture.md:44-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L44-L87)
- [0003-evidence-intake.md:52-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L52-L90)

**Section sources**
- [architecture.md:44-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L44-L87)
- [0003-evidence-intake.md:52-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L52-L90)

### Evidence Validation Requirements
- **Payment evidence**: Each operator scans ERC-20 `Transfer` logs to the addresses of agents that have bonded and credits what it finds (ADR 0013, since 16 November 2026). Attestation endpoints act as hints and success indicators.
- **Outcome validation**: Outcomes arrive by push, through `/attest`, and need a credential or the payer's signature; payer-signed outcomes then pass between operators through `GET /outcomes`.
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
- [SigvaraReputation.sol:202-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L202-L223)
- [SigvaraReputation.sol:820-830](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L820-L830)

### Dispute State and Committee Evaluation
When a slash is initiated:
- The agent is immediately suspended.
- The stake is frozen.
- A challenge window begins.
- The operator may dispute, moving the proposal to a disputed state without releasing the bond.
- On main the admin rules on the dispute, upholding or dropping it. An upheld ruling waits for the challenge deadline fixed when the slash was filed, so a dispute never brings a slash forward, and on main it is refused once the dispute can be expired (14 days after it was filed); dropping is open at any time.
- If unresolved, anyone can expire the dispute after a fixed period (14 days) so the freeze does not last forever.
- The admin can also veto a pending or disputed slash, and a pending slash that nobody executed lapses: anyone can expire it 14 days after its challenge deadline. A dropped proposal of any kind (cancelled, vetoed, expired or resolved in the agent’s favour) keeps the committee from filing against the same agent again for one challenge period. The Arc testnet proxies have run this code since 26 October 2026, and the staking proxy took the bound on upholding a dispute on 28 October.

```mermaid
stateDiagram-v2
[*] --> Pending : "committee initiates slash"
Pending --> Disputed : "operator disputes"
Pending --> Executed : "anyone executes after the challenge deadline"
Pending --> Cancelled : "committee withdraws, admin vetoes, or anyone expires it after the execution period"
Disputed --> Executed : "admin upholds after the challenge deadline and before the dispute expires"
Disputed --> Cancelled : "admin drops or vetoes, or anyone expires it after 14 days"
Executed --> [*]
Cancelled --> [*]
```

**Diagram sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [slash-drill.md:209-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L209-L265)

**Section sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [slash-drill.md:209-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L209-L265)

### Slashing Proposal Generation and Economic Penalties
- **Initiation**: Only the slashing committee role can initiate a slash. The call includes the agent DID hash, victim address, and an evidence hash referencing off-chain evidence. On main it is refused for one challenge period after a proposal against the agent was dropped.
- **Suspension and freeze**: The agent is suspended and its stake is frozen during the challenge window.
- **Execution**: After the challenge window, anyone can execute the slash. On main, once 14 days have passed since the deadline, anyone can instead lapse it with `expireSlash`; until someone does it can still be executed, and whichever lands first stands ([0005-governance-and-emergency-powers.md:253-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md#L253-L255)). Two slash keepers run for this on separate hosts, the primary with no grace and the backup an hour behind. Each simulates `executeSlash` before sending, stops at the lapse though the contract does not, and never calls `expireSlash` or `expireDispute`. Both have been live on Arc testnet since 5 November 2026, holding 20 USDC each with alerts on, and on 19 November 2026 the primary executed its first slash ([keeper.js:3-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L3-L27), [operations-runbook.md:832-833](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L832-L833)).
- **Distribution**: 75% burned and 25% to the victim; the reporter gets nothing. Proceeds are credited and must be claimed.
- **Consequences**: Identity becomes permanently slashed; reputation is zeroed.

```mermaid
flowchart TD
File["Committee files slash"] --> Suspend["Agent suspended + stake frozen"]
Suspend --> Window{"Challenge window active?"}
Window --> |No| Execute["Anyone executes slash"]
Window --> |Yes| Dispute{"Operator disputes?"}
Dispute --> |Yes| Resolve["Admin resolves dispute"]
Dispute --> |No| Execute
Resolve --> Uphold{"Uphold?"}
Uphold --> |Yes| Settle["Ruling settles the slash"]
Uphold --> |No| Drop["Proposal dropped"]
Execute --> Split["Burn 75%, credit victim 25%"]
Settle --> Split
Split --> Terminal["Identity slashed, reputation zeroed"]
```

**Diagram sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)
- [slash-drill.md:279-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L279-L307)

**Section sources**
- [SigvaraStaking.sol:482-541](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L482-L541)
- [SigvaraStaking.sol:737-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L737-L800)
- [slash-drill.md:279-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L279-L307)

### Appeal Process for False Positives
Appeal mechanisms exist at two levels:

- **Score appeals**: During the reputation challenge window, the committee can reject a proposed score. If rejected, the existing finalized score remains untouched.
- **Slash appeals**: An operator can dispute a slash, freezing the stake and moving the proposal to a disputed state. On main the admin then upholds or drops the slash, and can also veto it outright. If nobody rules, anyone can expire the dispute after the resolution period, lifting the freeze.

Important constraints:
- Disputing does not cancel the slash automatically and does not reinstate the agent.
- The stake remains locked while the dispute is open.
- `expireDispute` prevents an unruled dispute from locking the stake indefinitely; on main `expireSlash` does the same for a slash nobody executed.

**Section sources**
- [SigvaraReputation.sol:520-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L520-L538)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [slash-drill.md:230-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/slash-drill.md#L230-L265)

### Integration with Watchdog Scanners and Automated Monitoring
- **Watchdog scanners**: Report flags to the primary oracle, influencing the community factor and potentially lowering the total score.
- **Checker**: Recomputes scores independently and records divergences when it disagrees with the primary’s proposal. It does not overwrite live proposals.
- **Watcher**: Polls the checker for divergences, re-reads chain state to confirm whether a proposal is still actionable, and sends alerts to the committee before the challenge window closes. It also emits final warnings as the window nears expiration, and relays the disputes a checker lists even while that checker reports itself not ok.

```mermaid
sequenceDiagram
participant WD as "Watchdog Scanner"
participant ORA as "Primary Oracle"
participant CHK as "Checker"
participant WAT as "Watcher"
participant CMT as "Committee"
participant CHN as "SigvaraReputation"
WD->>ORA : "Flags"
ORA->>CHN : "Proposes score"
CHK->>CHN : "Reads the pending score"
CHK-->>CHK : "Recompute and compare"
CHK->>CHK : "Record divergence if disagreeing"
WAT->>CHK : "Poll /divergence"
WAT->>WAT : "Classify actionable/expired/superseded/closed"
WAT-->>CMT : "Alert to reject before window closes"
```

**Diagram sources**
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)
- [watcher.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L1-L29)
- [watcher-policy.js:25-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L25-L48)

**Section sources**
- [architecture.md:102-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L102-L141)
- [watcher.js:155-276](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L155-L276)
- [watcher-policy.js:25-172](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L25-L172)

### Rate Limiting and Abuse Prevention
- **Outcome gating**: Outcomes require a credential or the payer's signature, so a stranger cannot record a negative, which prevents free denial-of-service attacks. Since 11 November 2026 the testnet operators take a payer's signed "not delivered"; ADR 0011 holds each for 7 days, and a full refund from the agent cancels it.
- **Pull-based evidence**: Operators scan chain logs independently, reducing reliance on a single delivery channel and mitigating silent failures.
- **Per-payer caps and deduplication**: Prevent wash trading and double-counting across multi-recipient transfers.
- **Watcher safeguards**: The watcher treats checker silence as a finding and warns when the checker is unhealthy or too slow to see proposals before they expire. The warning does not hold back what an unhealthy checker still lists, a `/health` answering 503 included: each dispute is re-read on chain and paged while it can still be rejected ([watcher.js:208-212](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L208-L212)).

**Section sources**
- [0003-evidence-intake.md:52-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L52-L90)
- [0003-evidence-intake.md:120-180](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L120-L180)
- [watcher-policy.js:77-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher-policy.js#L77-L125)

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
- [architecture.md:12-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L42)
- [SigvaraStaking.sol:31-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L45)
- [SigvaraReputation.sol:14-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L77)

**Section sources**
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)

## Performance Considerations
- **Chain log scanning**: Pulling payment evidence requires per-operator log queries. Backoff and pacing are used to respect RPC rate limits. A span a node refuses for its size is read in halves.
- **Watcher polling**: The watcher polls at configurable intervals and avoids noisy notifications by tracking alert keys and escalation states.
- **Divergence pruning**: Divergences older than a maximum age are pruned to keep storage bounded and ensure only relevant evidence is considered.

Recommendations:
- Ensure all operators enable pull-based payment scanning consistently to avoid asymmetry.
- Tune watcher poll intervals and final warning thresholds to match the challenge window cadence.
- Monitor checker health and epoch completion to avoid false assurance from stale data.

**Section sources**
- [0003-evidence-intake.md:80-86](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0003-evidence-intake.md#L80-L86)
- [watcher.js:49-63](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L49-L63)
- [store.js:1520-1555](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1520-L1555)

## Troubleshooting Guide
Common issues and resolutions:

- **Committee cannot reject a score**: Verify the proposal is still within the challenge window. Once expired, the committee loses the ability to reject.
- **Dispute freeze persists**: Check whether the dispute was ruled on (by the admin) or whether the dispute resolution period has elapsed. Anyone can expire an unresolved dispute after the period.
- **Slash cannot be filed**: On main `initiateSlash` reverts with `SlashCooldownActive` for one challenge period after a proposal against the agent was dropped.
- **Slash execution fails early**: Ensure the challenge window has fully elapsed before calling executeSlash.
- **Proceeds not received**: Slash proceeds are credited, not pushed. A victim claims its share with `claimSlashProceeds()`, as does a reporter that still holds a credit from a slash executed before 2 November 2026.
- **Watcher not alerting**: Confirm the checker is healthy, completing epochs, and fast enough to see proposals before they expire. Also verify webhook configuration and payload compatibility.

Operational checks:
- Read pending score state and challenge window from `SigvaraReputation`.
- Inspect slash proposal state and deadlines from `SigvaraStaking`.
- Validate identity status and slash suspension lock from `SigvaraIdentity`.

**Section sources**
- [SigvaraReputation.sol:460-538](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L460-L538)
- [SigvaraStaking.sol:553-628](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L553-L628)
- [SigvaraIdentity.sol:346-399](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L346-L399)
- [watcher.js:119-148](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L119-L148)

## Conclusion
Community flag processing in Sigvara integrates watchdog-scanner inputs, oracle scoring, Merkle-backed evidence, and a robust governance path. Flags influence community standing and can lead to divergence detection, committee review, and, ultimately, slashing when warranted. The design emphasizes verifiability, time-bound windows, and economic accountability: bonds are frozen, stakeholders are rewarded, and misbehaving agents face terminal consequences. Automated monitoring ensures human decision-makers receive timely alerts, while evidence integrity and rate-limiting measures protect the system from abuse.
