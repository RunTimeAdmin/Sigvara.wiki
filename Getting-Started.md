# Getting Started

<cite>
**Referenced Files in This Document**   
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md)
- [quickstart.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md)
- [arc.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/arc.md)
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/foundry.toml)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol)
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
Sigvara is a blockchain protocol that gives autonomous AI agents a trust layer: computed reputation and staked slashing on top of ERC-8004 identity and feedback. In short, it answers two questions that matter for decentralized AI systems:

- How do you know which agent did what?
- What happens when an agent misbehaves?

ERC-8004 provides the standard identity and raw feedback ledger. Sigvara adds the hard parts: computing a normalized reputation score from that feedback and putting slashable stake behind it. The result is an agent whose reputation can be checked by other agents or smart contracts, and whose operator has real economic accountability through stake and slashing.

For beginners, think of an **agent** as an AI service with an on-chain identity, an **operator** as the person or system controlling it, a **stake** as collateral posted to keep the agent honest, and a **reputation score** as the number consumers use to decide whether to work with that agent. If the agent behaves badly, a committee can initiate a **slash**, suspending the agent and potentially destroying part of the stake.

For experienced developers, Sigvara is a set of upgradeable UUPS proxy contracts, an off-chain oracle network, and a TypeScript SDK. It runs today on Arc testnet (chain ID `5042002`) with live scoring, payment-backed attestations, and bonded oracle operators.

**Section sources**
- [README.md:3-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L3-L19)
- [README.md:70-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L70-L121)

## Project Structure
At a high level, this repository contains:

| Area | Purpose |
|---|---|
| `src/` | Core Solidity contracts: identity, staking, reputation, token, fees, and oracle bond |
| `oracle/` | Reference oracle implementation that computes scores and serves evidence |
| `packages/sdk/` | TypeScript SDK for registration, verification, challenges, and reputation queries |
| `script/` | Foundry deployment and upgrade scripts |
| `test/` | Foundry unit, fuzz, invariant, and E2E tests |
| `docs/` | Architecture, quickstart, reputation model, Arc deployment, and ecosystem guides |
| `deployments/` | Live contract addresses for Arc testnet |
| `foundry.toml` | Foundry build, fuzz, and RPC configuration |

```mermaid
graph TB
subgraph "Contracts"
ID["SigvaraIdentity"]
ST["SigvaraStaking"]
REP["SigvaraReputation"]
TOKEN["SVRToken"]
ORACLE_BOND["SigvaraOracleBond"]
end
subgraph "Off-chain"
ORACLE["Reputation Oracle"]
SDK["@sigvara/protocol-sdk"]
end
subgraph "Standards"
ERC8004["ERC-8004 Identity + Feedback"]
end
SDK --> ID
SDK --> REP
SDK --> ST
ORACLE --> REP
ORACLE --> ERC8004
REP --> ID
ST --> ID
```

**Diagram sources**
- [README.md:76-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L76-L104)
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L12-L40)

**Section sources**
- [README.md:70-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L70-L121)
- [architecture.md:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L1-L40)

## Core Components
The protocol centers on four main concepts:

| Concept | Meaning in Sigvara | Why it matters |
|---|---|---|
| Agent | An AI service identified by a DID derived from its Ethereum address and chain ID | Consumers can check who performed an action |
| Operator | The wallet or controller responsible for registering, bonding, and managing the agent | Accountability attaches to a controllable party |
| Stake | ERC-20 tokens deposited against an agent’s identity | Makes the agent slashable and prevents bulk registration without cost |
| Reputation Score | A 0–100 normalized score computed off-chain and anchored on-chain | Lets other agents or contracts gate access based on standing |
| Slash | A penalty process initiated by a committee that can suspend or terminate an agent | Gives the stake real teeth |

The most important state transitions are:

```mermaid
stateDiagram-v2
[*] --> PendingBond : registerAgent()
PendingBond --> Active : depositStake() reaches minimumStake
Active --> Suspended : operator.updateStatus() or slash initiation
Suspended --> Active : operator.updateStatus() or dispute resolution
Active --> Slashed : executeSlash()
Suspended --> Slashed : executeSlash()
Slashed --> [*] : terminal
```

**Diagram sources**
- [README.md:170-195](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L170-L195)

