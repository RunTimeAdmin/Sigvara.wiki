# System Overview

<cite>
**Referenced Files in This Document**
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [0001-erc8004-as-identity-layer.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md)
- [oracle README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SigvaraOracleBond.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol)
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
Sigvara is the computed-reputation and staked-slashing layer built on top of ERC-8004. ERC-8004 provides canonical agent identity and a raw feedback ledger; Sigvara turns that feedback plus its own signals into one normalized, slashable score. The system separates computation from storage: the oracle computes scores off-chain, while smart contracts store finalized scores, manage bonds, and enforce slashing.

The high-level design answers three questions:
- How does an agent earn reputation? Through payment-backed attestations, on-chain payments, watchdog flags, ERC-8004 feedback, counterparty standing, and verified tenure.
- How is trust enforced? Through bonded operators, a challenge window around proposed scores, and economic slashing that zeroes an agent’s reputation.
- Why this architecture? It avoids centralizing computation or identity, keeps finalization permissionless, and makes scores auditable through Merkle evidence roots.

**Section sources**
- [architecture.md:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L8)
- [0001-erc8004-as-identity-layer.md:1-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L1-L67)

## Project Structure
At a system level, Sigvara consists of:
- Smart contracts for identity, reputation, staking, and operator bonding.
- An off-chain oracle process that scans chain data, computes scores, and proposes them.
- A checker process that independently recomputes pending scores and records disagreements.
- A watcher process that monitors checker divergence and escalates before challenge windows close.
- Client applications and SDKs that read finalized scores and gate access by thresholds.

```mermaid
graph TB
subgraph "Smart Contracts"
ID["SigvaraIdentity"]
REP["SigvaraReputation"]
STK["SigvaraStaking"]
OBOND["SigvaraOracleBond"]
end
subgraph "Off-Chain Processes"
ORA["Primary Oracle"]
CHK["Checker"]
WAT["Watcher"]
end
subgraph "External Systems"
E8004["ERC-8004 Identity + Reputation"]
CHAIN["Blockchain RPC"]
CLIENTS["Client Applications / SDK"]
end
E8004 --> ORA
CHAIN --> ORA
ORA --> REP
STK --> REP
OBOND --> REP
CHK --> REP
WAT --> CHK
CLIENTS --> REP
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)
- [SigvaraReputation.sol:23-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L23-L78)
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L30-L43)
- [SigvaraOracleBond.sol:11-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L11-L33)

**Section sources**
- [architecture.md:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L40)
- [oracle README.md:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1-L10)

## Core Components
Sigvara’s core components are:
- **ERC-8004 identity layer**: Canonical agent identity and raw feedback.
- **SigvaraIdentity**: Legacy identity extension used for slash status and operator metadata.
- **SigvaraReputation**: On-chain anchor for computed scores, maturity, evidence roots, and optimistic proposal/finalize flow.
- **SigvaraStaking**: Agent stake, unbonding, slash initiation/dispute, and execution with reputation zeroing.
- **SigvaraOracleBond**: Operator performance bond registry that gates who may propose scores when enabled.
- **Oracle processes**: Primary oracle, checker, and watcher running on separate hosts and RPC providers.

Key responsibilities:
- ERC-8004 supplies identity and external feedback.
- SigvaraReputation stores and serves the normalized score.
- SigvaraStaking backs agents with stake and destroys reputation on slash.
- SigvaraOracleBond backs operators with a bond and can demote underbonded operators.
- The oracle network computes and proposes scores; the checker audits; the watcher escalates.

**Section sources**
- [0001-erc8004-as-identity-layer.md:22-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L22-L60)
- [SigvaraIdentity.sol:20-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L20-L62)
- [SigvaraReputation.sol:23-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L23-L78)
- [SigvaraStaking.sol:30-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L30-L43)
- [SigvaraOracleBond.sol:11-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L11-L33)

## Architecture Overview
The signal flow starts with payment attestations and ends with a finalized, matured reputation score.

```mermaid
sequenceDiagram
participant Platform as "Payment Platform"
participant Oracle as "Primary Oracle"
participant Chain as "Blockchain"
participant ERC8004 as "ERC-8004"
participant Rep as "SigvaraReputation"
participant Stk as "SigvaraStaking"
participant Client as "Client Application"
Platform->>Oracle : "Submit attestation with settlement transaction"
Oracle->>Chain : "Verify transfer to agent address"
Chain-->>Oracle : "Transfer log confirms payer, amount, block"
Oracle->>ERC8004 : "Read linked agent feedback (externalScore)"
ERC8004-->>Oracle : "Normalized external feedback"
Oracle->>Rep : "Propose score + evidence root"
Note over Rep : "Challenge window opens"
Client->>Rep : "Query getTotalScore / meetsThreshold"
Rep-->>Client : "Matured spendable score"
Stk->>Rep : "Slash → zero reputation"
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)
- [oracle README.md:184-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L184-L246)
- [SigvaraReputation.sol:317-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L317-L431)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L545-L591)

