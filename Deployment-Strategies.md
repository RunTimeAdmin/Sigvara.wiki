# Deployment Strategies

<cite>
**Referenced Files in This Document**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [script/Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol)
- [script/Upgrade.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol)
- [script/SplitAuthority.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol)
- [script/DeployEpochFees.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol)
- [script/DeployOracleBond.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol)
- [script/DeployReader.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployReader.s.sol)
- [scripts/check-mainnet.sh](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-mainnet.sh)
- [scripts/record-implementations.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/record-implementations.mjs)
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
- Core deployment scripts for the registry suite, oracle bond, epoch fees, the stateless reader, upgrades, and authority split.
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
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [script/Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol)
- [script/DeployOracleBond.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol)
- [script/DeployEpochFees.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol)
- [script/Upgrade.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol)
- [script/SplitAuthority.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol)
- [src/SigvaraIdentity.sol:1-213](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L1-L213)
- [src/SigvaraReputation.sol:1-224](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L1-L224)
- [src/SigvaraStaking.sol:1-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L1-L239)
- [docs/deploy-testnet.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md)

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [docs/deploy-testnet.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md)

## Core Components
- Deploy.s.sol: Takes the stake token from `STAKE_TOKEN_ADDRESS`, which must be Arc's USDC on mainnet; elsewhere, with none named, stakes the SVR token, deploying the testnet one unless `SVR_ADDRESS` names one. Then deploys UUPS proxies for Identity, Reputation, and Staking; wires roles, and grants the pause guardian its role on all three when `GUARDIAN_ADDRESS` is set; logs parameters; writes `deployments/{chainId}.json` only on broadcast.
- DeployOracleBond.s.sol: Takes the bond token from `BOND_TOKEN_ADDRESS`, which must be Arc's USDC on mainnet; elsewhere, with none named, the registry holds the SVR token from `SVR_ADDRESS`. Then deploys Oracle Bond behind a UUPS proxy, grants SLASHER_ROLE (and the guardian role, when set), validates initialization, and appends its address to the existing deployment artifact.
- DeployEpochFees.s.sol: Deploys Epoch Fees behind a UUPS proxy, grants ORACLE_ROLE, sets the epoch length and the operator bond registry, records the address as `epochFees` in the artifact, and leaves fee gating disabled until governance sets a non-zero fee. It refuses to run on Arc mainnet.
- DeployReader.s.sol: Deploys `SigvaraReader`, the stateless read for contracts that gate on an agent's standing. It has no proxy, no roles and nothing to initialize, and nothing in the protocol reads from it. It is deployed on Arc testnet at `0xE7FA0d55f5792E9E552419aFA374dE2FB2Eef0A1` (block 76939584, tag `arc-testnet-2026-12-12`), for the USDC staking contract of 12 December 2026. A reader built from `main` reads staking's `slashState`, which a staking proxy from before that view cannot answer, so every `trust` call for a registered agent would revert there; deploy one only against a staking proxy that has the view, with `SMOKE_AGENT` set. The two earlier testnet readers, `0x99B15D0a2cdaf8610D3fBa6C7c0ed2D48b34fa17` and `0x2921b4eE879CdF5793FA273BbDc4E7dF01ABcef8`, still answer, but each reads the bond and slash state from the retired SVR staking contract, whose address it fixed when it was deployed, and the status and score from the live identity and reputation registries ([SigvaraReader.sol:46-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol#L46-L59), [integration.md:270-271](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/integration.md#L270-L271)). So an agent that has not bonded again in USDC can still read as trusted there: use the current reader. `isTrusted(agent, minScore, minBond)` also holds the bond to a minimum of the caller's own ([SigvaraReader.sol:82-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReader.sol#L82-L85)).
- DeployValidator.s.sol: Deploys `SigvaraValidator`, which answers ERC-8004 validation requests with the Sigvara score. It has no proxy and no roles: the four registries it names are fixed at construction, and its owner, the publisher's address, is the only account that can answer. Ownership moves in two steps. It is deployed on Arc testnet at `0x66A2F051C32CD897082840fe3bae59Df3833c263` (block 74645550, tag `arc-testnet-2026-11-29`) ([DeployValidator.s.sol:8-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployValidator.s.sol#L8-L29)).
- MoveStake.s.sol: Moves Arc testnet's agent stake from the faucet SVR token to USDC, which an upgrade cannot do because the stake token is set once, at initialization. It deploys a new staking contract on USDC with the old one's challenge and unbonding periods, gives the committee and the guardian their roles on it, grants it `STAKING_CORE_ROLE` on identity and reputation, points the identity registry's stake view at it, and revokes the old contract's roles, so nothing filed there can change an agent's standing. Each step is sent only when the chain does not already show it, so a run that stops part way is finished by running it again with `NEW_STAKING_ADDRESS`, and a run with nothing left to do sends nothing. It runs only on Arc testnet: mainnet deploys its registries on USDC from the start. The order around it, with the operator bond moved first, is [section 10 of the operations runbook](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#10-moving-the-stake-and-the-operator-bond-to-usdc). It ran on Arc testnet on 12 December 2026: the new staking contract is `0xf608922C76Ba5a93CE2B233310cE8DcE23A359C3`, and the identity registry's stake view moved to it in block 76939473.
- Upgrade.s.sol: Upgrades a single target proxy to a freshly compiled implementation, reads the ERC1967 implementation slot before and after the upgrade, checks dependencies and that the proxy is the kind the target names, and supports optional init calldata. After the handover it cannot act as the timelock that holds `UPGRADER_ROLE`.
- SplitAuthority.s.sol: Multi-phase migration moving DEFAULT_ADMIN_ROLE and UPGRADER_ROLE off the deployer onto a Safe and TimelockController, with safety checks and read-only planning. It needs the four launch registries (`identity`, `reputation`, `staking`, `oracleBond`) in the artifact in every phase that reads them (plan, grant, safe-calldata and renounce) and stops with `MissingTarget` at one that is missing, zero or without code; `epochFees` is optional. Phases 3 and 5 refuse a timelock that is not the one phase 2 creates from the deployer, and phases 2 to 5 refuse a Safe that is an EIP-7702 delegated account. The renounce phase also holds the timelock and the Safe to the arrangement the ADR describes (see Governance and Upgrades) and refuses what falls short. It believes the Safe only as Safe's own published code, made by Safe's own factory, with no module and no guard, and it will not run without a fresh passing report from `scripts/check-before-renounce.mjs`.

Key environment variables include DEPLOYER_PRIVATE_KEY, STAKE_TOKEN_ADDRESS, BOND_TOKEN_ADDRESS, SVR_ADDRESS, ORACLE_ADDRESS, COMMITTEE_ADDRESS, GUARDIAN_ADDRESS, MINIMUM_STAKE, CHALLENGE_PERIOD, SCORE_CHALLENGE_WINDOW, UNBONDING_PERIOD, MATURITY_RATE_PER_DAY, SLASHER_ADDRESS, SLASH_BENEFICIARY, ORACLE_BOND_AMOUNT, ORACLE_UNBONDING, EPOCH_FEE, EPOCH_LENGTH, OPERATOR_BOND, REWARD_POOL, IDENTITY_ADDRESS, REPUTATION_ADDRESS, STAKING_ADDRESS, SMOKE_AGENT, TARGET, PROXY, INIT_CALLDATA, PHASE, SAFE, TIMELOCK, TIMELOCK_MIN_DELAY, and CONFIRM.

**Section sources**
- [script/Deploy.s.sol:13-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L13-L235)
- [script/DeployOracleBond.s.sol:9-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L9-L142)
- [script/DeployEpochFees.s.sol:9-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L9-L181)
- [script/DeployValidator.s.sol:8-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployValidator.s.sol#L8-L29)
- [script/Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [script/SplitAuthority.s.sol:7-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L7-L142)

## Architecture Overview
The protocol deploys three core registries behind UUPS proxies:
- SigvaraIdentity anchors agent identities and operator relationships.
- SigvaraReputation stores and finalizes oracle-proposed reputation scores with challenge windows and maturity.
- SigvaraStaking manages stake bonds, slashing workflows, and unbonding periods.

Additional components:
- SigvaraOracleBond manages operator performance bonds and slashing proceeds.
- SigvaraEpochFees enables fee-based coverage gating controlled by governance/oracle roles. It has never been deployed and is left out of the mainnet launch.

Governance separation:
- DEFAULT_ADMIN_ROLE and UPGRADER_ROLE are moved from the deployer to a Safe and TimelockController through SplitAuthority phases: the Safe ends up with the admin role and the timelock (48 hours by default) with the upgrader role.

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
- [script/Deploy.s.sol:153-202](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L153-L202)
- [script/DeployOracleBond.s.sol:110-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L110-L141)
- [script/DeployEpochFees.s.sol:82-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L82-L181)
- [script/SplitAuthority.s.sol:20-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L20-L24)
- [src/SigvaraIdentity.sol:37-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L37-L42)
- [src/SigvaraReputation.sol:83-94](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraReputation.sol#L83-L94)
- [src/SigvaraStaking.sol:59-65](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L59-L65)

## Detailed Component Analysis

### Testnet vs Mainnet Deployment Procedures
- Network configuration is defined in foundry.toml with rpc_endpoints for arc_testnet and arc_mainnet. Gas on Arc chains is USDC at the EVM level.
- The testnet runbook documents chain ID 5042002, funding via faucet.circle.com, simulating before broadcasting, verifying role wiring, committing the deployments artifact, pointing the oracle service, updating frontend constants, and deploying the static site.
- Mainnet usage mirrors testnet commands but uses arc_mainnet and enforces stricter rules before anything is sent. `Deploy.s.sol` refuses to run on chain 5042 without `STAKE_TOKEN_ADDRESS`, with any stake token but Arc's USDC (which must answer as a 6-decimal token), with the oracle or committee equal to the deployer or to each other, without a `GUARDIAN_ADDRESS` that is none of them, with `MINIMUM_STAKE` at the testnet default, under the published 5 USDC or over 1,000,000 USDC, or with periods outside the floors and ceilings the contracts enforce, or with an unbonding period that is not longer than the challenge period (`UnbondingNotAfterChallenge`, the order staking's setters keep). `DeployOracleBond.s.sol` applies the same kind of checks to its bond amount (not the default, not under 1,000 USDC or over 1,000,000 USDC), its unbonding period and its guardian. The variable is named in the error. On chain 5042 its bond token must be Arc's USDC at 6 decimals (`BondTokenNotSet`, `BondTokenInvalid`), and it does not read `SVR_ADDRESS`.

```mermaid
flowchart TD
Start(["Start"]) --> Env["Set environment variables<br/>DEPLOYER_PRIVATE_KEY, ORACLE_ADDRESS,<br/>COMMITTEE_ADDRESS, MINIMUM_STAKE"]
Env --> Simulate["Simulate deploy:<br/>forge script script/Deploy.s.sol --rpc-url arc_testnet -vvvv"]
Simulate --> Review{"Review output<br/>and warnings?"}
Review --> |No| Fix["Fix env or roles"]
Fix --> Simulate
Review --> |Yes| Broadcast["Broadcast deploy:<br/>forge script script/Deploy.s.sol --rpc-url arc_testnet --broadcast -vvvv"]
Broadcast --> Record["Record block number"]
Record --> Verify["Verify parameters and roles on-chain"]
Verify --> CheckProxies["Check each proxy on chain:<br/>record-implementations.mjs"]
CheckProxies --> CommitArtifact["Commit deployments/{chainId}.json"]
CommitArtifact --> PointOracle["Point oracle service at deployed proxies"]
PointOracle --> UpdateFrontend["Update frontend constants and docs"]
UpdateFrontend --> End(["Done"])
```

**Diagram sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [docs/deploy-testnet.md:29-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L29-L151)
- [script/Deploy.s.sol:19-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L19-L68)

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [docs/deploy-testnet.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md)
- [script/Deploy.s.sol:19-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L19-L68)

### Proxy Upgrade Procedures with SplitAuthority
- Upgrade.s.sol deploys a fresh implementation for a chosen target, calls upgradeToAndCall on the proxy, verifies the ERC1967 implementation slot changed, and optionally executes init calldata atomically. That works only while the broadcasting key holds both roles, as the deployer does before the handover: reinitializers are admin-gated and the timelock is not the admin, so a timelocked upgrade lands with empty data and the Safe calls the reinitializer in a second transaction.
- Dependency checks prevent upgrading Reputation or Staking before their required identity functions exist, avoiding live breakage when implementations are out of order. A `PROXY` override must also answer a getter only the target kind has, or the run reverts.
- SplitAuthority.s.sol moves DEFAULT_ADMIN_ROLE and UPGRADER_ROLE off the deployer in five phases: plan, deploy-timelock, grant (`grant-admin` is the old name and still works), safe-calldata, renounce. `PHASE=deploy-treasury` builds the treasury the same way, before the bond registry is deployed, because `script/DeployOracleBond.s.sol` refuses a plain account as the mainnet slash beneficiary. The grant phase gives admin to the Safe and upgrader to the timelock, and the deployer keeps both through it. Phase 4 has the Safe itself remove the deployer's admin role, which proves the Safe can execute against these contracts. Before phase 5, run `scripts/check-before-renounce.mjs`, which phase 5 will not run without: it replays the grant history (`scripts/check-role-holders.mjs` with `BEFORE_RENOUNCE=1`) and the Safe's own log since the Safe was made, reads the timelock's queue, all at one finalized block, and writes a report that counts for an hour and only until the Safe or the deployer makes a transaction or a timelock operation runs. The script's own checks read the contracts it is shown, AccessControl cannot list holders, and only the history shows a holder nobody expected, who is cheap to remove now and slow to remove once the upgrader role answers only to the timelock. Phase 5 refuses unless all replacements are verified on-chain, including that the Safe is not one the deployer can drive alone (an owner at threshold 1), that the Safe is Safe's own published code made by Safe's own factory with no module and no guard, that the timelock is the one phase 2 created (its code, its creator, a delay of at least 48 hours, the Safe as proposer and canceller, open execution, no outside admin), and that on every registry `UPGRADER_ROLE` administers itself and the slasher, committee and staking-core roles can be granted only through the timelock.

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
- [script/Upgrade.s.sol:71-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L71-L108)
- [script/Upgrade.s.sol:127-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L162)
- [script/Upgrade.s.sol:190-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L190-L223)

```mermaid
stateDiagram-v2
[*] --> Plan
Plan --> DeployTimelock : "PHASE=deploy-timelock"
DeployTimelock --> GrantAdmin : "PHASE=grant"
GrantAdmin --> SafeCalldata : "Execute from Safe"
SafeCalldata --> Renounce : "PHASE=renounce CONFIRM=yes-drop-the-deployer"
Renounce --> [*]
```

**Diagram sources**
- [script/SplitAuthority.s.sol:276-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L276-L287)
- [script/SplitAuthority.s.sol:406-432](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L406-L432)
- [script/SplitAuthority.s.sol:438-472](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L438-L472)
- [script/SplitAuthority.s.sol:489-522](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L489-L522)
- [script/SplitAuthority.s.sol:580-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L580-L647)

**Section sources**
- [script/Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [script/Upgrade.s.sol:71-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L71-L108)
- [script/Upgrade.s.sol:127-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L223)
- [script/SplitAuthority.s.sol:7-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L7-L142)
- [script/SplitAuthority.s.sol:276-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L276-L287)
- [script/SplitAuthority.s.sol:406-432](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L406-L432)
- [script/SplitAuthority.s.sol:438-472](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L438-L472)
- [script/SplitAuthority.s.sol:489-522](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L489-L522)
- [script/SplitAuthority.s.sol:580-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L580-L647)

### Migration Strategies
- Use Deploy.s.sol for initial registry deployment and role wiring.
- Use DeployOracleBond.s.sol to add operator bonding; it merges into the existing deployments artifact rather than replacing it.
- Use DeployEpochFees.s.sol to enable fee gating later; defaults keep gating disabled until governance sets a non-zero fee. It is refused on mainnet while the module is left out of the launch.
- Use DeployReader.s.sol at any time to add the stateless reader; nothing in the protocol depends on it.
- Use SplitAuthority.s.sol to move admin and upgrader roles off the deployer safely, with phase-gated execution and on-chain verification.

```mermaid
flowchart TD
A["Initial Deploy"] --> B["Deploy Oracle Bond"]
B --> C["Deploy Epoch Fees<br/>(refused on mainnet)"]
C --> D["Split Authority"]
D --> E["Governed Upgrades"]
```

**Diagram sources**
- [script/Deploy.s.sol:153-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L153-L235)
- [script/DeployOracleBond.s.sol:266-289](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L266-L289)
- [script/DeployEpochFees.s.sol:9-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L9-L52)
- [script/SplitAuthority.s.sol:20-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L20-L24)

**Section sources**
- [script/Deploy.s.sol:153-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L153-L235)
- [script/DeployOracleBond.s.sol:266-289](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L266-L289)
- [script/DeployEpochFees.s.sol:9-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L9-L52)
- [script/SplitAuthority.s.sol:20-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L20-L24)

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
  - Name a pause guardian that is a different, lighter key from the deployer, the oracle and the committee (and the slasher, on the bond registry).
  - A Safe with a threshold of one, or one that shares an owner with the committee, defeats the split. `check_safes` in `scripts/check-mainnet.sh` fails on both. The `renounce` phase refuses a Safe with a threshold under 2 (`DeployerCanActAlone` when the deployer is an owner, `SafeThresholdTooLow` otherwise), one that is an EIP-7702 delegated account (`SafeIsADelegatedAccount`), and any address that is not a Safe proxy running Safe's published code, made by Safe's own factory, with no module and no guard (`SafeNotRecognized` and the errors after it); only `check_safes`, given the owners the signers confirmed on their own devices, compares the Safe's owners with the committee's.
  - Run the matching check in `scripts/check-mainnet.sh` after each step. After the Safe has removed the deployer's admin and before the `renounce` phase, run `scripts/check-before-renounce.mjs`, which runs `scripts/check-role-holders.mjs` with `BEFORE_RENOUNCE=1` (the deployer is then expected to hold `UPGRADER_ROLE` beside the timelock) and replays the Safe's log; the `renounce` phase refuses without its passing report. Run `scripts/check-role-holders.mjs` again without `BEFORE_RENOUNCE` after the handover. The replay starts at the artifact's `deployBlock`, which `Deploy.s.sol` writes; leave it as written, because a later block hides the grants before it.
  - Record and verify implementation addresses post-upgrade using the repository’s recording utility referenced by Upgrade.s.sol. Then compare the deployed code with a build (`node scripts/check-bytecode.mjs`, with `CHAIN_ID` and `RPC_URL` set for a chain other than Arc testnet), verify the source on the explorer, and tag the commit it was built from.

**Section sources**
- [docs/deploy-testnet.md:29-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L29-L151)
- [script/Deploy.s.sol:237-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L237-L255)
- [script/SplitAuthority.s.sol:20-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L20-L24)
- [script/Upgrade.s.sol:61-69](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L61-L69)

### Step-by-Step Guides for Deploying All Contracts
- Prerequisites:
  - Ensure lib/ is populated (`sh scripts/fetch-deps.sh` fetches OpenZeppelin and forge-std, each at a pinned commit; there are no submodules) and foundry.toml is configured.
  - Fund the deployer with USDC on Arc testnet if applicable.
- Deploy Core Registries:
  - Export DEPLOYER_PRIVATE_KEY, ORACLE_ADDRESS, COMMITTEE_ADDRESS, MINIMUM_STAKE (and, on mainnet, STAKE_TOKEN_ADDRESS and GUARDIAN_ADDRESS).
  - Simulate: forge script script/Deploy.s.sol --rpc-url arc_testnet -vvvv.
  - Broadcast: forge script script/Deploy.s.sol --rpc-url arc_testnet --broadcast -vvvv.
  - Check every proxy in the artifact against the chain with `node scripts/record-implementations.mjs` (run `cd oracle && npm ci` once first; it exits non-zero on an address that is not a proxy). Do not use `--resume`: the file is written when forge runs the script locally, before the transactions confirm.
  - Commit deployments/{chainId}.json.
- Deploy Oracle Bond:
  - Export BOND_TOKEN_ADDRESS (Arc's USDC on mainnet; elsewhere, leave it unset and export SVR_ADDRESS to bond the SVR token) and optional SLASHER_ADDRESS, SLASH_BENEFICIARY, ORACLE_BOND_AMOUNT, ORACLE_UNBONDING, GUARDIAN_ADDRESS. The slasher and the beneficiary must be different addresses and both default to the deployer, so state at least one of them.
  - Run DeployOracleBond.s.sol; it appends .oracleBond to the artifact.
- Deploy Epoch Fees:
  - Export SVR_ADDRESS, IDENTITY_ADDRESS, optional ORACLE_ADDRESS, REWARD_POOL, EPOCH_FEE, EPOCH_LENGTH, OPERATOR_BOND (it defaults to the artifact's `oracleBond`, so deploy the bond registry first).
  - Run DeployEpochFees.s.sol; fee gating remains disabled until set. It refuses to run on mainnet.
- Verify:
  - Check minimum stake, challenge period, unbonding period, and role assignments on Identity, Reputation, and Staking.
  - Confirm oracle and committee roles where applicable.

**Section sources**
- [docs/deploy-testnet.md:49-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L49-L151)
- [script/Deploy.s.sol:133-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L133-L235)
- [script/DeployOracleBond.s.sol:92-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L92-L141)
- [script/DeployEpochFees.s.sol:63-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L63-L181)

### Verifying Source Code
- The repository configures OpenZeppelin remappings and optimizer settings in foundry.toml.
- For Arc testnet/mainnet, do not add etherscan entries for chain IDs 5042002/5042 until native metadata support exists; see the note in foundry.toml regarding unknown chain IDs breaking forge script verification flows.
- After deployment, use cast call to verify key parameters and roles on-chain as documented in the testnet runbook.
- Every Arc testnet contract the bytecode check reads, each proxy, the implementation behind it, the SVR token, the reader and `SigvaraValidator`, is source-verified on the Arc testnet explorer and reproduced byte for byte (immutables aside) by a build of the commit `deployments/5042002.json` names in `bytecode.reproducedAt`, or in an implementation's own `reproducedAt` where it records one (`8f5e34a` for identity and reputation, `f3e69fe` for staking and the oracle bond, which were redeployed on USDC on 12 December 2026), and all eleven match a build of the commit tagged `arc-testnet-2026-12-12`, which records that move. To check it without trusting the explorer, check out `arc-testnet-2026-12-12`, run `sh scripts/fetch-deps.sh && forge build`, then `node scripts/check-bytecode.mjs`, which finds all eleven matching. Build in an ordinary checkout: a `lib/` that is a symlink or junction changes the metadata hash. CI runs the same check after every build.
- After an upgrade, run `node scripts/record-implementations.mjs`, check the new code with `scripts/check-bytecode.mjs`, and verify it with `forge verify-contract --chain-id 5042002 --verifier blockscout` against the explorer's API. Then set the implementation's `reproducedAt` in `deployments/5042002.json` to the commit it was built from, and once that record is merged, tag the commit that records it `arc-testnet-<date>`, so that checking out the tag gives both the sources and the record. The explorer's API answers ten requests an hour from one address, and a verification takes three or four.

**Section sources**
- [foundry.toml:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L1-L21)
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [docs/deploy-testnet.md:118-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L118-L136)

### Setting Up Governance Parameters
- Initial parameters:
  - MINIMUM_STAKE: default 1,000 units of an 18-decimal token; override for non-18 decimals like USDC. On mainnet the default is refused and the figure, in USDC's 6 decimals, may not be under 5 USDC (`5000000`) or over 1,000,000 USDC.
  - CHALLENGE_PERIOD: default 7 days.
  - SCORE_CHALLENGE_WINDOW: default 6 hours.
  - UNBONDING_PERIOD: default 21 days.
  - MATURITY_RATE_PER_DAY: default 4 points/day.
  - On `main` the contracts refuse values outside these bounds in their initializers as well as their setters: challenge period 3 to 10 days, score window 1 hour to 7 days, unbonding period 1 to 90 days, maturity rate above 0 and at most 100 points a day. The mainnet scripts check the same bounds first and name the variable, except the maturity-rate floor, which the contract itself refuses.
- Oracle and Committee:
  - ORACLE_ADDRESS: wallet granted ORACLE_ROLE on Reputation, which may propose scores.
  - COMMITTEE_ADDRESS: initial SLASHING_COMMITTEE_ROLE holder.
  - GUARDIAN_ADDRESS: granted GUARDIAN_ROLE on identity, reputation and staking (and on the bond registry). It can pause new inflows for three days at a time and nothing else. Required on mainnet.
- Oracle Bond:
  - SLASHER_ADDRESS: granted SLASHER_ROLE.
  - SLASH_BENEFICIARY: destination for slashed bonds. It may not be the slasher, and on mainnet it must be the treasury timelock from `PHASE=deploy-treasury`.
  - ORACLE_BOND_AMOUNT: minimum bond in the bond token's smallest unit (default `1_000e18`, 1,000 of an 18-decimal token). On mainnet the default is refused and the figure, in USDC's 6 decimals, may not be under 1,000 USDC (`1000000000`) or over 1,000,000 USDC (`1000000000000`).
  - ORACLE_UNBONDING: unbonding cooldown (default 7 days, between 1 and 90).
- Epoch Fees:
  - EPOCH_FEE: initial per-epoch fee (default 0 disables gating).
  - EPOCH_LENGTH: seconds in one epoch, at least 1 hour (default 1 day). An agent is charged once per epoch.
  - REWARD_POOL: validator/oracle reward destination.

**Section sources**
- [script/Deploy.s.sol:70-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L70-L85)
- [script/Deploy.s.sol:137-143](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L137-L143)
- [script/DeployOracleBond.s.sol:50-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L50-L52)
- [script/DeployOracleBond.s.sol:96-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L96-L100)
- [script/DeployEpochFees.s.sol:71-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L71-L75)

### Gas Optimization During Deployment
- foundry.toml enables optimizer with 200 runs and solc version 0.8.24, and pins `evm_version = "cancun"` so a Foundry upgrade cannot change what is compiled (Arc runs Osaka, and cancun bytecode runs there).
- On Arc networks, fee estimation may require --legacy flag for forge script runs.
- Avoid unnecessary state changes in deployment scripts; rely on deterministic initialization and minimal role grants.
- On mainnet no script deploys a token: staking takes Arc's USDC from `STAKE_TOKEN_ADDRESS`, and the oracle bond takes the same USDC from `BOND_TOKEN_ADDRESS`.

**Section sources**
- [foundry.toml:10-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L10-L12)
- [foundry.toml:29-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L29-L33)
- [script/Deploy.s.sol:351-363](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L351-L363)

### Transaction Monitoring
- Use cast balance to confirm deployer funding.
- Record the deploy block number for oracle FROM_BLOCK configuration. `Deploy.s.sol` writes the block it started at to the artifact as `deployBlock`, and `check-role-holders.mjs` replays from it.
- Monitor contract creation transactions and role grant events via block explorers or RPC queries.
- Post-upgrade, verify the ERC1967 implementation slot changed and that dependency checks passed.

**Section sources**
- [docs/deploy-testnet.md:49-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L49-L58)
- [docs/deploy-testnet.md:111-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L111-L116)
- [script/Upgrade.s.sol:91-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L91-L108)

### Rollback Procedures
- There is no automatic rollback; upgrades replace the implementation address. If an upgrade breaks functionality:
  - Do not proceed with further upgrades until resolved.
  - If SplitAuthority has been completed, propose a revert through the TimelockController with appropriate delay.
  - If SplitAuthority is not complete, the deployer still holds UPGRADER_ROLE and can revert to a known-good implementation, but this should be avoided on mainnet.
- Always validate storage layout compatibility before upgrading; the repository emphasizes slot-pinning tests and fork rehearsals.

**Section sources**
- [script/Upgrade.s.sol:57-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L57-L59)
- [script/SplitAuthority.s.sol:580-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L580-L647)

## Dependency Analysis
The deployment scripts establish explicit dependencies:
- Staking depends on Identity and Reputation being wired.
- Reputation depends on Identity for operatorChangedAt and identity binding.
- Epoch Fees depends on Identity and SVR token.
- Oracle Bond depends on its bond token (Arc's USDC on mainnet, otherwise the SVR token unless `BOND_TOKEN_ADDRESS` names another) and governance roles.

```mermaid
graph LR
ST["SigvaraStaking"] --> ID["SigvaraIdentity"]
ST --> RP["SigvaraReputation"]
RP --> ID
EF["SigvaraEpochFees"] --> ID
EF --> SVR["SVR Token"]
OB["SigvaraOracleBond"] --> BondToken["Bond token (USDC on Arc mainnet)"]
```

**Diagram sources**
- [script/Deploy.s.sol:173-202](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L173-L202)
- [script/DeployEpochFees.s.sol:82-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L82-L181)
- [script/DeployOracleBond.s.sol:110-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L110-L141)

**Section sources**
- [script/Deploy.s.sol:173-202](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L173-L202)
- [script/DeployEpochFees.s.sol:82-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L82-L181)
- [script/DeployOracleBond.s.sol:110-141](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L110-L141)

## Performance Considerations
- Optimizer enabled with 200 runs reduces bytecode size and runtime costs.
- Use --legacy with forge script on Arc networks if fee estimation fails.
- Minimize role grants and initialization calls; batch operations where possible.
- Avoid deploying redundant tokens; on mainnet staking holds Arc's USDC (`STAKE_TOKEN_ADDRESS`) and so does the oracle bond (`BOND_TOKEN_ADDRESS`).
- Monitor gas usage during simulation and broadcast; adjust MINIMUM_STAKE appropriately for non-18 decimal tokens.
## Troubleshooting Guide
Common issues and resolutions:
- Role separation warnings:
  - If oracle or committee equals the deployer, the script warns on testnet and refuses on mainnet. Separate these roles before deploying.
  - `DeployOracleBond.s.sol` refuses one address as both slasher and beneficiary on every chain. Both default to the deployer, so a deploy that states neither stops before anything is sent.
  - On mainnet a missing `GUARDIAN_ADDRESS`, or one equal to the deployer, the oracle, the committee or the slasher, is refused.
- Fee estimation failures:
  - Add --legacy to forge script commands on Arc networks.
- Missing deployment artifact:
  - Ensure you ran with --broadcast; dry runs do not write deployments/{chainId}.json.
- Artifact names a contract that does not exist:
  - The file is written when forge runs the script locally, before the transactions confirm, so a failed or interrupted broadcast can leave it naming contracts that were never deployed, and `--resume` rewrites it with addresses that do not exist. Start again instead, and run `node scripts/record-implementations.mjs`, which fails on an address that is not a proxy.
- Proxy upgrade dependency errors:
  - Upgrade Identity before Reputation or Staking if they depend on newly added functions.
- Safe/Timelock migration failures:
  - Verify Safe code exists and is reachable; ensure the timelock is the one phase 2 builds and creates from the deployer (a delay of at least 48 hours, the Safe as proposer and canceller, open execution, no admin but itself); execute safe-calldata from the Safe itself.
  - `renounce` stops with the name of what is missing, for example `DeployerStillAdmin` when the Safe has not removed the deployer's admin role. On a proxy initialised by the older code, which the Arc testnet ones are, `UPGRADER_ROLE` and the slasher, committee and staking-core roles stay the admin's to grant, and `renounce` refuses. It refuses a weak timelock or Safe the same way, by name: `TimelockDelayTooShort`, `TimelockDelayTooLong` (a delay over 7 days, which after the renounce could only be shortened by waiting it out), `TimelockCannotBeProposedTo`, `TimelockCannotBeCancelledBy`, `TimelockExecutionNotOpen`, `TimelockHasOutsideAdmin`, `TimelockHasNoCode`, `TimelockCodeNotRecognized`, `TimelockNotCreatedByDeployer`, `DeployerCanActAlone`, `SafeThresholdTooLow`, `SafeIsADelegatedAccount`, `SafeNotRecognized`, `SafeCreationNotShown`, `SafeFactoryNotRecognized`, `SafeNotCreatedAsShown`, `SafeSetupDelegatedTo`, `SafeSetupRanOtherCode`, `SafeHasModules`, `SafeModulesUnreadable`, `DeployerIsAModule`, `SafeHasGuard`, `SafeNotL2FromCreation`, `SafeImplementationChangedSinceCreation` and `SafeFallbackHandlerNotRecognized`. A proxy with a reinitializer still open stops it too, as `ReinitializerStillOpen`. Without a fresh passing report from `scripts/check-before-renounce.mjs` it stops with `ReconciliationRefused`, which says why.
- Frontend mismatch:
  - Update frontend constants and docs after deployment; verify asset cache busting and CDN cache clearing.

**Section sources**
- [script/Deploy.s.sol:237-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L237-L255)
- [foundry.toml:29-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L29-L33)
- [script/Deploy.s.sol:404-433](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L404-L433)
- [script/Upgrade.s.sol:127-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L162)
- [script/SplitAuthority.s.sol:691-758](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L691-L758)
- [docs/deploy-testnet.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md)

## Conclusion
The Sigvara deployment strategy centers on deterministic Foundry scripts, UUPS proxies, and careful role management. Testnet deployment follows a clear simulation-to-broadcast workflow with verification and oracle integration. Mainnet requires strict role separation and governance through Safe and TimelockController. Upgrades are guarded by dependency checks and ERC1967 slot verification, while SplitAuthority ensures irreversible authority transfer only after on-chain proof of Safe and Timelock readiness. Following the documented best practices, environment configurations, and troubleshooting steps will help ensure reliable and secure deployments across environments.
## Appendices

### Environment Variables Reference
- DEPLOYER_PRIVATE_KEY: Required for broadcast operations.
- STAKE_TOKEN_ADDRESS: The ERC-20 `SigvaraStaking` holds, recorded as `stakeToken` in the artifact. Required on mainnet, where it must be Arc's USDC (`0x3600000000000000000000000000000000000000`, 6 decimals). Elsewhere, when unset, staking holds the SVR token.
- BOND_TOKEN_ADDRESS: The ERC-20 `SigvaraOracleBond` holds. Required on mainnet, where it must be Arc's USDC (`0x3600000000000000000000000000000000000000`, 6 decimals). Elsewhere, when unset, the bond registry holds the SVR token from `SVR_ADDRESS`.
- SVR_ADDRESS: An existing SVR token, recorded as `svrToken` in the artifact. `Deploy.s.sol` does not read it on mainnet; elsewhere, when it and `STAKE_TOKEN_ADDRESS` are both unset, it deploys the testnet token. `DeployOracleBond.s.sol` does not read it on mainnet either, and elsewhere requires it when `BOND_TOKEN_ADDRESS` is unset. `DeployEpochFees.s.sol` always requires it.
- ORACLE_ADDRESS: Wallet granted ORACLE_ROLE on Reputation and Epoch Fees.
- COMMITTEE_ADDRESS: Initial SLASHING_COMMITTEE_ROLE holder.
- GUARDIAN_ADDRESS: Key granted GUARDIAN_ROLE, which pauses new inflows for three days at a time. Required on mainnet.
- MINIMUM_STAKE: Minimum stake in the stake token's smallest unit; override the 18-decimal default for other tokens. On mainnet it is in USDC's 6 decimals, from 5 USDC (`5000000`) to 1,000,000 USDC.
- CHALLENGE_PERIOD: Slash challenge window in seconds.
- SCORE_CHALLENGE_WINDOW: Reputation score challenge window in seconds.
- UNBONDING_PERIOD: Unbonding cooldown in seconds.
- MATURITY_RATE_PER_DAY: Points released per day for reputation maturity.
- SLASHER_ADDRESS: Granted SLASHER_ROLE on Oracle Bond.
- SLASH_BENEFICIARY: Destination for slashed bonds; on mainnet, the treasury timelock.
- ORACLE_BOND_AMOUNT: Minimum bond in the bond token's smallest unit; override the 18-decimal default for other tokens. On mainnet it is in USDC's 6 decimals, from 1,000 USDC (`1000000000`) to 1,000,000 USDC.
- ORACLE_UNBONDING: Oracle unbonding cooldown.
- EPOCH_FEE: Initial per-epoch fee (0 disables gating).
- REWARD_POOL: Reward destination for validators/oracles.
- EPOCH_LENGTH: Seconds in one epoch for Epoch Fees, at least one hour (default one day).
- OPERATOR_BOND: Oracle Bond proxy for Epoch Fees (default: `oracleBond` in the artifact).
- IDENTITY_ADDRESS: Required for Epoch Fees deployment, and for the reader.
- REPUTATION_ADDRESS, STAKING_ADDRESS: Required for the reader deployment.
- SMOKE_AGENT: Optional registered agent the reader deployment reads back, to prove every registry call works.
- TARGET: Which proxy `Upgrade.s.sol` upgrades: identity, reputation, staking, oracleBond or epochFees.
- PROXY: Override proxy address for upgrades.
- INIT_CALLDATA: Optional abi-encoded initializer call for upgrades.
- PHASE: Which `SplitAuthority.s.sol` phase to run (plan by default).
- SAFE: Safe address for SplitAuthority migration.
- TIMELOCK: TimelockController address for SplitAuthority migration.
- TIMELOCK_MIN_DELAY: Minimum delay for TimelockController (default 48 hours, which is also the least `renounce` accepts; it accepts at most 7 days).
- CONFIRM: Must be yes-drop-the-deployer for renounce phase.
- SAFE_FACTORY: The Safe proxy factory that created SAFE, the `to` of its creation transaction. The renounce phase needs it.
- SAFE_CREATION_CALL: That transaction's input, a `createProxyWithNonce` or `createChainSpecificProxyWithNonce` call. The renounce phase works out the address it creates and refuses a SAFE that is not that address. (`CONFIRM_UNINSPECTABLE_SAFE` is gone: a multisig that is not Safe's code is refused.)

**Section sources**
- [script/Deploy.s.sol:37-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L37-L68)
- [script/DeployOracleBond.s.sol:22-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L22-L45)
- [script/DeployEpochFees.s.sol:27-52](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol#L27-L52)
- [script/Upgrade.s.sol:27-55](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L27-L55)
- [script/SplitAuthority.s.sol:123-137](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L123-L137)