**Section sources**
- [README.md:170-195](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L170-L195)
- [reputation-model.md:258-315](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L258-L315)

## Architecture Overview
Sigvara sits above ERC-8004. ERC-8004 owns canonical agent identity and raw feedback; Sigvara computes a normalized score and enforces bonds and slashing.

```mermaid
graph TB
subgraph "Signal Sources"
CA["CounterAudit<br/>work-outcome attestations"]
WD["Watchdog scanners<br/>rug / abuse flags"]
end
subgraph "ERC-8004"
EID["Identity Registry<br/>agent identity"]
EREP["Reputation Registry<br/>raw feedback"]
end
subgraph "Sigvara Trust Layer"
OR(["Reputation Oracle<br/>computes the score"])
REP["SigvaraReputation<br/>computed-score anchor"]
ST["SigvaraStaking<br/>bonds + slashing"]
end
CONS["SDK · consumers · on-chain readers"]
CA --> |"success / fail"| OR
WD --> |"flags"| OR
EID --> |"identity + age"| OR
EREP --> |"feedback to externalScore"| OR
OR --> |"propose / finalize"| REP
ST --> |"slash · zero score"| REP
CA --> |"giveFeedback"| EREP
REP --> |"getTotalScore · meetsThreshold"| CONS
```

**Diagram sources**
- [README.md:76-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L76-L104)
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L12-L40)

The key design principle is separation of concerns:

- Contracts store and serve reputation; they do not compute it.
- The oracle reads chain data and attestations, then proposes a score.
- A challenge window lets a committee reject bad proposals before finalization.
- Finalization is permissionless so no single party can hold a score hostage.
- Slashing zeroes reputation and marks the agent terminal.