### Optimistic Scoring Model
The scoring model is optimistic:
- The oracle proposes a score with an evidence root.
- A challenge window opens.
- During the window, the slashing committee can reject a bad proposal.
- After the window, anyone can finalize the score.
- Finalization applies maturity so the score becomes spendable gradually.

This design keeps proposal authority flexible while ensuring finalization cannot be held hostage by any single party.

```mermaid
flowchart TD
Start(["Epoch begins"]) --> Compute["Oracle computes six factors"]
Compute --> Propose["Propose score + evidence root"]
Propose --> Window{"Challenge window open?"}
Window --> |Yes| Reject{"Committee rejects?"}
Reject --> |Yes| Discard["Discard pending score"]
Reject --> |No| Wait["Wait for window to close"]
Window --> |No| Finalize["Anyone finalizes score"]
Finalize --> Mature["Apply maturity curve"]
Mature --> Live["Score available to consumers"]
Discard --> End(["End"])
Live --> End
```

**Diagram sources**
- [SigvaraReputation.sol:39-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L39-L78)
- [SigvaraReputation.sol:317-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L317-L431)
- [reputation-model.md:343-360](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L343-L360)

**Section sources**
- [architecture.md:76-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L76-L90)
- [SigvaraReputation.sol:317-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L317-L431)

### Three-Process Architecture
Sigvara intentionally runs three processes on separate hosts with different RPC providers:
- **Primary oracle**: Computes and proposes scores. Holds signing key and state.
- **Checker**: Recomputes pending scores independently and records disagreement. Holds signing key and own state.
- **Watcher**: Polls checker divergence and escalates before challenge windows close. Holds no private key.

Separation prevents shared infrastructure failures from hiding divergence and ensures a compromised watcher cannot touch the protocol.

```mermaid
graph LR
PHost["Primary Host<br/>Circle RPC"] --> PORACLE["Primary Oracle"]
CHost["Checker Host<br/>QuickNode RPC"] --> CHECKER["Checker"]
WHost["Watcher Host<br/>dRPC"] --> WATCHER["Watcher"]
PORACLE --> REP["SigvaraReputation"]
CHECKER --> REP
WATCHER --> CHECKER
```

**Diagram sources**
- [architecture.md:92-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L92-L125)
- [oracle README.md:519-594](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L519-L594)

**Section sources**
- [architecture.md:92-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L92-L125)
- [oracle README.md:597-646](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L597-L646)

### Bonded Operator System
When enabled, only admitted and bonded operators may propose scores. The operator bond registry tracks deposits, admission, unbonding, slashing, and active status. If an operator’s bond drops below the required amount, it is demoted out of the active set until it tops up and is re-admitted.

```mermaid
classDiagram
class SigvaraOracleBond {
+depositBond(amount)
+admit(operator)
+initiateUnbond()
+withdrawBond()
+slash(operator, amount)
+isActiveOperator(operator) bool
}
class SigvaraReputation {
+proposeReputation(didHash, data, evidenceRoot)
+finalizeReputation(didHash)
+setOperatorBond(address)
-_requireBondedOracle()
}
SigvaraReputation --> SigvaraOracleBond : "checks isActiveOperator"
```

**Diagram sources**
- [SigvaraOracleBond.sol:136-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L136-L261)
- [SigvaraReputation.sol:511-515](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L511-L515)

**Section sources**
- [SigvaraOracleBond.sol:11-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L11-L33)
- [SigvaraOracleBond.sol:136-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L136-L261)
- [SigvaraReputation.sol:511-515](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L511-L515)

## Detailed Component Analysis

### ERC-8004 Integration
ERC-8004 is the canonical identity layer. Sigvara deprecated its own `did:sigvara` registry as the primary registration path and instead uses ERC-8004 for identity, while retaining SigvaraReputation as the computed-score anchor and SigvaraStaking for staking and slashing.

