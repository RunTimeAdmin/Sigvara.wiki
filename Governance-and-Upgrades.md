# Governance & Upgrades

<cite>
**Referenced Files in This Document**   
- [SplitAuthority.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol)
- [Upgrade.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
- [SplitAuthorityFork.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol)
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
This document explains Sigvara’s governance and upgrade model. The system starts with an EOA deployer holding administrative control, then migrates to a Safe multisig for day-to-day administration and an OpenZeppelin TimelockController for upgrades. Contracts use UUPS proxies so implementations can be upgraded without changing proxy addresses. The timelock enforces a public notice period before any code change executes, while the Safe controls role grants and parameter changes.

The migration is phased and defensive: the deployer never renounces authority until the Safe and timelock are proven to work on-chain. After migration, the deployer cannot upgrade or grant admin roles; only the Safe can propose through the timelock, and anyone can execute after the delay has elapsed.

## Project Structure
The governance and upgrade logic lives primarily in two Forge scripts and four core contracts:

- `script/SplitAuthority.s.sol`: Phased migration from deployer EOA to Safe + TimelockController.
- `script/Upgrade.s.sol`: Safe, auditable UUPS upgrade script that deploys new implementations and verifies slot movement.
- `src/SigvaraIdentity.sol`, `src/SigvaraStaking.sol`, plus related contracts: UUPS-upgradeable contracts gated by `UPGRADER_ROLE`.
- `test/SplitAuthorityFork.t.sol` and `test/Upgrade.t.sol`: Fork and unit tests validating migration and upgrade behavior.
- `deployments/5042002.json`: Live deployment artifact recording proxy addresses and implementation history.

```mermaid
graph TB
subgraph "Governance"
SAFE["Safe Multisig"]
TL["TimelockController"]
end
subgraph "Proxies"
ID_PROXY["SigvaraIdentity Proxy"]
REP_PROXY["SigvaraReputation Proxy"]
STK_PROXY["SigvaraStaking Proxy"]
ORB_PROXY["SigvaraOracleBond Proxy"]
end
subgraph "Implementations"
ID_IMPL["SigvaraIdentity Implementation"]
REP_IMPL["SigvaraReputation Implementation"]
STK_IMPL["SigvaraStaking Implementation"]
ORB_IMPL["SigvaraOracleBond Implementation"]
end
SAFE --> |"Proposes via Timelock"| TL
TL --> |"Executes after delay"| ID_PROXY
TL --> |"Executes after delay"| REP_PROXY
TL --> |"Executes after delay"| STK_PROXY
TL --> |"Executes after delay"| ORB_PROXY
ID_PROXY --> ID_IMPL
REP_PROXY --> REP_IMPL
STK_PROXY --> STK_IMPL
ORB_PROXY --> ORB_IMPL
```

**Diagram sources**
- [SplitAuthority.s.sol:8-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L8-L24)
- [SplitAuthority.s.sol:196-230](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L223-L258)
- [Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [SigvaraIdentity.sol:30-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L42)
- [SigvaraStaking.sol:44-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L45-L64)

**Section sources**
- [SplitAuthority.s.sol:8-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L8-L99)
- [Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [5042002.json:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/deployments/5042002.json#L1-L44)

## Core Components
- **SplitAuthority**: A five-phase Forge script that moves `DEFAULT_ADMIN_ROLE` to a Safe and `UPGRADER_ROLE` to a TimelockController across all target contracts. It reads deployment artifacts, validates Safe configuration, generates Safe calldata, and performs irreversible renunciation only when checks pass.
- **Upgrade**: A Forge script that deploys a fresh implementation for a given target, calls `upgradeToAndCall` on the UUPS proxy, and verifies that the ERC-1967 implementation slot changed. It also checks dependency ordering between contracts.
- **UUPS Proxies**: All registry contracts inherit UUPS upgradeability and gate `_authorizeUpgrade` on `UPGRADER_ROLE`.
- **TimelockController**: Deployed with the Safe as proposer and open executors; it enforces a minimum delay (default 48 hours).
- **Safe Multisig**: Holds `DEFAULT_ADMIN_ROLE` and proposes upgrades through the timelock.

Key responsibilities:
- Role management: Admin vs upgrader separation.
- Proposal workflow: Safe proposes, timelock delays, anyone executes.
- Upgrade safety: UUPS, role gating, dependency checks, storage layout discipline.
- Backward compatibility: Appended storage fields and slot-pinning tests.

**Section sources**
- [SplitAuthority.s.sol:8-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L8-L99)
- [Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [SigvaraIdentity.sol:30-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L42)
- [SigvaraStaking.sol:44-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L45-L64)

## Architecture Overview
The governance architecture separates immediate administration from code changes:

- **Admin path**: The Safe holds `DEFAULT_ADMIN_ROLE` and can grant/revoke roles and update parameters. These actions do not require a timelock.
- **Upgrade path**: Only holders of `UPGRADER_ROLE` can call `upgradeToAndCall`. After migration, this role belongs to the TimelockController. The Safe schedules an upgrade, waits for the delay, and anyone can execute it.

```mermaid
sequenceDiagram
participant Dev as "Developer / Operator"
participant Safe as "Safe Multisig"
participant TL as "TimelockController"
participant Proxy as "UUPS Proxy"
participant Impl as "New Implementation"
Dev->>Safe : Build upgrade proposal
Safe->>TL : schedule(upgradeToAndCall(newImpl), delay)
Note over TL : Public notice period (e.g., 48h)
Dev->>TL : execute(upgradeToAndCall(newImpl))
TL->>Proxy : upgradeToAndCall(newImpl)
Proxy->>Impl : Initialize if needed
Proxy-->>Dev : Upgrade complete
```

**Diagram sources**
- [SplitAuthority.s.sol:196-230](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L223-L258)
- [SplitAuthority.s.sol:320-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L371-L421)
- [Upgrade.s.sol:70-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [SplitAuthorityFork.t.sol:166-198](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L181-L213)

## Detailed Component Analysis

### SplitAuthority Migration Script
The migration is intentionally phased to avoid bricking proxies:

1. **Plan**: Read-only report of current role holders and environment validation.
2. **Deploy Timelock**: Create a TimelockController with Safe as proposer and open executors.
3. **Grant Admin**: Additive step granting `DEFAULT_ADMIN_ROLE` to the Safe on each target contract.
4. **Safe Calldata**: Generate exact calls the Safe must make to grant `UPGRADER_ROLE` to the timelock on each target.
5. **Renounce**: Irreversible phase that drops deployer roles only if all checks pass.

```mermaid
flowchart TD
Start(["Start Migration"]) --> Plan["Phase 1: plan<br/>Read-only report"]
Plan --> DeployTL["Phase 2: deploy-timelock<br/>Create TimelockController"]
DeployTL --> GrantAdmin["Phase 3: grant-admin<br/>Add DEFAULT_ADMIN_ROLE to Safe"]
GrantAdmin --> SafeCalldata["Phase 4: safe-calldata<br/>Generate Safe calls to grant UPGRADER_ROLE"]
SafeCalldata --> RenounceCheck{"All checks pass?"}
RenounceCheck --> |No| Stop["Stop. Do not renounce."]
RenounceCheck --> |Yes| Renounce["Phase 5: renounce<br/>Drop deployer roles"]
Renounce --> End(["Migration Complete"])
```

**Diagram sources**
- [SplitAuthority.s.sol:110-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L135-L144)
- [SplitAuthority.s.sol:126-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L151-L185)
- [SplitAuthority.s.sol:210-230](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L237-L258)
- [SplitAuthority.s.sol:238-256](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L264-L296)
- [SplitAuthority.s.sol:269-298](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L313-L346)
- [SplitAuthority.s.sol:320-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L371-L421)

Key safeguards:
- Phase 3 is additive; the deployer still holds roles if something fails.
- Phase 4 requires execution from the Safe to prove it works on-chain.
- Phase 5 refuses unless:
  - Safe is not the deployer and cannot act alone.
  - Timelock has non-zero delay and Safe is a proposer.
  - Every target has granted admin to Safe and upgrader to timelock.

**Section sources**
- [SplitAuthority.s.sol:8-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L8-L99)
- [SplitAuthority.s.sol:110-119](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L135-L144)
- [SplitAuthority.s.sol:196-230](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L223-L258)
- [SplitAuthority.s.sol:238-256](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L264-L296)
- [SplitAuthority.s.sol:269-298](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L313-L346)
- [SplitAuthority.s.sol:320-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L371-L421)

### Upgrade Script and UUPS Pattern
The upgrade script performs a controlled, verifiable upgrade:

- Reads the proxy address from the deployment artifact or an override.
- Deploys a fresh implementation.
- Calls `upgradeToAndCall` with optional initialization data.
- Verifies the ERC-1967 implementation slot changed.
- Checks dependencies to prevent upgrading one contract while another remains behind.

```mermaid
sequenceDiagram
participant User as "User"
participant Script as "Upgrade Script"
participant Impl as "New Implementation"
participant Proxy as "UUPS Proxy"
User->>Script : Run with TARGET and DEPLOYER_PRIVATE_KEY
Script->>Script : Resolve proxy address
Script->>Script : Check dependencies
Script->>Impl : Deploy new implementation
Script->>Proxy : upgradeToAndCall(newImpl, initData)
Proxy-->>Script : New implementation slot updated
Script-->>User : Log old/new implementation
```

**Diagram sources**
- [Upgrade.s.sol:70-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L123-L148)
- [Upgrade.s.sol:145-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L178-L186)
- [Upgrade.s.sol:164-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L197-L209)

Dependency checks:
- Reputation depends on Identity having `operatorChangedAt`.
- Staking depends on Identity having `stakeView`.
- If a registry is not wired yet, checks are skipped.

**Section sources**
- [Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [Upgrade.s.sol:70-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L123-L148)
- [Upgrade.s.sol:145-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L178-L209)

### Contract-Level Upgrade Authorization
Each registry implements UUPS upgrade authorization gated by `UPGRADER_ROLE`:

- `SigvaraIdentity._authorizeUpgrade` restricts upgrades to `UPGRADER_ROLE`.
- `SigvaraStaking` exposes `UPGRADER_ROLE` and uses UUPS upgradeability.
- Other contracts follow the same pattern.

```mermaid
classDiagram
class SigvaraIdentity {
+UPGRADER_ROLE()
+initialize(admin, stakingCore)
+_authorizeUpgrade(address)
}
class SigvaraStaking {
+UPGRADER_ROLE()
+initialize(...)
+depositStake(...)
+initiateWithdrawal(...)
+executeSlash(...)
}
class UUPSUpgradeable {
<<abstract>>
+upgradeToAndCall(address, bytes)
+_authorizeUpgrade(address)
}
SigvaraIdentity --|> UUPSUpgradeable
SigvaraStaking --|> UUPSUpgradeable
```

**Diagram sources**
- [SigvaraIdentity.sol:30-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L42)
- [SigvaraIdentity.sol:616-617](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L646-L647)
- [SigvaraStaking.sol:44-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L45-L64)

**Section sources**
- [SigvaraIdentity.sol:30-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L42)
- [SigvaraIdentity.sol:616-617](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L646-L647)
- [SigvaraStaking.sol:44-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L45-L64)

### Storage Layout and Backward Compatibility
Contracts append new storage fields at the end to preserve live state across upgrades:

- Comments explicitly mark appended mappings and structs.
- Tests assert that stake, scores, and other state survive upgrades.
- Slot-pinning tests ensure mappings remain where they were.

Examples:
- Identity appends `slashSuspended`, `stakeView`, transfer tracking, and operator index.
- Staking appends `unbondingPeriod` and dispute-related fields.

**Section sources**
- [SigvaraIdentity.sol:79-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L81-L123)
- [SigvaraStaking.sol:68-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L70-L98)
- [SigvaraStaking.sol:130-138](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L126-L134)
- [Upgrade.t.sol:98-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol#L100-L118)
- [Upgrade.t.sol:167-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol#L169-L183)

### Fork Test Validation
The fork test rehearses the migration against a live-like chain:

- Confirms the deployer loses upgrade and admin powers.
- Confirms the Safe can still administer roles.
- Confirms upgrades require the timelock delay.
- Confirms other roles remain untouched.
- Confirms an in-flight slash drill still settles.

**Section sources**
- [SplitAuthorityFork.t.sol:9-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L9-L31)
- [SplitAuthorityFork.t.sol:122-144](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L122-L144)
- [SplitAuthorityFork.t.sol:153-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L153-L164)
- [SplitAuthorityFork.t.sol:166-198](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L181-L213)
- [SplitAuthorityFork.t.sol:202-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L217-L233)
- [SplitAuthorityFork.t.sol:226-257](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L241-L272)

## Dependency Analysis
The upgrade process must respect inter-contract dependencies:

- Identity is foundational; it provides DID registration and status.
- Reputation depends on Identity’s `operatorChangedAt`.
- Staking depends on Identity’s `stakeView`.
- Oracle Bond and Epoch Fees participate in governance roles but are not central to identity/staking flows.

```mermaid
graph LR
ID["SigvaraIdentity"] --> REP["SigvaraReputation"]
ID --> STK["SigvaraStaking"]
REP --> STK
ORB["SigvaraOracleBond"] -.-> GOV["Governance Roles"]
EF["SigvaraEpochFees"] -.-> GOV
```

**Diagram sources**
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L123-L148)
- [SigvaraIdentity.sol:16-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraStaking.sol:14-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L15-L29)

**Section sources**
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L123-L148)
- [SigvaraIdentity.sol:16-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraStaking.sol:14-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L15-L29)

## Performance Considerations
- Timelock delay prevents rushed upgrades and gives observers time to react.
- Open executors mean scheduled changes cannot be quietly withheld.
- UUPS upgrades are gas-efficient compared to replacing proxies, but still require careful testing.
- Large operator agent lists can be expensive off-chain; paged views exist to mitigate scanning costs.
## Troubleshooting Guide

### Migration Fails Before Renounce
Symptoms:
- Safe cannot execute required calls.
- Timelock delay is zero or missing.
- Target contracts did not receive admin/upgrader roles.

Actions:
- Re-run `PHASE=plan` to inspect current roles and environment variables.
- Ensure the Safe address has code and is not the deployer.
- Execute the generated Safe calldata exactly as instructed.
- Do not proceed to renounce until all pending grants land.

**Section sources**
- [SplitAuthority.s.sol:126-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L151-L185)
- [SplitAuthority.s.sol:269-298](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L313-L346)
- [SplitAuthority.s.sol:320-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L371-L421)

### Upgrade Reverts Due to Dependencies
Symptoms:
- Upgrading reputation or staking reverts because Identity is behind.
- Live chains break after partial upgrades.

Actions:
- Upgrade Identity first.
- Use the upgrade script’s built-in dependency checks.
- Verify the target contracts expose required functions before broadcasting.

**Section sources**
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L123-L148)
- [Upgrade.t.sol:265-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol#L441-L476)

### Upgrade Does Not Change Implementation
Symptoms:
- Script logs old and new implementation are identical.
- Proxy slot unchanged.

Actions:
- Confirm `DEPLOYER_PRIVATE_KEY` holds `UPGRADER_ROLE`.
- Ensure the script actually called `upgradeToAndCall`.
- Check that the implementation was deployed and differs from the old one.

**Section sources**
- [Upgrade.s.sol:78-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L91-L108)
- [Upgrade.s.sol:174-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L207-L209)

### Emergency Scenarios
- If the Safe is misconfigured, do not renounce. Keep the deployer roles and fix the Safe.
- If the timelock delay is too short or too long, adjust through governance proposals once migrated.
- If an upgrade breaks functionality, rely on the fact that proxy addresses do not change; roll back by scheduling a previous implementation through the timelock.

**Section sources**
- [SplitAuthority.s.sol:320-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L371-L421)
- [Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)

## Conclusion
Sigvara’s governance model separates administration from code changes. The Safe manages roles and parameters, while the TimelockController enforces a public delay for upgrades. The phased migration ensures the deployer never loses control prematurely, and the upgrade script provides auditable, dependency-aware upgrades. Storage layout discipline and tests protect live state across versions. For mainnet operations, treat the timelock as the single most important security boundary: proposals should be reviewed publicly, executed only after the delay, and recorded in the deployment artifact.
## Appendices

### Step-by-Step Upgrade Guide
1. Prepare the new implementation locally.
2. Set `TARGET` to the contract being upgraded.
3. Simulate the upgrade without broadcasting.
4. Review dependency checks and ensure dependent contracts are current.
5. Broadcast the upgrade using the governance timelock’s signer.
6. Record the new implementation using the repository’s recording script.
7. Verify the implementation slot changed and state is preserved.

**Section sources**
- [Upgrade.s.sol:23-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L23-L59)
- [Upgrade.s.sol:70-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L123-L148)
- [Upgrade.s.sol:145-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L178-L209)

### Best Practices for Governance Participation
- Treat timelock proposals as public commitments; review them before execution.
- Prefer multi-signature Safe governance with threshold greater than one.
- Keep the timelock delay meaningful and consistent across chains.
- Validate that all dependent contracts are upgraded in order.
- Record implementation addresses and histories in the deployment artifact.

**Section sources**
- [SplitAuthority.s.sol:196-230](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L223-L258)
- [SplitAuthorityFork.t.sol:166-198](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L181-L213)
- [5042002.json:9-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/deployments/5042002.json#L9-L42)
