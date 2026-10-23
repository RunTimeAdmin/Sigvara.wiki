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

The repository includes a published security policy, site-specific security guidance, and a detailed mainnet readiness review that identifies critical gaps such as missing external audits, centralized oracle operation, and governance hardening requirements.

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:81-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L89-L107)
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
- [src/SigvaraIdentity.sol:20-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L32)
- [src/SigvaraReputation.sol:22-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L76)
- [src/SigvaraStaking.sol:30-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L51)
- [src/SigvaraOracleBond.sol:11-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L46)
- [oracle/adversarial.test.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L29)
- [test/StakingInvariant.t.sol:18-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L18-L23)
- [test/SecurityFixes.t.sol:21-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SecurityFixes.t.sol#L21-L28)

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:101-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L109-L138)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:700-744](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L708-L752)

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

**Section sources**
- [src/SigvaraIdentity.sol:20-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L64)
- [src/SigvaraReputation.sol:22-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L76)
- [src/SigvaraStaking.sol:30-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L51)
- [src/SigvaraOracleBond.sol:11-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L46)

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
Committee->>Staking : resolveDispute(didHash, uphold)
Staking->>Identity : updateStatus(Slashed)
Staking->>Reputation : zeroReputation(didHash)
```

**Diagram sources**
- [src/SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L448)
- [src/SigvaraReputation.sol:392-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L454-L504)
- [src/SigvaraReputation.sol:440-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L513-L523)
- [src/SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L488)
- [src/SigvaraStaking.sol:455-471](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L500-L516)
- [src/SigvaraStaking.sol:477-490](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L534-L549)
- [src/SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:101-130](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L109-L138)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:205-232](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L213-L240)

## Detailed Component Analysis

### Reputation Contract Security Model
The reputation contract implements an optimistic proposal system with strict factor caps, identity binding, bond checks, and evidence roots. It also introduces maturity to prevent immediate spendability of newly earned scores.

Key security features:
- Factor cap validation prevents out-of-range inputs.
- Identity registry binding ensures only registered, non-slashed agents can be scored.
- Minimum stake requirement enforced via stake view prevents unslashable reputation farming.
- Evidence root commitment enables third-party verification of payment-backed scoring.
- Maturity rate per day controls how quickly earned scores become spendable.

```mermaid
flowchart TD
Start(["proposeReputation Entry"]) --> CheckRole["Check ORACLE_ROLE"]
CheckRole --> RequireScorable["_requireScorable(didHash)"]
RequireScorable --> ValidateCaps["Validate factor caps"]
ValidateCaps --> StorePending["Store PendingScore + evidenceRoot"]
StorePending --> EmitEvent["Emit ScoreProposed"]
EmitEvent --> End(["Exit"])
subgraph "Finalize Flow"
FinalizeStart["finalizeReputation Entry"] --> CheckWindow["Check challenge window"]
CheckWindow --> AnchorScore["Anchor matured score"]
AnchorScore --> WriteReputation["Write finalized ReputationData"]
WriteReputation --> ResetMaturity["Reset maturity anchor"]
ResetMaturity --> EmitUpdate["Emit ReputationUpdated"]
EmitUpdate --> FinalizeEnd(["Exit"])
end
```

**Diagram sources**
- [src/SigvaraReputation.sol:326-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L378-L448)
- [src/SigvaraReputation.sol:392-431](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L454-L504)
- [src/SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)

**Section sources**
- [src/SigvaraReputation.sol:22-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L14-L76)
- [src/SigvaraReputation.sol:118-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L130-L135)
- [src/SigvaraReputation.sol:367-386](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L427-L448)
- [src/SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)

### Staking and Slashing Mechanics
The staking contract manages stake bonds, unbonding queues, slashing initiation, dispute resolution, and proceeds distribution. It enforces minimum stake floors, prevents self-victimization, and ensures slashed agents remain terminal.

Critical security properties:
- Dispute-freeze mechanism prevents bond release during disputes.
- Unbonding queue remains slashable until claimed.
- Challenge period floor prevents instant slashes.
- Proceeds are credited, not pushed, to avoid recipient failures blocking settlement.
- Burn address accumulation invariant ensures slashed value cannot be recovered.

```mermaid
stateDiagram-v2
[*] --> Active
Active --> Suspended : "initiateSlash()"
Suspended --> Disputed : "disputeSlash()"
Disputed --> Executed : "resolveDispute(uphold=true)"
Disputed --> Cancelled : "resolveDispute(uphold=false)"
Disputed --> Expired : "expireDispute()"
Executed --> [*]
Cancelled --> Active : "_dropProposal()"
Expired --> Cancelled : "_dropProposal()"
Active --> Suspended : "self-suspend"
Suspended --> Active : "operator self-resume"
```

**Diagram sources**
- [src/SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L488)
- [src/SigvaraStaking.sol:455-471](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L500-L516)
- [src/SigvaraStaking.sol:477-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L534-L566)
- [src/SigvaraStaking.sol:524-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L630-L644)

**Section sources**
- [src/SigvaraStaking.sol:30-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L31-L51)
- [src/SigvaraStaking.sol:405-443](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L441-L488)
- [src/SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L652-L698)

### Identity and Operator Transfer Security
The identity contract anchors agent identities, manages operator control, and enforces collateral checks during status transitions. It also supports secure operator transfers with handover tracking to restart score maturity.

Security highlights:
- Registration requires agent-signed digest bound to chain and registry.
- Status transitions enforce collateral via stake view.
- Slash suspension lock prevents operator self-reinstatement mid-challenge.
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
- [src/SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L295-L321)
- [src/SigvaraIdentity.sol:316-324](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L328-L336)
- [src/SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L344-L397)
- [src/SigvaraIdentity.sol:398-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L410-L468)
- [src/SigvaraStaking.sol:262-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L298-L341)
- [src/SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L620-L631)

**Section sources**
- [src/SigvaraIdentity.sol:20-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L22-L64)
- [src/SigvaraIdentity.sol:229-242](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L240-L253)
- [src/SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L344-L397)
- [src/SigvaraIdentity.sol:398-456](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L410-L468)

### Oracle Bond and Operator Accountability
The oracle bond contract manages operator performance bonds, active set admission, slashing, and demotion. It ensures operators cannot dodge accountability by exiting during unbonding.

Key security mechanisms:
- Bond deposits require approval and credit actual received amount.
- Active operators must maintain minimum bond; slashing below threshold triggers demotion.
- Unbonding period keeps bonds slashable during exit cooldown.
- Zero-bond operators are cleared to allow re-registration.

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
- [src/SigvaraOracleBond.sol:141-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L210-L234)
- [src/SigvaraOracleBond.sol:170-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L240-L251)
- [src/SigvaraOracleBond.sol:235-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L351-L378)

**Section sources**
- [src/SigvaraOracleBond.sol:11-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L14-L46)
- [src/SigvaraOracleBond.sol:141-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L210-L234)
- [src/SigvaraOracleBond.sol:235-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraOracleBond.sol#L351-L378)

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
- [src/SigvaraIdentity.sol:10-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L12-L20)
- [src/SigvaraStaking.sol:13-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L14-L29)
- [src/SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)

**Section sources**
- [src/SigvaraIdentity.sol:10-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L12-L20)
- [src/SigvaraStaking.sol:13-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L14-L29)
- [src/SigvaraReputation.sol:12-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L12-L12)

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
- **Self-Victimization**: Prevented by rejecting reporter=victim in slash initiation.
- **Zero-Bond Operators**: Cleared to allow re-registration after full slash.

**Section sources**
- [oracle/adversarial.test.js:96-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L149)
- [test/SecurityFixes.t.sol:98-128](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SecurityFixes.t.sol#L98-L128)
- [test/SecurityFixes.t.sol:155-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SecurityFixes.t.sol#L155-L183)

### Formal Verification Approaches
- **Invariant Testing**: Solvency, conservation, and collateralization invariants.
- **Fuzzing**: 1000/5000 runs for contract tests.
- **Adversarial Scoring Tests**: Measure attack costs against scoring caps.
- **Regression Tests**: Pin specific security fixes.

**Section sources**
- [test/StakingInvariant.t.sol:262-354](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L271-L363)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:136-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L144-L149)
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
| Operations | Oracle monitoring/alerting | ❌ Missing |
| Operations | Incident response plan | ❌ Not documented |

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:604-657](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L612-L665)

### Cryptographic and Key Management Best Practices
- Use HSM-backed key management for oracle private keys.
- Implement threshold signatures for critical operations.
- Rotate keys without service interruption.
- Validate RPC endpoints and consider running own nodes.
- Secure API authentication with per-client keys and request signing.

**Section sources**
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:332-348](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L340-L356)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:374-394](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L382-L402)
- [docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md:397-412](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md#L405-L420)