The integration points are:
- ERC-8004 Identity Registry provides canonical agent identity.
- ERC-8004 Reputation Registry provides raw signed feedback.
- Sigvara reads ERC-8004 feedback to compute `externalScore`.
- CounterAudit publishes outcomes to both the oracle and ERC-8004, but double-counting is prevented by excluding CounterAudit’s tagged feedback from the normalizer.

```mermaid
graph TB
CA["CounterAudit"] --> ERREP["ERC-8004 Reputation Registry"]
CA --> ORA["Sigvara Oracle"]
ERID["ERC-8004 Identity Registry"] --> ORA
ERREP --> ORA
ORA --> REP["SigvaraReputation"]
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)
- [architecture.md:127-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L127-L135)
- [0001-erc8004-as-identity-layer.md:22-60](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L22-L60)

**Section sources**
- [0001-erc8004-as-identity-layer.md:1-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0001-erc8004-as-identity-layer.md#L1-L67)
- [architecture.md:127-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L127-L135)

### Signal Flow from Attestations to Scores
The complete signal path is:
1. A platform submits an attestation with a settlement transaction.
2. The oracle verifies the transfer on-chain and extracts the payer from the log.
3. The oracle reads ERC-8004 feedback for linked agents.
4. The oracle computes six factors: fee activity, success rate, tenure, external trust, community, and propagation.
5. The oracle proposes a score and evidence root.
6. Consumers read the matured score; slashing can zero it.

```mermaid
flowchart TD
A["Payment Attestation"] --> B["On-chain Transfer Verification"]
B --> C["Payer Extraction from Log"]
C --> D["Factor Computation"]
D --> E["Evidence Root Construction"]
E --> F["Propose Score"]
F --> G["Challenge Window"]
G --> H["Finalize Score"]
H --> I["Matured Score"]
I --> J["Consumer Gate"]
K["Slashing"] --> L["Zero Reputation"]
```

**Diagram sources**
- [oracle README.md:184-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L184-L246)
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [SigvaraReputation.sol:317-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L317-L431)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L545-L591)

**Section sources**
- [architecture.md:42-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L42-L90)
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [oracle README.md:184-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L184-L246)

### Six-Factor Reputation Model
The reputation score is deterministic and bounded between 0 and 100. The six factors are:
- Fee Activity: up to 20 points from verified settled payments.
- Success Rate: up to 15 points from outcome attestations.
- Tenure: up to 30 points from span of verified paid activity and recency.
- External Trust: up to 25 points from normalized ERC-8004 feedback.
- Community: up to 5 points reduced by unresolved flags.
- Trust Propagation: up to 5 points inherited from counterparties’ external standing.

Only bonded agents are scored. New agents start with no score and must post minimum stake before being eligible.

```mermaid
graph TB
FA["Fee Activity ≤ 20"] --> SUM["Total Score ≤ 100"]
SR["Success Rate ≤ 15"] --> SUM
TN["Tenure ≤ 30"] --> SUM
ET["External Trust ≤ 25"] --> SUM
CM["Community ≤ 5"] --> SUM
PR["Propagation ≤ 5"] --> SUM
```

**Diagram sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [reputation-model.md:258-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L258-L303)

**Section sources**
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [reputation-model.md:258-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L258-L303)

### Maturity and Spendability
A score is earned immediately upon finalization but becomes spendable over time. The matured score climbs toward the earned score at a fixed daily rate. Falls are immediate. Transfers restart maturity to prevent aged identities from becoming liquid commodities.

```mermaid
flowchart TD
Earned["Earned Score"] --> Anchor["Anchor at Last Finalize"]
Anchor --> Rise["Gradual Rise Over Time"]
Rise --> Spendable["Spendable Score"]
Fall["Fall in Earned Score"] --> Immediate["Immediate Effect"]
Transfer["Agent Transfer"] --> Reset["Restart Maturity Clock"]
```

**Diagram sources**
- [SigvaraReputation.sol:573-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L573-L627)
- [reputation-model.md:222-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L222-L257)

**Section sources**
- [SigvaraReputation.sol:573-627](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L573-L627)
- [reputation-model.md:222-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L222-L257)

### Slashing and Economic Finality
Slashing is the mechanism that makes reputation meaningful:
- A slashing committee initiates a slash.
- The agent is suspended during the challenge period.
- The operator may dispute.
- If undisputed, anyone can execute the slash.
- Execution burns part of the stake, rewards the victim and reporter, marks the agent slashed, and zeros reputation.

```mermaid
stateDiagram-v2
[*] --> Active
Active --> Suspended : "Slash initiated"
Suspended --> Disputed : "Operator disputes"
Disputed --> Executed : "Committee upholds"
Disputed --> Cancelled : "Committee drops"
Executed --> Slashed : "Reputation zeroed"
Cancelled --> Active : "If still bonded"
Slashed --> [*]
```

**Diagram sources**
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)
- [reputation-model.md:306-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L306-L315)

**Section sources**
- [SigvaraStaking.sol:405-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L405-L591)
- [reputation-model.md:306-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L306-L315)

## Dependency Analysis
The system has clear dependency boundaries:
- ERC-8004 is external and provides identity and raw feedback.
- SigvaraIdentity manages agent metadata and slash status.
- SigvaraReputation depends on SigvaraIdentity and optionally SigvaraOracleBond.
- SigvaraStaking depends on SigvaraIdentity and SigvaraReputation.
- The oracle depends on chain RPCs, ERC-8004 endpoints, and contract interfaces.
- The checker depends on the same contracts but never overwrites live proposals.
- The watcher depends on the checker HTTP API and chain state.

```mermaid
graph TB
E8004["ERC-8004"] --> ORA["Oracle"]
CHAIN["Blockchain"] --> ORA
ORA --> REP["SigvaraReputation"]
REP --> ID["SigvaraIdentity"]
REP --> OBOND["SigvaraOracleBond"]
STK["SigvaraStaking"] --> REP
STK --> ID
CHK["Checker"] --> REP
WAT["Watcher"] --> CHK
```

**Diagram sources**
- [SigvaraReputation.sol:10-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L10-L20)
- [SigvaraStaking.sol:11-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L11-L28)
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)

**Section sources**
- [SigvaraReputation.sol:10-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L10-L20)
- [SigvaraStaking.sol:11-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L11-L28)
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)

## Performance Considerations
- The oracle scans events in chunks with backoff and persists state atomically to survive restarts.
- Evidence reconstruction is expensive; the oracle caches `/evidence` responses and rate-limits unauthenticated readers.
- Maturity accrues on read, so an outage cannot hold an honest agent below its earned score indefinitely.
- The checker comparison uses a tolerance to absorb float drift, which is acknowledged as a trade-off rather than perfect determinism.
- Payment scanning ships off by default (`PAYMENT_SCAN_ENABLED=0`) because enabling it changes scores and has to be done on every operator or none. It has been **enabled on both live operators since 3 October 2026**, forward-only from a recent block.
## Troubleshooting Guide
Common operational issues and their signals:
- **Stale scoring**: Health endpoint returns 503 if no successful epoch occurred within twice the epoch interval.
- **State persistence failure**: Health reports `statePersisted: false`; attestations accepted locally may be lost on restart.
- **Checker divergence**: Checker exposes `/divergence`; watcher alerts when a divergence is actionable and again near the challenge window close.
- **RPC unreliability**: Payment scan canaries distinguish empty ranges from broken queries; pacing avoids RPC refusal storms.
- **Missing ERC-8004 feed**: Health reports `externalFeed` as disabled, configured, or unreachable; external score renders zero in multiple unrelated situations.

Operational recommendations:
- Monitor `/health`, `/metrics`, and watcher alerts.
- Ensure the checker epoch cadence is shorter than half the challenge window.
- Run the watcher on a separate host from the checker.
- Keep evidence endpoints reachable so third parties can audit scores without trusting the operator.

**Section sources**
- [oracle README.md:71-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L71-L147)
- [oracle README.md:492-517](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L492-L517)
- [oracle README.md:597-646](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L597-L646)
- [oracle README.md:700-768](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L700-L768)

## Conclusion
Sigvara’s system overview centers on a clean separation of concerns: ERC-8004 owns canonical identity and raw feedback, Sigvara computes a normalized reputation score, and staking/slashing gives that score economic meaning. The three-process oracle architecture isolates computation, auditing, and escalation across hosts and RPC providers. The optimistic scoring model balances liveness and security by allowing permissionless finalization while giving a committee a challenge window to reject bad proposals. The bonded operator system adds another layer of accountability for who may propose scores. Together, these choices make Sigvara auditable, slashable, and resilient against single-point failures.
