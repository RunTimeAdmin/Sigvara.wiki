# Deployment Strategies

<cite>
**Referenced Files in This Document**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [script/Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol)
- [script/Upgrade.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol)
- [script/SplitAuthority.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol)
- [script/DeployEpochFees.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol)
- [script/DeployOracleBond.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol)
- [docs/deploy-testnet.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md)
- [src/SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol)
- [src/SigvaraReputation.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol)
- [src/SigvaraStaking.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol)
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
This document defines the deployment strategy for the Sigvara protocol across testnet and mainnet using Foundry scripts. It covers environment configuration, network setup, proxy upgrade procedures with SplitAuthority governance separation, migration strategies, best practices per environment, step-by-step deployment and verification, governance parameter setup, gas optimization during deployment, transaction monitoring, rollback procedures, troubleshooting, and validation steps to ensure successful deployment.

The repository deploys UUPS proxies behind ERC1967 proxy storage slots, wires roles between Identity, Reputation, Staking, Oracle Bond, and Epoch Fees contracts, and records deployed addresses into a chain-specific JSON artifact under `deployments/`. Governance is separated from the deployer through a Safe and TimelockController via the SplitAuthority migration script.

## Project Structure
The deployment surface consists of:
- Foundry configuration defining source layout, remappings, optimizer settings, RPC endpoints, and filesystem permissions for deployment artifacts.
- Core deployment scripts for the registry suite, oracle bond, epoch fees, upgrades, and authority split.
- On-chain contracts implementing Identity, Reputation, and Staking as upgradeable registries.
- A testnet runbook describing Arc testnet setup, simulation, broadcast, verification, and post-deployment tasks.

```mermaid
graph TB
subgraph "Foundry Configuration"
F["foundry.toml"]
end
subgraph "Deployment Scripts"
D["script/Deploy.s.sol"]
OB["script/DeployOracleBond.s.sol"]
EF["script/DeployEpochFees.s.sol"]
U["script/Upgrade.s.sol"]
SA["script/SplitAuthority.s.sol"]
end
subgraph "Contracts"
ID["src/SigvaraIdentity.sol"]
RP["src/SigvaraReputation.sol"]
ST["src/SigvaraStaking.sol"]
end
subgraph "Documentation"
DT["docs/deploy-testnet.md"]
end
F --> D
F --> OB
F --> EF
F --> U
F --> SA
D --> ID
D --> RP
D --> ST
OB --> ST
EF --> ID
DT --> D
```

**Diagram sources**
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L1-L30)
- [script/Deploy.s.sol:1-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L1-L213)
- [script/DeployOracleBond.s.sol:1-128](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L1-L128)
- [script/DeployEpochFees.s.sol:1-69](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L1-L69)
- [script/Upgrade.s.sol:1-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L1-L184)
- [script/SplitAuthority.s.sol:1-455](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L1-L455)
- [src/SigvaraIdentity.sol:1-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L1-L200)
- [src/SigvaraReputation.sol:1-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L1-L200)
- [src/SigvaraStaking.sol:1-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L1-L200)
- [docs/deploy-testnet.md:1-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L1-L208)

**Section sources**
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L1-L30)
- [docs/deploy-testnet.md:1-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L1-L208)

## Core Components
- Deploy.s.sol: Deploys SVR token (or reuses an existing one), then deploys UUPS proxies for Identity, Reputation, and Staking; wires roles; logs parameters; writes `deployments/{chainId}.json` only on broadcast.
- DeployOracleBond.s.sol: Deploys Oracle Bond behind a UUPS proxy, grants SLASHER_ROLE, validates initialization, and appends its address to the existing deployment artifact.
- DeployEpochFees.s.sol: Deploys Epoch Fees behind a UUPS proxy, grants ORACLE_ROLE, and leaves fee gating disabled until governance sets a non-zero fee.
- Upgrade.s.sol: Upgrades a single target proxy to a freshly compiled implementation, reads/writes the ERC1967 implementation slot, checks dependencies, and supports optional init calldata.
- SplitAuthority.s.sol: Multi-phase migration moving DEFAULT_ADMIN_ROLE and UPGRADER_ROLE off the deployer onto a Safe and TimelockController, with safety checks and read-only planning.

