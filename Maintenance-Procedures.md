# Maintenance Procedures

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [architecture.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md)
- [oracle README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)
- [Upgrade.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [Upgrade.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol)
- [5042002.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/deployments/5042002.json)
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
This document defines maintenance procedures for the Sigvara protocol, covering routine parameter updates, fee adjustments, configuration changes, UUPS proxy upgrades, testing requirements, governance workflows, Oracle service database and operational maintenance, security maintenance, emergency response, compliance and audit preservation, schedules, automation, and operational runbooks. It is written for operators, governance participants, auditors, and platform maintainers who need repeatable, safe procedures grounded in the deployed contracts and running Oracle service.

## Project Structure
The repository contains:
- On-chain protocol contracts under `src/`, all using OpenZeppelin upgradeable proxies with UUPS upgrade authorization.
- An off-chain reputation Oracle under `oracle/` with HTTP endpoints, state persistence, metrics, and checker/watcher components.
- Deployment artifacts and scripts under `deployments/` and `script/`.
- Tests under `test/` and `oracle/*.test.js`, plus SDK tests under `packages/sdk/test/`.

```mermaid
graph TB
subgraph "On-chain"
ID["SigvaraIdentity"]
REP["SigvaraReputation"]
STK["SigvaraStaking"]
FEES["SigvaraEpochFees"]
BOND["SigvaraOracleBond"]
end
subgraph "Off-chain"
ORACLE["Oracle Service"]
CHECKER["Checker Operator"]
WATCHER["Divergence Watcher"]
end
ORACLE --> REP
CHECKER --> REP
WATCHER --> CHECKER
STK --> ID
STK --> REP
FEES --> ID
```

**Diagram sources**
- [architecture.md:12-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L12-L40)
- [README.md:76-104](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L76-L104)

**Section sources**
- [README.md:70-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L70-L121)
- [architecture.md:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/architecture.md#L1-L40)

## Core Components
- Identity registry: agent identity, operator control, status transitions, key rotation, transfer workflow.
- Reputation store: oracle proposals, challenge window, maturity model, evidence roots.
- Staking and slashing: bonds, unbonding, slash lifecycle, dispute resolution, proceeds distribution.
- Epoch fees: prepaid coverage per agent, fee routing by governance stage.
- Oracle service: scoring epochs, attestations, flags, evidence, metrics, checker divergence, watcher alerts.

Key maintenance responsibilities:
- Governance: update parameters (challenge windows, maturity rate, minimum stake, fee schedule), manage roles, approve upgrades.
- Operators: manage agent keys/status, deposit stake, pay epoch fees, handle withdrawals and slashes.
- Oracle ops: run primary/checker/watcher, manage credentials, monitor health/metrics, back up state, tune payment scanning.

**Section sources**
- [SigvaraIdentity.sol:30-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L30-L105)
- [SigvaraReputation.sol:79-199](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L79-L199)
- [SigvaraStaking.sol:44-146](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L44-L146)
- [SigvaraEpochFees.sol:35-84](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L35-L84)
- [oracle README.md:1-13](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1-L13)

## Architecture Overview
The protocol uses UUPS proxies behind stable addresses. Upgrades are gated by `UPGRADER_ROLE`, typically held by a governance timelock on mainnet. The Oracle proposes scores; the committee can reject during a challenge window; anyone can finalize after the window. Slashing zeroes reputation and marks identities terminal.

```mermaid
sequenceDiagram
participant Gov as "Governance Timelock"
participant Proxy as "UUPS Proxy"
participant Impl as "New Implementation"
participant Script as "Upgrade Script"
Gov->>Script : Prepare calldata + authorize
Script->>Proxy : upgradeToAndCall(newImpl, initData)
Proxy->>Impl : Execute reinitializer if provided
Script-->>Gov : Verify implementation slot changed
```

**Diagram sources**
- [Upgrade.s.sol:60-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L60-L95)
- [README.md:41-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L41-L50)

**Section sources**
- [README.md:41-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L41-L50)
- [Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L59)

## Detailed Component Analysis

### Routine Parameter Updates
Parameters that require governance or admin role updates include:
- Challenge window for reputation proposals.
- Maturity rate for score spendability.
- Minimum stake and unbonding period.
- Epoch fee and fee distribution stage.
- Reward pool address.

Recommended procedure:
1. Draft proposal with current values, target values, rationale, and impact analysis.
2. Run test suites locally to ensure behavior remains correct.
3. Simulate on testnet or fork; verify events and storage layout.
4. Submit to governance timelock; allow timelock delay.
5. Execute via governance-controlled transaction.
6. Record new values and emit event logs for audit trail.

```mermaid
flowchart TD
Start(["Proposal Draft"]) --> Test["Run unit/fuzz/invariant tests"]
Test --> ForkSim["Simulate on testnet/fork"]
ForkSim --> Review["Governance review"]
Review --> Timelock["Timelock delay"]
Timelock --> Execute["Execute parameter update"]
Execute --> Record["Record values + events"]
Record --> End(["Complete"])
```

**Diagram sources**
- [SigvaraReputation.sol:545-559](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L545-L559)
- [SigvaraStaking.sol:608-637](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L608-L637)
- [SigvaraEpochFees.sol:252-266](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L252-L266)

**Section sources**
- [SigvaraReputation.sol:545-559](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L545-L559)
- [SigvaraStaking.sol:608-637](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L608-L637)
- [SigvaraEpochFees.sol:252-266](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L252-L266)

### Fee Adjustments and Configuration Changes
- Prepay epoch fees per agent through `depositFor`; only registered agents may be funded.
- Oracle charges one `epochFee` per agent per epoch; uncovered agents are skipped from active scoring but remain readable.
- Fees accumulate and are distributed according to governance stage: bootstrap, transition, mature.
- Admin can set reward pool, epoch fee, and stage.

Operational steps:
- Monitor agent coverage via `isCovered`.
- Top up balances proactively to avoid missed scoring runs.
- Distribute collected fees periodically to route rewards/burns per stage.
- Track events for auditability.

```mermaid
flowchart TD
Fund["Operator deposits SVR for didHash"] --> Cover["Oracle checks isCovered"]
Cover --> |covered| Charge["chargeEpoch deducts balance"]
Cover --> |uncovered| Skip["Skip agent in active scoring"]
Charge --> Collect["collected increases"]
Collect --> Distribute["distributeFees routes to reward pool / burn"]
```

**Diagram sources**
- [SigvaraEpochFees.sol:148-166](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L148-L166)
- [SigvaraEpochFees.sol:190-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L190-L216)
- [SigvaraEpochFees.sol:227-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L227-L246)

**Section sources**
- [SigvaraEpochFees.sol:148-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L148-L246)

### Upgrade Process Using UUPS Proxy Pattern
All registries use UUPS proxies controlled by `UPGRADER_ROLE`. The upgrade script:
- Reads proxy address from deployment artifact or override.
- Deploys a fresh implementation.
- Calls `upgradeToAndCall` with optional initializer calldata.
- Verifies the implementation slot changed.
- Requires dependency checks (e.g., identity must expose required functions before upgrading reputation/staking).

Pre-upgrade checklist:
- Ensure storage layout compatibility and pass slot-pinning tests.
- Run full test suite including upgrade tests.
- Simulate upgrade on testnet/fork; validate events and state.
- Prepare reinitializer calldata if new state requires initialization.
- Confirm governance approval and timelock readiness.

Post-upgrade checklist:
- Record live implementations via the recording script.
- Verify artifact matches chain state.
- Monitor contract reads/writes for regressions.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Forge as "Forge Script"
participant Chain as "Chain RPC"
participant Artifact as "Deployment Artifact"
Dev->>Forge : Set TARGET, PROXY, INIT_CALLDATA
Forge->>Artifact : Read proxy address
Forge->>Chain : Check dependencies
Forge->>Chain : Deploy new implementation
Forge->>Chain : upgradeToAndCall(newImpl, initData)
Forge->>Chain : Read implementation slot
Forge-->>Dev : Log old/new impl, success/failure
```

**Diagram sources**
- [Upgrade.s.sol:70-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L70-L95)
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L135)
- [Upgrade.s.sol:163-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L163-L176)

**Section sources**
- [Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L59)
- [Upgrade.s.sol:70-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L70-L95)
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L135)
- [Upgrade.s.sol:163-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L163-L176)
- [Upgrade.t.sol:21-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol#L21-L29)

### Testing Requirements
- Contracts: unit, fuzz, E2E, upgrade, and invariant tests.
- Oracle: Node.js test suite.
- SDK: Vitest suite.

Maintenance gates:
- All suites must pass before any parameter change or upgrade.
- Invariants must hold across randomized call sequences.
- Upgrade tests must confirm storage layout and state preservation.

**Section sources**
- [README.md:486-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L486-L557)
- [Upgrade.t.sol:21-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol#L21-L29)

### Governance Approval Workflows
- Roles: `DEFAULT_ADMIN_ROLE` and `UPGRADER_ROLE` should be held by a governance timelock on mainnet.
- Parameters updated via admin-gated setters.
- Upgrades authorized by `UPGRADER_ROLE`.
- Slash committee and oracle roles are separate per contract; coordinate role grants carefully.

Operational guidance:
- Use timelock delays to allow community review and exit.
- Publish proposals with diffs, simulation results, and rollback plan.
- After execution, record changes and notify stakeholders.

**Section sources**
- [README.md:559-578](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L559-L578)
- [SigvaraIdentity.sol:175-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L175-L184)
- [SigvaraReputation.sol:251-268](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L251-L268)
- [SigvaraStaking.sol:203-226](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L203-L226)

### Database Maintenance for Oracle Service
The Oracle persists state to a file path configured by `ORACLE_STATE_PATH`. Operational maintenance includes:
- Backups:
  - Schedule periodic snapshots of the state file.
  - Validate backup integrity and restore drills.
- Cleanup:
  - Rotate or archive old state files based on retention policy.
  - Ensure `/attest` idempotency and deduplication remain effective after restarts.
- Performance optimization:
  - Tune `LOG_CHUNK_SIZE`, `PAYMENT_SCAN_PACE_MS`, and confirmation depths.
  - Monitor `/metrics` counters for epoch failures, propose attempts, finalize attempts, evidence cache hits/misses.
  - Rate-limit read endpoints (`/score`, `/evidence`) and badge caching.

Health and monitoring:
- Alert on `/health` returning 503.
- Track epoch success/failure counters.
- Watch evidence cache hit rates and RPC refusal counts.

**Section sources**
- [oracle README.md:32-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L32-L46)
- [oracle README.md:71-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L71-L147)
- [oracle README.md:148-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L148-L183)
- [oracle README.md:648-731](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L648-L731)
- [oracle README.md:783-797](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L783-L797)

### Security Maintenance
- Key rotation:
  - If an Ed25519 private key is compromised, suspend the agent immediately, rotate the public key, then reinstate.
- Certificate renewal:
  - Renew TLS certificates for reverse proxies serving Oracle endpoints.
  - Validate CORS headers and CSP policies for badge endpoints.
- Vulnerability patching:
  - Update dependencies regularly; run CI tooling (Slither, Foundry fuzz).
  - Apply patches to Oracle service and SDK; re-run tests.

Operational safeguards:
- Separate write tokens per integration for revocation and attribution.
- Keep read paths unauthenticated but rate-limited.
- Avoid exposing sensitive management endpoints publicly.

**Section sources**
- [README.md:368-377](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L368-L377)
- [oracle README.md:47-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L47-L67)
- [oracle README.md:305-338](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L305-L338)
- [oracle README.md:405-427](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L405-L427)

### Emergency Maintenance Procedures
Critical incident response:
- Suspend misbehaving agents via staking core role to halt activity.
- Reject bad reputation proposals during the challenge window.
- Execute slash if undisputed after challenge period.
- For Oracle outages:
  - Checker mode can propose when primary is silent.
  - Watcher escalates divergences and silence.

Hotfix deployment:
- Prepare minimal fix implementation.
- Simulate upgrade with dependency checks.
- Execute via governance timelock.
- Record implementation and verify artifact consistency.

Rollback strategy:
- Maintain implementation history in deployment artifact.
- Re-deploy previous implementation via UUPS upgrade.
- Re-run post-rollback verification and monitoring.

```mermaid
flowchart TD
Detect["Detect critical issue"] --> Contain["Suspend agent / reject proposal"]
Contain --> Assess["Assess severity and scope"]
Assess --> Hotfix{"Hotfix needed?"}
Hotfix --> |Yes| Prep["Prepare minimal implementation"]
Prep --> Sim["Simulate upgrade + dependency check"]
Sim --> Approve["Governance approval"]
Approve --> Deploy["Deploy hotfix"]
Deploy --> Verify["Verify artifact + state"]
Hotfix --> |No| Mitigate["Mitigate via parameters / roles"]
Mitigate --> Verify
Verify --> Rollback{"Rollback needed?"}
Rollback --> |Yes| Revert["Upgrade to previous implementation"]
Revert --> PostCheck["Post-check health + metrics"]
Rollback --> |No| Monitor["Monitor stability"]
```

**Diagram sources**
- [SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L332-L385)
- [SigvaraReputation.sol:440-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L440-L450)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L545-L591)
- [Upgrade.s.sol:70-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L70-L95)

**Section sources**
- [SigvaraIdentity.sol:332-385](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L332-L385)
- [SigvaraReputation.sol:440-450](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L440-L450)
- [SigvaraStaking.sol:545-591](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L545-L591)
- [Upgrade.s.sol:70-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L70-L95)

### Compliance Maintenance, Audit Trail Preservation, Regulatory Reporting
- Preserve evidence roots and Merkle proofs for each finalized score.
- Retain slash evidence hashes and outcomes.
- Keep event logs for parameter changes, upgrades, fee distributions, and slash proceedings.
- Align reporting with CounterAudit integration where applicable.

Operational practices:
- Export event logs regularly for audit archives.
- Cross-check evidence roots against chain data.
- Maintain versioned documentation of governance decisions and their effects.

**Section sources**
- [SigvaraReputation.sol:178-199](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L178-L199)
- [SigvaraStaking.sol:84-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L84-L96)
- [README.md:585-614](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L585-L614)

### Maintenance Schedules, Automation Tools, Operational Runbooks
- Daily:
  - Check Oracle `/health` and `/metrics`.
  - Verify epoch completion and evidence cache performance.
  - Inspect slash proposal windows and divergence alerts.
- Weekly:
  - Review agent coverage and top up epoch fees as needed.
  - Rotate integration tokens if suspicious activity detected.
  - Backup Oracle state and validate restores.
- Monthly:
  - Dependency updates and vulnerability scans.
  - Governance parameter review and proposals.
  - Audit log export and archival.

Automation:
- Cron jobs for health checks, metric scraping, and backups.
- CI pipelines for tests and linting.
- Monitoring dashboards for epoch failures, propose/attempt ratios, and divergence counts.

Runbooks:
- Oracle startup and shutdown procedures.
- Credential rotation for write endpoints.
- Checker setup and divergence watcher configuration.
- Payment scan tuning and canary interpretation.

**Section sources**
- [oracle README.md:783-797](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L783-L797)
- [oracle README.md:519-594](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L519-L594)
- [oracle README.md:597-646](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L597-L646)

## Dependency Analysis
Contract dependencies and interactions:
- Reputation depends on Identity for scorable checks and optionally on operator bond registry.
- Staking depends on Identity for status and on Reputation for zeroing scores.
- Epoch fees depend on Identity for operator checks and funding validation.
- Upgrade script enforces ordering constraints between contracts.

```mermaid
graph LR
ID["SigvaraIdentity"] --> REP["SigvaraReputation"]
ID --> STK["SigvaraStaking"]
REP --> STK
FEES["SigvaraEpochFees"] --> ID
```

**Diagram sources**
- [SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L517-L528)
- [SigvaraStaking.sol:220-226](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L220-L226)
- [SigvaraEpochFees.sol:148-166](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L148-L166)
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L135)

**Section sources**
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L135)
- [SigvaraReputation.sol:517-528](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L517-L528)
- [SigvaraStaking.sol:220-226](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L220-L226)
- [SigvaraEpochFees.sol:148-166](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L148-L166)

## Performance Considerations
- Reputation maturity is computed on read; ensure chain latency does not degrade consumer SLAs.
- Oracle evidence root computation is expensive; leverage caching and rate limits.
- Payment scanning pacing avoids RPC refusals; tune pace and chunk sizes.
- Badge endpoint caches responses; monitor cache size and TTL.
## Troubleshooting Guide
Common issues and resolutions:
- Oracle health 503:
  - Check state file writability and persistence errors.
  - Verify last successful epoch timestamp and RPC connectivity.
- Epoch failures:
  - Inspect propose/attempt metrics and RPC refusal counters.
  - Validate environment variables for external feeds and payment assets.
- Divergence alerts:
  - Confirm checker epoch cadence and tolerance settings.
  - Watcher escalation timing and webhook delivery.
- Upgrade dependency errors:
  - Ensure Identity exposes required functions before upgrading Reputation/Staking.
  - Validate storage layout and run slot-pinning tests.

**Section sources**
- [oracle README.md:71-147](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L71-L147)
- [oracle README.md:148-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L148-L183)
- [oracle README.md:519-594](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L519-L594)
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L135)

## Conclusion
Maintaining Sigvara requires disciplined governance, robust testing, careful Oracle operations, and clear emergency procedures. UUPS upgrades must be simulated, approved, and recorded. Parameter changes and fee adjustments should follow documented workflows. Oracle state must be backed up and monitored. Security hygiene includes key rotation, certificate renewal, and vulnerability patching. Compliance demands evidence preservation and audit trails. With these procedures, operators can keep the protocol secure, performant, and accountable.
## Appendices

### Deployed Contract Addresses and Implementation Records
- Proxy addresses are stable; implementations are recorded in the deployment artifact.
- Use the recording script to synchronize artifact with chain state.

**Section sources**
- [README.md:41-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L41-L50)
- [5042002.json:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/deployments/5042002.json#L1-L44)