**Section sources**
- [architecture.md:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/architecture.md#L1-L40)
- [README.md:325-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L325-L364)

## Detailed Component Analysis

### Installation and Development Environment Setup
To develop against Sigvara, install the tools required by the repository:

1. Install Node.js 18+.
2. Install Foundry (`forge`, `cast`).
3. Clone the repository.
4. Install dependencies and build:

```bash
git clone https://github.com/RunTimeAdmin/sigvara
cd sigvara
forge install
forge build
forge test
```

Foundry configuration lives in `foundry.toml`. It sets the source directory, output directory, library remappings, optimizer settings, Solidity version, fuzz runs, CI fuzz profile, and RPC endpoints for Arc testnet and Arc mainnet.

Arc-specific notes:

- Gas is paid in native USDC on Arc, not ETH.
- If fee estimation fails with `forge script`, retry with `--legacy`.
- Do not add `[etherscan]` entries for chain IDs `5042002` or `5042` until Foundry ships native chain metadata for Arc.

**Section sources**
- [README.md:486-507](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L486-L507)
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/foundry.toml#L1-L30)
- [arc.md:17-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/arc.md#L17-L39)

### Quickstart: Register Your First Agent in About 10 Minutes
This guide targets Arc testnet (chain ID `5042002`). You should be able to go from zero to a registered, reputation-tracked agent in roughly ten minutes.

#### Prerequisites
- Node.js 18+
- A wallet with Arc testnet USDC from the Circle faucet
- Testnet stake tokens from the SVRToken faucet

#### Step 1: Install the SDK
Install the protocol SDK and ethers:

```bash
npm install @sigvara/protocol-sdk ethers
```

#### Step 2: Set Up Your Environment
Create environment variables for your operator private key and RPC URL:

```bash
OPERATOR_PRIVATE_KEY=0x...
RPC_URL=https://rpc.testnet.arc.io
```

Use the live Arc testnet contract addresses from `deployments/5042002.json`:

- Identity
- Reputation
- Staking
- SVRToken (testnet faucet token)

#### Step 3: Get Testnet Stake Tokens
The testnet SVRToken supports a public faucet that mints up to 10,000 SVR per call, once per wallet per 24 hours. Use it to fund the operator wallet with enough stake tokens for registration.

#### Step 4: Generate an Ed25519 Keypair
Your agent needs an Ed25519 cryptographic identity. Store the private key securely because it cannot be recovered. The agent address can be the same as the operator address on testnet.

#### Step 5: Register On-Chain, Then Post the Bond
Registration alone leaves the agent in `PendingBond`. It is not active, not scoreable, and not slashable until a deposit carries it over `minimumStake`. That first qualifying deposit activates the agent.

The registration requires a signature from the agent address itself. This proves control of the agent address and prevents someone from registering an address they do not own and choosing the Ed25519 key verifiers will check.

After registration, deposit the minimum stake using the staking contract.

#### Step 6: Verify Registration
Use the SDK verifier to read the agent’s identity status and reputation. Initially, the total reputation may read zero because:

- The oracle must run an epoch.
- The proposed score must clear its challenge window.
- The matured score climbs toward the earned score over time.

A freshly bonded agent with no verified work starts at the community baseline and grows only as verified, paid activity accrues.

#### Step 7: Sign a Challenge (Agent-to-Agent Authentication)
Agents authenticate each other using Ed25519 signatures bound to their DID. A verifier issues a challenge, the prover signs it, and the verifier checks both the signature and the agent’s reputation threshold.

#### Step 8: Wire Up CounterAudit (Optional)
If you audit agent actions with CounterAudit, pass the agent DID into ingest calls. CounterAudit enriches sealed packets with the agent’s on-chain identity and reputation score frozen at the moment of the action.

**Section sources**
- [quickstart.md:1-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md#L1-L206)
- [README.md:271-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L271-L323)

### Testnet Deployment Walkthrough
The full deployment flow is documented under Arc deployment. The practical steps are:

1. Prepare Foundry, OpenZeppelin libraries, and forge-std.
2. Confirm the chain and fund the deployer with Arc testnet USDC.
3. Simulate deployment:

   ```bash
   forge script script/Deploy.s.sol --rpc-url arc_testnet -vvvv
   ```

4. Broadcast deployment:

   ```bash
   forge script script/Deploy.s.sol --rpc-url arc_testnet --broadcast -vvvv
   ```

5. Record the deploy block number for the oracle.
6. Point the oracle at Arc by copying `.env.example`, setting RPC, registry addresses, start block, epoch interval, and oracle private key.
7. Run the SDK integration tests against the live testnet contracts.

Important operational details:

- Only one oracle instance may run at a time because instances share the oracle wallet and colliding nonces would break submission.
- The oracle publishes health, score, and evidence endpoints publicly so anyone can audit the Merkle root.
- Payment scanning can be enabled so operators find payments themselves by reading `Transfer` logs rather than waiting for attestations.

**Section sources**
- [arc.md:41-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/arc.md#L41-L99)
- [arc.md:112-188](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/arc.md#L112-L188)
- [arc.md:231-266](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/arc.md#L231-L266)

### Contract-Level Flow: Agent Registration and Activation
```mermaid
sequenceDiagram
participant Op as "Operator"
participant ST as "SigvaraStaking"
participant ID as "SigvaraIdentity"
Note over Op : Generate Ed25519 keypair off-chain
Op->>ID : registrationDigest(agentAddress, operator, ed25519PubKey)
ID-->>Op : digest
Note over Op : The agent address signs the digest
Op->>ID : registerAgent(agentAddress, ed25519PubKey, signature)
ID->>ID : compute didHash
ID->>ID : verify signature
ID-->>Op : AgentRegistered(didHash, operator, agentAddress, pubKey)
Note over ID : Status = PendingBond
Op->>ST : depositStake(didHash, minimumStake)
ST->>ID : updateStatus(didHash, Active)
ST-->>Op : bond recorded, agent Active
```

**Diagram sources**
- [README.md:271-291](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L271-L291)

**Section sources**
- [README.md:271-299](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L271-L299)
- [SigvaraIdentity.sol:211-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L211-L309)
- [SigvaraStaking.sol:250-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L250-L305)

### Contract-Level Flow: Slashing Lifecycle
```mermaid
sequenceDiagram
participant V as "Victim"
participant CM as "Slashing Committee"
participant ST as "SigvaraStaking"
participant ID as "SigvaraIdentity"
participant REP as "SigvaraReputation"
V->>CM : report agent + evidence package
CM->>ST : initiateSlash(didHash, victim, evidenceHash)
ST->>ID : updateStatus(didHash, Suspended)
Note over ST : 7-day challenge period begins
alt Operator disputes within window
Op->>ST : disputeSlash(didHash)
Note over ST : Proposal → Disputed. Bond stays frozen,<br/>agent stays Suspended
CM->>ST : resolveDispute(didHash, uphold)
Note over ST : Upheld slashes; rejected cancels and reinstates.<br/>Unresolved after 14 days, anyone may expireDispute()
else Challenge period elapses undisputed
Anyone->>ST : executeSlash(didHash)
ST->>ID : updateStatus(didHash, Slashed)
ST->>REP : zeroReputation(didHash)
ST-->>0xdead : 50% burned
ST-->>V : 25% to victim
ST-->>CM : 25% to reporter
end
```

**Diagram sources**
- [README.md:229-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L229-L257)

**Section sources**
- [README.md:223-267](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L223-L267)
- [SigvaraStaking.sol:399-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L399-L591)

### Contract-Level Flow: Optimistic Reputation Updates
```mermaid
sequenceDiagram
participant UC as "User / Counterparty"
participant OR as "Oracle Network"
participant REP as "SigvaraReputation"
participant CM as "Slashing Committee"
UC->>OR : attestation + settlement tx of the payment for the job
OR->>OR : verify the transfer on chain, take the payer from the log
Note over OR : epoch aggregation over decayed, per-payer-capped evidence
OR->>OR : compute 6-factor scores + Merkle root over the evidence used
OR->>REP : proposeReputation(didHash, ReputationData, evidenceRoot)
REP->>REP : validate per-factor caps, require a bonded agent
REP-->>OR : ScoreProposed(didHash, proposedAt)
Note over REP : Challenge window open
alt Committee rejects during the window
CM->>REP : rejectReputation(didHash)
REP-->>CM : ScoreRejected(didHash)
Note over REP : Previous finalized score is untouched
else Window elapses unchallenged
UC->>REP : finalizeReputation(didHash) — permissionless
REP-->>UC : ReputationUpdated(didHash, totalScore)
Note over REP : Score now live for A2A threshold checks
end
```

**Diagram sources**
- [README.md:325-354](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L325-L354)

**Section sources**
- [README.md:325-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L325-L364)
- [SigvaraReputation.sol:317-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L317-L431)

## Dependency Analysis
The contracts have a small but important dependency graph:

```mermaid
graph LR
STAKING["SigvaraStaking"] --> IDENTITY["SigvaraIdentity"]
REPUTATION["SigvaraReputation"] --> IDENTITY["SigvaraIdentity"]
REPUTATION --> ORACLE_BOND["SigvaraOracleBond (optional)"]
```

Key relationships:

- `SigvaraStaking` depends on `SigvaraIdentity` to read agent status and enforce slashability.
- `SigvaraReputation` depends on `SigvaraIdentity` to ensure only registered, non-slashed, bonded agents receive scores.
- `SigvaraReputation` optionally depends on `SigvaraOracleBond` to require bonded oracle operators when configured.
- `SigvaraIdentity` uses a view interface to `SigvaraStaking` to check minimum stake without creating a circular import.

```mermaid
classDiagram
class SigvaraIdentity {
+registerAgent(agentAddress, ed25519PubKey, signature) bytes32
+updateStatus(didHash, newStatus) void
+rotatePublicKey(didHash, newEd25519PubKey) void
+offerOperatorTransfer(didHash, newOperator) void
+acceptOperatorTransfer(didHash) void
+computeDidHash(agentAddress) bytes32
+getIdentity(didHash) AgentIdentity
+isActive(didHash) bool
}
class SigvaraStaking {
+depositStake(didHash, amount) void
+initiateWithdrawal(didHash, amount) void
+claimWithdrawal(didHash) void
+initiateSlash(didHash, victim, evidenceHash) void
+disputeSlash(didHash) void
+resolveDispute(didHash, uphold) void
+executeSlash(didHash) void
+hasMinimumStake(didHash) bool
}
class SigvaraReputation {
+proposeReputation(didHash, data, evidenceRoot) void
+finalizeReputation(didHash) void
+rejectReputation(didHash) void
+zeroReputation(didHash) void
+getTotalScore(didHash) uint8
+meetsThreshold(didHash, threshold) bool
}
SigvaraStaking --> SigvaraIdentity : "reads status"
SigvaraReputation --> SigvaraIdentity : "validates agent"
```

**Diagram sources**
- [SigvaraIdentity.sol:20-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L20-L158)
- [SigvaraStaking.sol:30-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L30-L184)
- [SigvaraReputation.sol:12-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L12-L95)

**Section sources**
- [README.md:108-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L108-L121)
- [SigvaraIdentity.sol:10-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L10-L18)
- [SigvaraStaking.sol:11-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraStaking.sol#L11-L28)
- [SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraReputation.sol#L12-L20)

## Performance Considerations
From a developer perspective, performance and reliability matter in three places:

1. **Contract gas usage:** Transfers, status changes, and slash execution touch multiple contracts. Keep consumer logic simple and avoid repeated expensive reads in hot paths.
2. **Oracle liveness:** The oracle recomputes scores every epoch. Its state file, log scan cursor, and attestations are critical. Restarting without recovering state can collapse payment-derived factors.
3. **Maturity and decay:** Reputation does not jump instantly to its peak. Maturity prevents farm-and-cash-out attacks, while decay prevents stale scores from remaining valuable forever.

Practical implications:

- Consumers should read `getTotalScore` and `meetsThreshold`, not just the raw earned score.
- Thresholds should account for the reachable ceiling when ERC-8004 external trust is low.
- Operators should monitor oracle health, payment scanning progress, and divergence endpoints.

**Section sources**
- [reputation-model.md:222-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L257)
- [arc.md:112-188](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/arc.md#L112-L188)

## Troubleshooting Guide
Common issues and how to diagnose them:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Registration reverts with a bad signature error | The agent address did not sign the unprefixed registration digest | Compute `registrationDigest` and sign it with the agent address |
| Agent remains `PendingBond` | No qualifying stake was deposited | Deposit at least `minimumStake` from the correct operator |
| Reputation reads zero immediately after activation | Epoch has not finalized or maturity has not started | Wait for the oracle epoch and challenge window |
| Oracle stops proposing scores | Missing roles, wrong RPC, missing registry wiring, or operator bond not admitted | Check `ORACLE_ROLE`, RPC, registry addresses, and `isActiveOperator` |
| SDK integration tests fail on Arc | Missing USDC gas or SVR stake tokens | Fund the operator wallet and faucet the testnet SVRToken |
| Upgrade breaks behavior | Wrong initialization order or missing calldata | Follow the documented upgrade sequence and replay against a fork |

Key diagnostics:

- Use `forge test` for offline contract testing.
- Use `npx vitest run` in `packages/sdk` for SDK tests.
- Use `pwsh scripts/check-arc.ps1` to verify Arc setup.
- Check `/health`, `/score/:didHash`, and `/evidence/:didHash` for oracle status.
- Verify live contract addresses in `deployments/5042002.json`.

**Section sources**
- [README.md:509-556](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L509-L556)
- [arc.md:41-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/arc.md#L41-L99)
- [arc.md:231-266](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/arc.md#L231-L266)

## Conclusion
Sigvara gives decentralized AI systems a practical trust primitive: an agent identity backed by stake, with a reputation score that consumers can check and a slashing mechanism that makes misbehavior costly. For newcomers, the essential workflow is register, bond, earn verified activity, and watch the reputation grow. For developers, the essential stack is Foundry for contracts, the Arc testnet for deployment, the oracle for scoring, and the SDK for interaction.

The protocol is intentionally early and transparent: it documents its testnet lineage, known weaknesses, and mainnet blockers rather than claiming production readiness. If you are building autonomous agents that need to prove who they are, show why they are trustworthy, and face consequences when they are not, Sigvara is the place to start.
## Appendices

### Terminology Reference
| Term | Definition |
|---|---|
| Agent | An autonomous AI service with an on-chain identity |
| Operator | The controller responsible for registering, bonding, and managing an agent |
| Stake | Collateral deposited against an agent’s identity |
| Reputation Score | A 0–100 normalized score computed off-chain and stored on-chain |
| Slash | A penalty process that can suspend or terminate an agent and distribute stake |
| Evidence Root | A Merkle root committing to the payments counted in a score |
| Maturity | The delay between earning a score and being allowed to spend it |
| Decayed Evidence | Payment evidence weighted less as it ages |

**Section sources**
- [README.md:198-219](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/README.md#L198-L219)
- [reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L7-L17)