Key environment variables include DEPLOYER_PRIVATE_KEY, SVR_ADDRESS, ORACLE_ADDRESS, COMMITTEE_ADDRESS, MINIMUM_STAKE, CHALLENGE_PERIOD, SCORE_CHALLENGE_WINDOW, UNBONDING_PERIOD, MATURITY_RATE_PER_DAY, SLASHER_ADDRESS, SLASH_BENEFICIARY, ORACLE_BOND_AMOUNT, ORACLE_UNBONDING, EPOCH_FEE, REWARD_POOL, IDENTITY_ADDRESS, PROXY, INIT_CALLDATA, SAFE, TIMELOCK, TIMELOCK_MIN_DELAY, and CONFIRM.

**Section sources**
- [script/Deploy.s.sol:12-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L12-L149)
- [script/DeployOracleBond.s.sol:9-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L9-L78)
- [script/DeployEpochFees.s.sol:9-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L9-L67)
- [script/Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L59)
- [script/SplitAuthority.s.sol:7-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L7-L80)

## Architecture Overview
The protocol deploys three core registries behind UUPS proxies:
- SigvaraIdentity anchors agent identities and operator relationships.
- SigvaraReputation stores and finalizes oracle-proposed reputation scores with challenge windows and maturity.
- SigvaraStaking manages stake bonds, slashing workflows, and unbonding periods.

Additional components:
- SigvaraOracleBond manages operator performance bonds and slashing proceeds.
- SigvaraEpochFees enables fee-based coverage gating controlled by governance/oracle roles.

Governance separation:
- DEFAULT_ADMIN_ROLE and UPGRADER_ROLE are moved from the deployer to a Safe and TimelockController through SplitAuthority phases.

```mermaid
graph TB
subgraph "Proxies"
P_ID["SigvaraIdentity Proxy"]
P_RP["SigvaraReputation Proxy"]
P_ST["SigvaraStaking Proxy"]
P_OB["SigvaraOracleBond Proxy"]
P_EF["SigvaraEpochFees Proxy"]
end
subgraph "Implementations"
I_ID["SigvaraIdentity Impl"]
I_RP["SigvaraReputation Impl"]
I_ST["SigvaraStaking Impl"]
I_OB["SigvaraOracleBond Impl"]
I_EF["SigvaraEpochFees Impl"]
end
subgraph "Roles & Governance"
GOV["Safe + TimelockController"]
ORA["Oracle"]
COM["Committee / Slasher"]
end
P_ID --> I_ID
P_RP --> I_RP
P_ST --> I_ST
P_OB --> I_OB
P_EF --> I_EF
GOV --> |UPGRADER_ROLE| P_ID
GOV --> |UPGRADER_ROLE| P_RP
GOV --> |UPGRADER_ROLE| P_ST
GOV --> |UPGRADER_ROLE| P_OB
GOV --> |UPGRADER_ROLE| P_EF
ORA --> |ORACLE_ROLE| P_RP
ORA --> |ORACLE_ROLE| P_EF
COM --> |SLASHING_COMMITTEE_ROLE| P_ST
COM --> |SLASHING_COMMITTEE_ROLE| P_RP
COM --> |SLASHER_ROLE| P_OB
```

**Diagram sources**
- [script/Deploy.s.sol:77-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L77-L121)
- [script/DeployOracleBond.s.sol:50-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L50-L77)
- [script/DeployEpochFees.s.sol:40-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L40-L67)
- [script/SplitAuthority.s.sol:19-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L19-L22)
- [src/SigvaraIdentity.sol:35-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L35-L40)
- [src/SigvaraReputation.sol:84-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L84-L95)
- [src/SigvaraStaking.sol:56-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L56-L62)

## Detailed Component Analysis

### Testnet vs Mainnet Deployment Procedures
- Network configuration is defined in foundry.toml with rpc_endpoints for arc_testnet and arc_mainnet. Gas on Arc chains is USDC at the EVM level.
- The testnet runbook documents chain ID 5042002, funding via faucet.circle.com, simulating before broadcasting, verifying role wiring, committing the deployments artifact, pointing the oracle service, updating frontend constants, and deploying the static site.
- Mainnet usage mirrors testnet commands but uses arc_mainnet and enforces stricter role separation.

