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
- [TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)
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
This document explains Sigvara’s governance and upgrade model. The system starts with an EOA deployer holding administrative control, then migrates to a Safe multisig for day-to-day administration and an OpenZeppelin TimelockController for upgrades. Contracts use UUPS proxies so implementations can be upgraded without changing proxy addresses. The timelock enforces a public notice period before any code change executes. The roles that move funds or change an agent's standing, and the calls that decide who counts as bonded and where slashed funds go, wait for it too. The Safe controls the oracle and guardian grants, revocations, parameter changes within fixed bounds, and the ruling on and veto of slashes.

The migration is phased and defensive: the deployer never renounces authority until the Safe and timelock are proven to work on-chain. After migration, the deployer cannot upgrade or grant admin roles; only the Safe can propose through the timelock, and anyone can execute after the delay has elapsed.

This page describes the contracts and scripts on `main`. The handover is rehearsed on a fork of the Arc testnet and has not been run on a live deployment. Arc testnet runs this code: identity and reputation since their upgrades to `8f5e34a` of 7 December 2026, and staking and the oracle bond since 12 December, when they were redeployed on USDC from `f3e69fe`. Identity and reputation were initialised by the September code, so there the admin also grants the committee and staking-core roles and can grant itself `UPGRADER_ROLE`. The new staking and bond contracts have the current role administrators, but the deployer's key holds `UPGRADER_ROLE` there, not a timelock.

## Project Structure
The governance and upgrade logic lives primarily in two Forge scripts and four core contracts:

- `script/SplitAuthority.s.sol`: Phased migration from deployer EOA to Safe + TimelockController.
- `script/Upgrade.s.sol`: Safe, auditable UUPS upgrade script that deploys new implementations and verifies slot movement.
- `src/SigvaraIdentity.sol`, `src/SigvaraStaking.sol`, plus related contracts: UUPS-upgradeable contracts gated by `UPGRADER_ROLE`.
- `src/TimelockedGrants.sol` and `src/InflowGuard.sol`: shared bases that make grants of the fund-moving roles wait for the timelock, while the admin can still revoke at once, and that give a guardian a bounded pause on new inflows.
- `test/SplitAuthorityFork.t.sol` and `test/Upgrade.t.sol`: Fork and unit tests validating migration and upgrade behavior. `test/SplitAuthority.t.sol` runs every phase offline against fresh registries and a stand-in Safe.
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
- [SplitAuthority.s.sol:8-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L8-L24)
- [SplitAuthority.s.sol:389-432](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L389-L432)
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [SigvaraIdentity.sol:32-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L42)
- [SigvaraStaking.sol:46-65](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L46-L65)