```mermaid
flowchart TD
Start(["Start"]) --> Env["Set environment variables<br/>DEPLOYER_PRIVATE_KEY, ORACLE_ADDRESS,<br/>COMMITTEE_ADDRESS, MINIMUM_STAKE"]
Env --> Simulate["Simulate deploy:<br/>forge script script/Deploy.s.sol --rpc-url arc_testnet -vvvv"]
Simulate --> Review{"Review output<br/>and warnings?"}
Review --> |No| Fix["Fix env or roles"]
Fix --> Simulate
Review --> |Yes| Broadcast["Broadcast deploy:<br/>forge script script/Deploy.s.sol --rpc-url arc_testnet --broadcast -vvvv"]
Broadcast --> Record["Record block number and commit<br/>deployments/{chainId}.json"]
Record --> Verify["Verify parameters and roles on-chain"]
Verify --> PointOracle["Point oracle service at deployed proxies"]
PointOracle --> UpdateFrontend["Update frontend constants and docs"]
UpdateFrontend --> End(["Done"])
```

**Diagram sources**
- [foundry.toml:22-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L22-L30)
- [docs/deploy-testnet.md:27-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L27-L137)
- [script/Deploy.s.sol:17-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L17-L39)

**Section sources**
- [foundry.toml:22-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L22-L30)
- [docs/deploy-testnet.md:1-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L1-L208)
- [script/Deploy.s.sol:17-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L17-L39)