**Section sources**
- [SplitAuthority.s.sol:8-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L8-L142)
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [5042002.json:1-227](https://github.com/RunTimeAdmin/Sigvara/blob/main/deployments/5042002.json#L1-L228)

## Core Components
- **SplitAuthority**: A five-phase Forge script that moves `DEFAULT_ADMIN_ROLE` to a Safe and `UPGRADER_ROLE` to a TimelockController across all target contracts (identity, reputation, staking and oracleBond, which are required, and epochFees, which is optional and skipped when it is absent from the artifact). It reads deployment artifacts, validates Safe configuration, generates Safe calldata, and performs irreversible renunciation only when checks pass.
- **Upgrade**: A Forge script that deploys a fresh implementation for a given target, calls `upgradeToAndCall` on the UUPS proxy, and verifies that the ERC-1967 implementation slot changed. It also checks dependency ordering between contracts, and refuses a proxy that does not answer a getter only the target has (`ProxyIsNotTheTarget`).
- **UUPS Proxies**: All registry contracts inherit UUPS upgradeability and gate `_authorizeUpgrade` on `UPGRADER_ROLE`.
- **TimelockController**: Deployed with the Safe as proposer and open executors; it enforces a minimum delay (default 48 hours). Phases 3 and 5 refuse an address whose code is not this contract (the metadata solc appends is ignored) or that the deployer did not create, because a constructor can set state that the code does not show. `PHASE=renounce` then reads the timelock it is given and refuses a delay under 48 hours, a Safe that cannot propose or cancel, execution that is not open to everyone, and an admin role held by the Safe or the deployer.
- **Safe Multisig**: Holds `DEFAULT_ADMIN_ROLE` and proposes upgrades through the timelock. `PHASE=renounce` refuses a Safe with a threshold under 2, and believes the Safe's owners and threshold only from a Safe proxy running code Safe published (1.3.0, 1.4.1 or 1.5.0, matched by code hash) that Safe's own factory created with a plain setup, with no module enabled and no guard. Any other multisig is refused. Phases 2 to 5 refuse a Safe that is an account which has delegated to a contract (EIP-7702), because its own key can still act alone.

Key responsibilities:
- Role management: Admin vs upgrader separation. `UPGRADER_ROLE` administers itself, and the roles that move funds or change an agent's standing are administered by it, so the admin cannot grant them.
- Proposal workflow: Safe proposes, timelock delays, anyone executes.
- Upgrade safety: UUPS, role gating, dependency checks, storage layout discipline.
- Backward compatibility: Appended storage fields and slot-pinning tests.

**Section sources**
- [SplitAuthority.s.sol:8-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L8-L142)
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [SigvaraIdentity.sol:32-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L42)
- [SigvaraStaking.sol:46-65](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L46-L65)

## Architecture Overview
The governance architecture separates immediate administration from code changes:

- **Admin path**: The Safe holds `DEFAULT_ADMIN_ROLE`. It can grant `ORACLE_ROLE` and `GUARDIAN_ROLE`, revoke any role except `UPGRADER_ROLE`, set parameters within their floors and ceilings, rule on a disputed slash and veto a pending or disputed one. These actions do not require a timelock. It cannot grant `UPGRADER_ROLE` or the slasher, slashing committee and staking-core roles, and it cannot call `setStakeView` on identity, `setOperatorBond` on reputation or `setSlashBeneficiary` on the bond registry: those need `UPGRADER_ROLE`.
- **Upgrade path**: Only holders of `UPGRADER_ROLE` can call `upgradeToAndCall`. After migration, this role belongs to the TimelockController. The Safe schedules an upgrade, waits for the delay, and anyone can execute it. The grants and wiring calls listed above take the same path.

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
Proxy->>Impl : Point at the new implementation
Proxy-->>Dev : Upgrade complete
```

**Diagram sources**
- [SplitAuthority.s.sol:389-432](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L389-L432)
- [SplitAuthority.s.sol:580-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L580-L647)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [SplitAuthorityFork.t.sol:255-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L255-L287)

A reinitializer cannot ride along with a timelocked upgrade. Reinitializers are gated on `DEFAULT_ADMIN_ROLE`, `msg.sender` inside `upgradeToAndCall` is still the timelock, and the timelock is not the admin. The upgrade lands with empty data and the Safe calls the reinitializer in a second transaction, so a new reinitializer needs an unset state that fails closed.

## Detailed Component Analysis

### SplitAuthority Migration Script
The migration is intentionally phased to avoid bricking proxies:

1. **Plan**: Read-only report of current role holders, environment validation, and whether each contract's `UPGRADER_ROLE` is self-administered and its fund-moving roles are timelocked. The four launch registries (`identity`, `reputation`, `staking`, `oracleBond`) must be in the artifact in every phase that reads them (plan, grant, safe-calldata and renounce; deploy-timelock only creates the timelock): the script stops with `MissingTarget` at one that is missing, zero or without code, because a skipped proxy would keep the deployer's rights while the last phase still printed "done". `epochFees` is optional.
2. **Deploy Timelock**: Create a TimelockController with Safe as proposer and open executors.
3. **Grant Admin**: Additive step in which the deployer grants `DEFAULT_ADMIN_ROLE` to the Safe and `UPGRADER_ROLE` to the timelock on each target contract (`PHASE=grant`; `grant-admin` is the old name).
4. **Safe Calldata**: Generate the exact call the Safe must make on each target: revoke the deployer's `DEFAULT_ADMIN_ROLE`. It can only land if the Safe holds admin and can really execute on this chain, which is what proves the Safe works.
5. **Renounce**: Irreversible phase in which the deployer drops `UPGRADER_ROLE`, the one role it still holds, only if all checks pass.

Between phases 4 and 5, run `SAFE=.. TIMELOCK=.. COMMITTEE=.. ORACLE=.. GUARDIAN=.. SAFE_CREATION_BLOCK=.. node scripts/check-before-renounce.mjs`. Phase 5 refuses to run without the report it writes (the owner's decision of 2 November 2026: a hard gate, not a checklist step). It replays the grant history (`scripts/check-role-holders.mjs` with `BEFORE_RENOUNCE=1`) and the Safe's own log from the block it was made in, and fails on a DelegateCall to anything but Safe's MultiSendCallOnly, a module ever enabled or acting, an implementation change after creation, owners or a threshold the log does not explain, an on-chain approval still waiting, or a nonce the logged transactions do not account for. The Safe must be a SafeL2, whose log records each transaction's operation. The check also lists the timelock's queue from its log, since anyone may execute a ready operation and one scheduled before the renounce would run after it: an operation still waiting or ready fails the check unless its id is in `REVIEWED_TIMELOCK_OPERATIONS` ([timelock-operations.mjs:1-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/timelock-operations.mjs#L1-L25)). An id is the hash of its calls and salt, so an operation scheduled, cancelled and scheduled again keeps its id; the report lists its calls once, from the latest schedule ([timelock-operations.mjs:104-113](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/timelock-operations.mjs#L104-L113)). Everything is read at one finalized block, which the role replay is given with its hash, so the report describes one moment ([check-before-renounce.mjs:5-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-before-renounce.mjs#L5-L23)). The report counts for an hour, and only until the Safe or the deployer makes a transaction or a timelock operation runs ([check-before-renounce.mjs:25-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-before-renounce.mjs#L25-L33)). The script's own checks read the contracts it is shown, and AccessControl cannot list holders, so only the history shows a holder nobody expected. Once the deployer is gone the upgrader role answers only to the timelock, so an extra holder is cheap to remove before phase 5 and slow to remove after it. In this mode the deployer is expected to hold `UPGRADER_ROLE` beside the timelock. Run `scripts/check-role-holders.mjs` without `BEFORE_RENOUNCE` after phase 5, when the timelock alone should hold it.

```mermaid
flowchart TD
Start(["Start Migration"]) --> Plan["Phase 1: plan<br/>Read-only report"]
Plan --> DeployTL["Phase 2: deploy-timelock<br/>Create TimelockController"]
DeployTL --> GrantAdmin["Phase 3: grant<br/>Admin to Safe, upgrader to timelock"]
GrantAdmin --> SafeCalldata["Phase 4: safe-calldata<br/>Safe revokes the deployer's admin"]
SafeCalldata --> RenounceCheck{"All checks pass, including check-role-holders with BEFORE_RENOUNCE=1?"}
RenounceCheck --> |No| Stop["Stop. Do not renounce."]
RenounceCheck --> |Yes| Renounce["Phase 5: renounce<br/>Deployer drops UPGRADER_ROLE"]
Renounce --> End(["Migration Complete"])
```

**Diagram sources**
- [SplitAuthority.s.sol:276-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L276-L286)
- [SplitAuthority.s.sol:293-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L293-L327)
- [SplitAuthority.s.sol:406-432](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L406-L432)
- [SplitAuthority.s.sol:438-472](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L438-L472)
- [SplitAuthority.s.sol:489-522](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L489-L522)
- [SplitAuthority.s.sol:580-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L580-L647)

Key safeguards:
- Phase 3 is additive; the deployer still holds roles if something fails.
- Phase 4 requires execution from the Safe to prove it works on-chain.
- Phase 5 refuses unless:
  - `CONFIRM=yes-drop-the-deployer` is set.
  - Safe is not the deployer, cannot act alone, has a threshold of 2 or more, and is not an EIP-7702 delegated account.
  - Safe is a Safe proxy running code Safe published (1.3.0, 1.4.1 or 1.5.0), which Safe's own factory created from the call given in `SAFE_FACTORY` and `SAFE_CREATION_CALL`, whose setup delegated to nothing but Safe's SafeToL2Setup, and which has no module (the deployer included) and no guard.
  - Timelock is the `TimelockController` that phase 2 creates from the deployer (also checked in phase 3), with a delay of at least 48 hours, the Safe as proposer and canceller, open execution and no admin but itself.
  - Every target has granted admin to Safe and upgrader to timelock.
  - The Safe has already removed the deployer's admin on every target, which is the evidence that it can execute there.
  - On every target `UPGRADER_ROLE` administers itself, and the admin cannot grant the slasher, slashing committee or staking-core role. A registry initialized by older code fails these two checks.
  - A passing report from `scripts/check-before-renounce.mjs` exists for this chain, Safe, timelock, deployer and deployment artifact, is under an hour old, neither the Safe nor the deployer has made a transaction since, the deployer has no code (an EIP-7702 delegation could act without moving its nonce), no timelock operation the report recorded has run or been cancelled since, and every pending one is in `REVIEWED_TIMELOCK_OPERATIONS`, which must be the list the report was made with ([SplitAuthority.s.sol:841-919](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L841-L919)).

**Section sources**
- [SplitAuthority.s.sol:8-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L8-L142)
- [SplitAuthority.s.sol:276-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L276-L286)
- [SplitAuthority.s.sol:389-432](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L389-L432)
- [SplitAuthority.s.sol:438-472](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L438-L472)
- [SplitAuthority.s.sol:489-522](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L489-L522)
- [SplitAuthority.s.sol:580-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L580-L647)

### Upgrade Script and UUPS Pattern
The upgrade script performs a controlled, verifiable upgrade:

- Reads the proxy address from the deployment artifact or an override.
- Deploys a fresh implementation.
- Calls `upgradeToAndCall` with optional initialization data.
- Verifies the ERC-1967 implementation slot changed.
- Checks dependencies to prevent upgrading one contract while another remains behind.
- Refuses a proxy that does not answer a getter only the target has, since an implementation of one kind installs cleanly on a proxy of another and would brick it.
- Broadcasts with the key it is given and cannot act as the timelock. After the handover, deploy the implementation from any funded key, have the Safe schedule `upgradeToAndCall` on the timelock, and let anyone execute it once the delay has run.
- After an upgrade on Arc testnet, record the implementation (`scripts/record-implementations.mjs`), check that the new code is a build of this repository (`scripts/check-bytecode.mjs`), verify it on the Arc explorer, and tag the commit that records it (`docs/arc.md`, "Verifying the deployed code").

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
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [Upgrade.s.sol:127-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L162)
- [Upgrade.s.sol:192-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L192-L200)
- [Upgrade.s.sol:211-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L211-L223)

Dependency checks:
- Reputation depends on Identity having `operatorChangedAt` and `standingOf`.
- Staking depends on Identity having `stakeView` and `standingOf`.
- If a registry is not wired yet, checks are skipped.

**Section sources**
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [Upgrade.s.sol:127-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L162)
- [Upgrade.s.sol:192-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L192-L223)

### Contract-Level Upgrade Authorization
Each registry implements UUPS upgrade authorization gated by `UPGRADER_ROLE`:

- `SigvaraIdentity._authorizeUpgrade` restricts upgrades to `UPGRADER_ROLE`.
- `SigvaraStaking` exposes `UPGRADER_ROLE` and uses UUPS upgradeability.
- Other contracts follow the same pattern.
- Each registry's `initialize` makes `UPGRADER_ROLE` its own role admin. Otherwise the admin Safe could grant itself the role and upgrade in the next transaction, which would make the timelock a delay on the honest path and nothing on a compromised admin.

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
- [SigvaraIdentity.sol:32-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L42)
- [SigvaraIdentity.sol:672-673](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L672-L673)
- [SigvaraStaking.sol:46-65](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L46-L65)

**Section sources**
- [SigvaraIdentity.sol:32-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L32-L42)
- [SigvaraIdentity.sol:672-673](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L672-L673)
- [SigvaraStaking.sol:46-65](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L46-L65)

### Role Administration and Emergency Powers
After the handover the powers divide as follows. The Safe's powers are not delayed, so its owners and threshold matter as much as the timelock does.

| Power | Holder | Delay |
|---|---|---|
| UUPS upgrades, grants of `UPGRADER_ROLE`, the slasher role (bond registry), the slashing committee role (staking, reputation) and the staking-core role (identity, reputation), and the calls `setStakeView` (identity), `setOperatorBond` (reputation), `setRewardPool` and `setOperatorBond` (epoch fees, not deployed) and `setSlashBeneficiary` (bond registry) | `UPGRADER_ROLE`, held by the timelock | 48 hours by default |
| Grants of `ORACLE_ROLE` and `GUARDIAN_ROLE`, revoking any role except `UPGRADER_ROLE`, parameter changes, `resolveDispute`, `vetoSlash` | `DEFAULT_ADMIN_ROLE`, held by the Safe | None |
| `pauseInflows` | `GUARDIAN_ROLE`, a separate and lighter key | None, and it ends by itself after 3 days |

- `TimelockedGrants` is the other direction. A role's admin would normally be the only party able to revoke it, so a compromised slasher would have to be removed through the same 48 hours it needs to do its damage. The base contract lets `DEFAULT_ADMIN_ROLE` revoke at once any role that `UPGRADER_ROLE` administers, except `UPGRADER_ROLE` itself.
- The parameters the admin sets have floors and ceilings in the contracts, so a typo or a compromised key cannot move one outside them: the slash challenge period (3 to 10 days, so a dispute filed on a slash's first day can still be upheld), the unbonding periods (1 to 90 days), the reputation challenge window (1 hour to 7 days) and the maturity rate (above 0, at most 100 points a day). The minimum stake and the bond amount only have to be above zero. On `main` staking's two setters also keep its unbonding period longer than its challenge period (`PeriodTooShort`, `PeriodTooLong`), which the Arc testnet staking proxy has enforced since its upgrade of 24 November 2026 ([SigvaraStaking.sol:857-876](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L857-L876)).
- `InflowGuard` lets the guardian close only the ways something new enters: `registerAgent`, `depositStake`, `proposeReputation` and `proposeIfEmpty`, and `depositBond`. It never covers withdrawals and claims, unbonding, disputes, rulings, slash execution, finalizing or rejecting a score already proposed, operator transfers, or any admin call. A pause lasts 3 days, longer than the 48 hour upgrade delay, so it can bridge an emergency upgrade. The next one cannot begin until a day after the last would have ended, counted from its start even if it was lifted early. The guardian or the admin lifts a pause early, and the admin revokes a guardian at once.
- A change of stake view, reputation's operator registry or slash beneficiary therefore takes 48 hours of notice, so a redeployed staking contract is a scheduled operation. Resolve every Pending or Disputed slash proposal before repointing the stake view or revoking `STAKING_CORE_ROLE` from staking: every drop and every executed slash calls back into the identity registry with that role and reverts without it, and on `main` a drop reinstates its agent only if the stake view says it is bonded ([SigvaraIdentity.sol:533-537](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L533-L537)). (`SigvaraEpochFees`, which is not deployed, lets the admin set its own operator registry at once.) Taking a role away is immediate.
- The treasury, where slashed bonds go, is a second timelock of the same kind: the Safe proposes and cancels, anyone executes, it administers itself, and its delay is 48 hours ([0005-governance-and-emergency-powers.md:192-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md#L192-L206)). `PHASE=deploy-treasury` builds it ([SplitAuthority.s.sol:90-94](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L90-L94)), and on mainnet `script/DeployOracleBond.s.sol` refuses a slash beneficiary that is a plain account, does not answer as a timelock, waits under 48 hours, or that the deployer can propose to or administer ([DeployOracleBond.s.sol:214-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployOracleBond.s.sol#L214-L238)). `check_treasury` and `check_treasury_queue` read it after the deploy ([check-mainnet.sh:232-252](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-mainnet.sh#L232-L252), [check-mainnet.sh:332-339](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-mainnet.sh#L332-L339)). Given `LOCK`, `check_treasury` also fails unless the SVR lock's owner is the treasury: from 9 May 2027 the lock pays what it holds to its owner, and its ownership moves in one step ([check-mainnet.sh:248-250](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-mainnet.sh#L248-L250)). A payment from it is scheduled by the Safe and executes two days later at the earliest, and the funds sit in the timelock, so the Safe's owners cannot move them directly. It was rehearsed on Arc testnet from 8 November 2026 ([treasury-rehearsal.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/treasury-rehearsal.md)). On Arc mainnet the treasury is [`0xBc6acE041434368dBD20a092425F6008bCFe50d4`](https://explorer.arc.io/address/0xBc6acE041434368dBD20a092425F6008bCFe50d4), driven by the 2-of-3 admin Safe [`0x6ba985D721925357DBf0Fa1E45037CFC3C245983`](https://explorer.arc.io/address/0x6ba985D721925357DBf0Fa1E45037CFC3C245983), since 9 November 2026.

**Section sources**
- [TimelockedGrants.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/TimelockedGrants.sol)
- [InflowGuard.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/InflowGuard.sol)
- [0005-governance-and-emergency-powers.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0005-governance-and-emergency-powers.md)

### Storage Layout and Backward Compatibility
Contracts append new storage fields at the end to preserve live state across upgrades:

- Comments explicitly mark appended mappings and structs.
- Tests assert that stake, scores, and other state survive upgrades.
- Slot-pinning tests ensure mappings remain where they were.

Examples:
- Identity appends `slashSuspended`, `stakeView`, transfer tracking, and operator index.
- Staking appends `unbondingPeriod` and dispute-related fields, then `claimable` and `lastDroppedAt`.
- Reputation appends `proposer` and `finalizableAt` to the pending score, and the bond registry appends its two signer mappings and then `unbondingClaimableAt` (slot 8), the time an operator that has started to leave may withdraw.
- `InflowGuard` keeps its state in an ERC-7201 namespaced slot, so adding the pause to a live proxy shifts no existing variable.

**Section sources**
- [SigvaraIdentity.sol:81-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L81-L125)
- [SigvaraStaking.sol:71-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L71-L99)
- [SigvaraStaking.sol:127-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L127-L135)
- [Upgrade.t.sol:100-118](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol#L100-L118)
- [Upgrade.t.sol:169-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol#L169-L183)

### Fork Test Validation
The fork test rehearses the migration against a live-like chain:

- Confirms the deployer loses upgrade and admin powers.
- Confirms the Safe can still administer roles.
- Pins that on the testnet proxies it reads, which were deployed before `UPGRADER_ROLE` administered itself, the Safe can still give itself upgrade rights and skip the timelock.
- Confirms upgrades require the timelock delay.
- Confirms other roles remain untouched.
- Builds Safes through Arc's own 1.3.0, 1.4.1 and 1.5.0 factories and checks that phase 5 recognizes each, and that it refuses a real Safe with a module enabled, one whose creation it cannot show, and one whose setup ran other code.
- Confirms a slash in flight across the migration still settles. The test registers and bonds an agent of its own, with SVR from the testnet token's faucet, files a slash on it as the committee, runs the migration while the slash is in its challenge window, and settles it once the window has closed: 25% to the victim, the rest burned, the identity `Slashed` and the score zero. The test names the SVR staking and bond contracts, retired on 12 December 2026, and relies on roles the move revoked there, such as the old staking contract's role on identity, which its own bond needs to activate the agent. So it rolls the fork back to block 76,939,445, the last before the move, as the slash drill's fork tests do ([SplitAuthorityFork.t.sol:102-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L102-L105), [SplitAuthorityFork.t.sol:155](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L155)).

**Section sources**
- [SplitAuthorityFork.t.sol:67-92](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L67-L92)
- [SplitAuthorityFork.t.sol:196-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L196-L218)
- [SplitAuthorityFork.t.sol:227-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L227-L238)
- [SplitAuthorityFork.t.sol:255-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L255-L287)
- [SplitAuthorityFork.t.sol:291-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L291-L307)
- [SplitAuthorityFork.t.sol:316-553](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L316-L553)
- [SplitAuthorityFork.t.sol:559-577](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L559-L577)

## Dependency Analysis
The upgrade process must respect inter-contract dependencies:

- Identity is foundational; it provides DID registration and status.
- Reputation depends on Identity’s `operatorChangedAt` and `standingOf`; `Upgrade.s.sol` refuses a reputation or staking upgrade against an identity without `standingOf`.
- Staking depends on Identity’s `stakeView` and `standingOf`.
- Identity's `stakeView` points back at staking, and repointing it is a timelocked call, so replacing the staking contract is a scheduled operation.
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
- [Upgrade.s.sol:127-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L162)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraStaking.sol:15-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L15-L29)

**Section sources**
- [Upgrade.s.sol:127-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L162)
- [SigvaraIdentity.sol:18-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraIdentity.sol#L18-L20)
- [SigvaraStaking.sol:15-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraStaking.sol#L15-L29)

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
- Do not proceed to renounce until the Safe's removal of the deployer's admin has landed on every target.

**Section sources**
- [SplitAuthority.s.sol:293-327](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L293-L327)
- [SplitAuthority.s.sol:489-522](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L489-L522)
- [SplitAuthority.s.sol:580-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L580-L647)

### Renounce Refuses on a Role Check
Symptoms:
- `PHASE=renounce` reverts `DeployerStillAdmin`, `UpgraderRoleNotSelfAdministered` or `RoleNotTimelocked`.

Actions:
- `DeployerStillAdmin`: the Safe has not yet executed the revocation that `PHASE=safe-calldata` prints.
- The other two: the target was initialized by code from before the role split, as the Arc testnet proxies were, so the admin can still grant `UPGRADER_ROLE` or a fund-moving role and skip the timelock. `PHASE=plan` reports which case each contract is. Do not work around the refusal; renouncing cannot be undone.

**Section sources**
- [SplitAuthority.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol)

### Renounce Refuses the Timelock or the Safe
Symptoms:
- `PHASE=grant` or `PHASE=renounce` reverts `TimelockHasNoCode`, `TimelockCodeNotRecognized`, `TimelockNotCreatedByDeployer` or `SafeIsADelegatedAccount`, or `PHASE=renounce` reverts `TimelockDelayTooShort`, `TimelockCannotBeProposedTo`, `TimelockCannotBeCancelledBy`, `TimelockExecutionNotOpen`, `TimelockHasOutsideAdmin`, `DeployerCanActAlone`, `SafeThresholdTooLow`, `SafeNotRecognized`, `SafeCreationNotShown`, `SafeFactoryNotRecognized`, `SafeNotCreatedAsShown`, `SafeSetupDelegatedTo`, `SafeSetupRanOtherCode`, `SafeHasModules`, `SafeModulesUnreadable`, `DeployerIsAModule`, `SafeHasGuard` or `ReconciliationRefused`.

Actions:
- A timelock is built in its constructor, and afterwards only the timelock can change its own delay or roles, so a bad one is replaced and not repaired. Run `PHASE=deploy-timelock` again with the default delay, point `TIMELOCK` at the new address and run `PHASE=grant` so that it receives `UPGRADER_ROLE`. Revoke `UPGRADER_ROLE` from the old timelock on every registry while the deployer still can; `check-role-holders.mjs` with `BEFORE_RENOUNCE=1` fails on a second holder.
- `TimelockHasNoCode`: the address is a typo, or exists only on another chain. Phases 3 and 5 both refuse it.
- `TimelockCodeNotRecognized`: the code is not the `TimelockController` this repository compiles, which is what phase 2 deploys. The error prints the hash found and the one expected (`cast codehash` and `forge inspect TimelockController deployedBytecode | cast keccak`). The metadata solc appends is left out of the comparison, so line endings in a checkout do not matter. If phase 2 built the timelock, run the phase from the commit that deployed it. Otherwise use the one phase 2 builds.
- `TimelockNotCreatedByDeployer`: the code is right but the address is not one the deployer created. A constructor can set state that the code does not show, such as an operation already scheduled, so only a timelock made by `PHASE=deploy-timelock` is accepted. Deploy a new one with that phase.
- `SafeNotRecognized`: the address is not a Safe proxy running code Safe published (1.3.0, 1.4.1 or 1.5.0, with the implementation read from the proxy's storage). Any other multisig is refused, and nothing overrides it. Use a Safe.
- `SafeCreationNotShown`, `SafeFactoryNotRecognized`, `SafeNotCreatedAsShown`, `SafeSetupDelegatedTo`, `SafeSetupRanOtherCode`: the script could not confirm that Safe's own factory made this Safe with a plain setup. Pass the factory (the creation transaction's `to`) as `SAFE_FACTORY` and that transaction's input as `SAFE_CREATION_CALL`. A setup that delegated to anything but Safe's SafeToL2Setup is refused, because it could write owners or modules that no getter lists.
- `SafeHasModules`, `SafeModulesUnreadable`, `DeployerIsAModule`, `SafeHasGuard`: a module acts as the Safe without its owners, and a guard can refuse every transaction the Safe makes, the ones that schedule upgrades included. Use a Safe with neither.
- `SafeIsADelegatedAccount`: the address is an account that has delegated to a contract (EIP-7702), 23 bytes of code beginning `0xef0100`. Its own key can act alone whatever threshold the contract reports. Use a Safe.
- `DeployerCanActAlone` and `SafeThresholdTooLow`: raise the Safe's threshold to 2 or more in the Safe itself before renouncing. A Safe can change its own threshold later, so this is launch policy and not a point of no return, but the refusal stays until it is met.
- `ReconciliationRefused`: there is no passing report from `scripts/check-before-renounce.mjs` for this chain, Safe, timelock, deployer and deployment artifact, it is over an hour old, the Safe or the deployer has made a transaction since, the deployer has code, a timelock operation the report recorded has run or been cancelled since, a pending one is not in `REVIEWED_TIMELOCK_OPERATIONS`, or that list is not the one the report was made with. The message names which. Run the script again and renounce within the hour; a failing run removes any older report.
- Do not work around a refusal; renouncing cannot be undone.

**Section sources**
- [SplitAuthority.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol)

### Upgrade Reverts Due to Dependencies
Symptoms:
- Upgrading reputation or staking reverts because Identity is behind.
- Live chains break after partial upgrades.

Actions:
- Upgrade Identity first.
- Use the upgrade script’s built-in dependency checks.
- Verify the target contracts expose required functions before broadcasting.

**Section sources**
- [Upgrade.s.sol:127-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L162)
- [Upgrade.t.sol:449-514](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/Upgrade.t.sol#L449-L514)

### Upgrade Does Not Change Implementation
Symptoms:
- Script logs old and new implementation are identical.
- Proxy slot unchanged.

Actions:
- Confirm `DEPLOYER_PRIVATE_KEY` holds `UPGRADER_ROLE`.
- Ensure the script actually called `upgradeToAndCall`.
- Check that the implementation was deployed and differs from the old one.

**Section sources**
- [Upgrade.s.sol:91-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L91-L108)
- [Upgrade.s.sol:221-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L221-L223)

### Emergency Scenarios
- If the Safe is misconfigured, do not renounce. Keep the deployer roles and fix the Safe.
- If the timelock delay is too short or too long, adjust through governance proposals once migrated.
- If an upgrade breaks functionality, rely on the fact that proxy addresses do not change; roll back by scheduling a previous implementation through the timelock.
- For a live bug while a fix is built, the guardian pauses new registrations, stake deposits, score proposals and bond deposits for three days, which outlasts the 48 hour upgrade delay. Exits, claims, disputes, rulings and slash execution keep working.
- To remove a compromised slasher, committee member or staking core, the admin revokes the role at once. Granting a replacement takes the timelock's delay on a registry initialized by the current code.

**Section sources**
- [SplitAuthority.s.sol:580-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L580-L647)
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)

## Conclusion
Sigvara’s governance model separates administration from code changes. The Safe manages the oracle and guardian roles, parameters within fixed bounds, and the ruling on and veto of slashes, while the TimelockController enforces a public delay for upgrades and for the grants and wiring that can move funds. The phased migration ensures the deployer never loses control prematurely, and the upgrade script provides auditable, dependency-aware upgrades. Storage layout discipline and tests protect live state across versions. For mainnet operations, treat the timelock as the single most important security boundary: proposals should be reviewed publicly, executed only after the delay, and recorded in the deployment artifact.
## Appendices

### Step-by-Step Upgrade Guide
1. Prepare the new implementation locally.
2. Set `TARGET` to the contract being upgraded.
3. Simulate the upgrade without broadcasting.
4. Review dependency checks and ensure dependent contracts are current.
5. Before the handover, broadcast with the deployer key. After it, deploy the implementation from any funded key, have the Safe schedule `upgradeToAndCall` on the timelock, and let anyone execute it once the delay has run. If the new code has a reinitializer, the Safe calls it in a second transaction.
6. Record the new implementation using the repository’s recording script.
7. Verify the implementation slot changed and state is preserved.

**Section sources**
- [Upgrade.s.sol:23-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L23-L59)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [Upgrade.s.sol:127-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L127-L162)
- [Upgrade.s.sol:192-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L192-L223)

### Best Practices for Governance Participation
- Treat timelock proposals as public commitments; review them before execution.
- Prefer multi-signature Safe governance with threshold greater than one.
- Keep the timelock delay meaningful and consistent across chains.
- Validate that all dependent contracts are upgraded in order.
- Record implementation addresses and histories in the deployment artifact.

**Section sources**
- [SplitAuthority.s.sol:389-432](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol#L389-L432)
- [SplitAuthorityFork.t.sol:255-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SplitAuthorityFork.t.sol#L255-L287)
- [5042002.json:34-226](https://github.com/RunTimeAdmin/Sigvara/blob/main/deployments/5042002.json#L34-L226)