### Proxy Upgrade Procedures with SplitAuthority
- Upgrade.s.sol deploys a fresh implementation for a chosen target, calls upgradeToAndCall on the proxy, verifies the ERC1967 implementation slot changed, and optionally executes init calldata atomically.
- Dependency checks prevent upgrading Reputation or Staking before their required identity functions exist, avoiding live breakage when implementations are out of order.
- SplitAuthority.s.sol moves DEFAULT_ADMIN_ROLE and UPGRADER_ROLE off the deployer in five phases: plan, deploy-timelock, grant-admin, safe-calldata, renounce. Phase 5 refuses unless all replacements are verified on-chain.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Forge as "Forge Script"
participant Proxy as "UUPS Proxy"
participant Impl as "New Implementation"
participant Chain as "Chain State"
Dev->>Forge : Set TARGET, PROXY (optional), INIT_CALLDATA
Forge->>Forge : _checkDependencies(target, proxy)
Forge->>Chain : Read old impl via ERC1967 slot
Forge->>Impl : Deploy new implementation
Forge->>Proxy : upgradeToAndCall(newImpl, initData)
Forge->>Chain : Read new impl via ERC1967 slot
alt Slot changed
Forge-->>Dev : Success log
else Slot unchanged
Forge-->>Dev : Revert ImplementationUnchanged
end
```

**Diagram sources**
- [script/Upgrade.s.sol:60-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L60-L95)
- [script/Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L135)
- [script/Upgrade.s.sol:143-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L143-L176)

```mermaid
stateDiagram-v2
[*] --> Plan
Plan --> DeployTimelock : "PHASE=deploy-timelock"
DeployTimelock --> GrantAdmin : "PHASE=grant-admin"
GrantAdmin --> SafeCalldata : "Execute from Safe"
SafeCalldata --> Renounce : "PHASE=renounce CONFIRM=yes-drop-the-deployer"
Renounce --> [*]
```

**Diagram sources**
- [script/SplitAuthority.s.sol:110-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L110-L120)
- [script/SplitAuthority.s.sol:210-230](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L210-L230)
- [script/SplitAuthority.s.sol:238-256](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L238-L256)
- [script/SplitAuthority.s.sol:269-298](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L269-L298)
- [script/SplitAuthority.s.sol:320-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L320-L364)

**Section sources**
- [script/Upgrade.s.sol:12-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L59)
- [script/Upgrade.s.sol:60-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L60-L95)
- [script/Upgrade.s.sol:110-176](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L176)
- [script/SplitAuthority.s.sol:7-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L7-L80)
- [script/SplitAuthority.s.sol:110-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L110-L120)
- [script/SplitAuthority.s.sol:210-230](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L210-L230)
- [script/SplitAuthority.s.sol:238-256](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L238-L256)
- [script/SplitAuthority.s.sol:269-298](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L269-L298)
- [script/SplitAuthority.s.sol:320-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L320-L364)

### Migration Strategies
- Use Deploy.s.sol for initial registry deployment and role wiring.
- Use DeployOracleBond.s.sol to add operator bonding; it merges into the existing deployments artifact rather than replacing it.
- Use DeployEpochFees.s.sol to enable fee gating later; defaults keep gating disabled until governance sets a non-zero fee.
- Use SplitAuthority.s.sol to move admin and upgrader roles off the deployer safely, with phase-gated execution and on-chain verification.

```mermaid
flowchart TD
A["Initial Deploy"] --> B["Deploy Oracle Bond"]
B --> C["Deploy Epoch Fees"]
C --> D["Split Authority"]
D --> E["Governed Upgrades"]
```

**Diagram sources**
- [script/Deploy.s.sol:77-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L77-L149)
- [script/DeployOracleBond.s.sol:101-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L101-L121)
- [script/DeployEpochFees.s.sol:9-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L9-L28)
- [script/SplitAuthority.s.sol:19-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L19-L22)

**Section sources**
- [script/Deploy.s.sol:77-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L77-L149)
- [script/DeployOracleBond.s.sol:101-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L101-L121)
- [script/DeployEpochFees.s.sol:9-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L9-L28)
- [script/SplitAuthority.s.sol:19-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L19-L22)

### Deployment Best Practices by Environment
- Development:
  - Use local forks or testnets; simulate all scripts with -vvvv before broadcasting.
  - Keep private keys out of the repository; export them in your shell session only.
  - Validate role separation warnings and fix misconfigurations early.
- Staging/Testnet:
  - Follow the testnet runbook: fund deployer, simulate, broadcast, record block number, verify parameters and roles, point oracle, update frontend constants, and commit the artifact.
  - Use distinct addresses for deployer, oracle, and committee to avoid concentrated power.
- Production/Mainnet:
  - Enforce strict role separation; the deployer must not be oracle or committee.
  - Complete SplitAuthority migration before enabling governance-controlled upgrades.
  - Use TimelockController with a meaningful minimum delay; proposers should be the Safe, executors open to allow public execution after delay.
  - Record and verify implementation addresses post-upgrade using the repository’s recording utility referenced by Upgrade.s.sol.

**Section sources**
- [docs/deploy-testnet.md:27-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L27-L137)
- [script/Deploy.s.sol:151-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L151-L169)
- [script/SplitAuthority.s.sol:19-22](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L19-L22)
- [script/Upgrade.s.sol:50-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L50-L58)

### Step-by-Step Guides for Deploying All Contracts
- Prerequisites:
  - Ensure lib/ is populated and foundry.toml is configured.
  - Fund the deployer with USDC on Arc testnet if applicable.
- Deploy Core Registries:
  - Export DEPLOYER_PRIVATE_KEY, ORACLE_ADDRESS, COMMITTEE_ADDRESS, MINIMUM_STAKE.
  - Simulate: forge script script/Deploy.s.sol --rpc-url arc_testnet -vvvv.
  - Broadcast: forge script script/Deploy.s.sol --rpc-url arc_testnet --broadcast -vvvv.
  - Commit deployments/{chainId}.json.
- Deploy Oracle Bond:
  - Export SVR_ADDRESS and optional SLASHER_ADDRESS, SLASH_BENEFICIARY, ORACLE_BOND_AMOUNT, ORACLE_UNBONDING.
  - Run DeployOracleBond.s.sol; it appends .oracleBond to the artifact.
- Deploy Epoch Fees:
  - Export SVR_ADDRESS, IDENTITY_ADDRESS, optional ORACLE_ADDRESS, REWARD_POOL, EPOCH_FEE.
  - Run DeployEpochFees.s.sol; fee gating remains disabled until set.
- Verify:
  - Check minimum stake, challenge period, unbonding period, and role assignments on Identity, Reputation, and Staking.
  - Confirm oracle and committee roles where applicable.

**Section sources**
- [docs/deploy-testnet.md:47-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L47-L137)
- [script/Deploy.s.sol:62-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L62-L149)
- [script/DeployOracleBond.s.sol:38-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L38-L77)
- [script/DeployEpochFees.s.sol:30-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L30-L67)

### Verifying Source Code
- The repository configures OpenZeppelin remappings and optimizer settings in foundry.toml.
- For Arc testnet/mainnet, do not add etherscan entries for chain IDs 5042002/5042 until native metadata support exists; see the note in foundry.toml regarding unknown chain IDs breaking forge script verification flows.
- After deployment, use cast call to verify key parameters and roles on-chain as documented in the testnet runbook.

**Section sources**
- [foundry.toml:1-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L1-L14)
- [foundry.toml:22-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L22-L30)
- [docs/deploy-testnet.md:113-131](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L113-L131)

### Setting Up Governance Parameters
- Initial parameters:
  - MINIMUM_STAKE: default 1,000 units of an 18-decimal token; override for non-18 decimals like USDC.
  - CHALLENGE_PERIOD: default 7 days.
  - SCORE_CHALLENGE_WINDOW: default 6 hours.
  - UNBONDING_PERIOD: default 21 days.
  - MATURITY_RATE_PER_DAY: default 4 points/day.
- Oracle and Committee:
  - ORACLE_ADDRESS: wallet that may call updateReputation().
  - COMMITTEE_ADDRESS: initial SLASHING_COMMITTEE_ROLE holder.
- Oracle Bond:
  - SLASHER_ADDRESS: granted SLASHER_ROLE.
  - SLASH_BENEFICIARY: destination for slashed bonds.
  - ORACLE_BOND_AMOUNT: minimum bond.
  - ORACLE_UNBONDING: unbonding cooldown.
- Epoch Fees:
  - EPOCH_FEE: initial per-epoch fee (default 0 disables gating).
  - REWARD_POOL: validator/oracle reward destination.

**Section sources**
- [script/Deploy.s.sol:41-56](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L41-L56)
- [script/Deploy.s.sol:66-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L66-L72)
- [script/DeployOracleBond.s.sol:32-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L32-L34)
- [script/DeployOracleBond.s.sol:42-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L42-L46)
- [script/DeployEpochFees.s.sol:34-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L34-L38)

### Gas Optimization During Deployment
- foundry.toml enables optimizer with 200 runs and solc version 0.8.24.
- On Arc networks, fee estimation may require --legacy flag for forge script runs.
- Avoid unnecessary state changes in deployment scripts; rely on deterministic initialization and minimal role grants.
- Prefer reusing existing tokens (SVR_ADDRESS) on mainnet to reduce deployment cost and complexity.

**Section sources**
- [foundry.toml:10-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L10-L12)
- [foundry.toml:22-26](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L22-L26)
- [script/Deploy.s.sol:171-178](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L171-L178)

### Transaction Monitoring
- Use cast balance to confirm deployer funding.
- Record the deploy block number for oracle FROM_BLOCK configuration.
- Monitor contract creation transactions and role grant events via block explorers or RPC queries.
- Post-upgrade, verify the ERC1967 implementation slot changed and that dependency checks passed.

**Section sources**
- [docs/deploy-testnet.md:47-56](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L47-L56)
- [docs/deploy-testnet.md:106-111](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L106-L111)
- [script/Upgrade.s.sol:78-95](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L78-L95)

### Rollback Procedures
- There is no automatic rollback; upgrades replace the implementation address. If an upgrade breaks functionality:
  - Do not proceed with further upgrades until resolved.
  - If SplitAuthority has been completed, propose a revert through the TimelockController with appropriate delay.
  - If SplitAuthority is not complete, the deployer still holds UPGRADER_ROLE and can revert to a known-good implementation, but this should be avoided on mainnet.
- Always validate storage layout compatibility before upgrading; the repository emphasizes slot-pinning tests and fork rehearsals.

**Section sources**
- [script/Upgrade.s.sol:46-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L46-L48)
- [script/SplitAuthority.s.sol:320-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L320-L364)

## Dependency Analysis
The deployment scripts establish explicit dependencies:
- Staking depends on Identity and Reputation being wired.
- Reputation depends on Identity for operatorChangedAt and identity binding.
- Epoch Fees depends on Identity and SVR token.
- Oracle Bond depends on SVR token and governance roles.

```mermaid
graph LR
ST["SigvaraStaking"] --> ID["SigvaraIdentity"]
ST --> RP["SigvaraReputation"]
RP --> ID
EF["SigvaraEpochFees"] --> ID
EF --> SVR["SVR Token"]
OB["SigvaraOracleBond"] --> SVR
```

**Diagram sources**
- [script/Deploy.s.sol:97-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L97-L121)
- [script/DeployEpochFees.s.sol:40-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L40-L67)
- [script/DeployOracleBond.s.sol:50-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L50-L77)

**Section sources**
- [script/Deploy.s.sol:97-121](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L97-L121)
- [script/DeployEpochFees.s.sol:40-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L40-L67)
- [script/DeployOracleBond.s.sol:50-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L50-L77)

## Performance Considerations
- Optimizer enabled with 200 runs reduces bytecode size and runtime costs.
- Use --legacy with forge script on Arc networks if fee estimation fails.
- Minimize role grants and initialization calls; batch operations where possible.
- Avoid deploying redundant tokens; reuse SVR_ADDRESS on mainnet.
- Monitor gas usage during simulation and broadcast; adjust MINIMUM_STAKE appropriately for non-18 decimal tokens.
## Troubleshooting Guide
Common issues and resolutions:
- Role separation warnings:
  - If oracle or committee equals the deployer, the script warns on testnet and refuses on mainnet. Separate these roles before deploying.
- Fee estimation failures:
  - Add --legacy to forge script commands on Arc networks.
- Missing deployment artifact:
  - Ensure you ran with --broadcast; dry runs do not write deployments/{chainId}.json.
- Proxy upgrade dependency errors:
  - Upgrade Identity before Reputation or Staking if they depend on newly added functions.
- Safe/Timelock migration failures:
  - Verify Safe code exists and is reachable; ensure Timelock has proposer role and non-zero delay; execute safe-calldata from the Safe itself.
- Frontend mismatch:
  - Update frontend constants and docs after deployment; verify asset cache busting and CDN cache clearing.

**Section sources**
- [script/Deploy.s.sol:151-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L151-L169)
- [foundry.toml:22-26](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L22-L26)
- [script/Deploy.s.sol:195-211](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L195-L211)
- [script/Upgrade.s.sol:110-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L135)
- [script/SplitAuthority.s.sol:395-404](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L395-L404)
- [docs/deploy-testnet.md:154-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L154-L208)

## Conclusion
The Sigvara deployment strategy centers on deterministic Foundry scripts, UUPS proxies, and careful role management. Testnet deployment follows a clear simulation-to-broadcast workflow with verification and oracle integration. Mainnet requires strict role separation and governance through Safe and TimelockController. Upgrades are guarded by dependency checks and ERC1967 slot verification, while SplitAuthority ensures irreversible authority transfer only after on-chain proof of Safe and Timelock readiness. Following the documented best practices, environment configurations, and troubleshooting steps will help ensure reliable and secure deployments across environments.
## Appendices

### Environment Variables Reference
- DEPLOYER_PRIVATE_KEY: Required for broadcast operations.
- SVR_ADDRESS: Existing ERC-20 to use as bond token on mainnet; otherwise deploys testnet token.
- ORACLE_ADDRESS: Wallet granted ORACLE_ROLE on Reputation and Epoch Fees.
- COMMITTEE_ADDRESS: Initial SLASHING_COMMITTEE_ROLE holder.
- MINIMUM_STAKE: Minimum stake in wei; override for non-18 decimals.
- CHALLENGE_PERIOD: Slash challenge window in seconds.
- SCORE_CHALLENGE_WINDOW: Reputation score challenge window in seconds.
- UNBONDING_PERIOD: Unbonding cooldown in seconds.
- MATURITY_RATE_PER_DAY: Points released per day for reputation maturity.
- SLASHER_ADDRESS: Granted SLASHER_ROLE on Oracle Bond.
- SLASH_BENEFICIARY: Destination for slashed bonds.
- ORACLE_BOND_AMOUNT: Minimum bond amount.
- ORACLE_UNBONDING: Oracle unbonding cooldown.
- EPOCH_FEE: Initial per-epoch fee (0 disables gating).
- REWARD_POOL: Reward destination for validators/oracles.
- IDENTITY_ADDRESS: Required for Epoch Fees deployment.
- PROXY: Override proxy address for upgrades.
- INIT_CALLDATA: Optional abi-encoded initializer call for upgrades.
- SAFE: Safe address for SplitAuthority migration.
- TIMELOCK: TimelockController address for SplitAuthority migration.
- TIMELOCK_MIN_DELAY: Minimum delay for TimelockController.
- CONFIRM: Must be yes-drop-the-deployer for renounce phase.

**Section sources**
- [script/Deploy.s.sol:24-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L24-L39)
- [script/DeployOracleBond.s.sol:19-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L19-L27)
- [script/DeployEpochFees.s.sol:20-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L20-L28)
- [script/Upgrade.s.sol:27-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L27-L44)
- [script/SplitAuthority.s.sol:68-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L68-L76)
