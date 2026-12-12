# Deployment & Operations

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [deploy-testnet.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md)
- [oracle README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
- [docker-compose.oracle.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml)
- [docker-compose.checker.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.checker.yml)
- [docker-compose.watcher.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.watcher.yml)
- [docker-compose.keeper.vps.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.keeper.vps.yml)
- [keeper.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js)
- [check-live.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs)
- [Deploy.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol)
- [Upgrade.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol)
- [SplitAuthority.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/SplitAuthority.s.sol)
- [docker-compose.mainnet.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.mainnet.yml)
- [check-mainnet.sh](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-mainnet.sh)
- [check-role-holders.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-role-holders.mjs)
- [record-implementations.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/record-implementations.mjs)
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
This document is the production deployment and operations guide for Sigvara’s protocol and Oracle service. It covers:
- Testnet versus mainnet deployment strategies, including proxy upgrade procedures and post-upgrade verification.
- Production Oracle deployment using Docker Compose, environment configuration, reverse-proxy exposure, and scaling considerations.
- Monitoring and alerting through health checks, Prometheus metrics, divergence detection, and incident response.
- Maintenance tasks such as contract upgrades, parameter tuning, and emergency procedures.
- Security hardening, backup strategy, disaster recovery, governance processes, and upgrade safety mechanisms.

The repository currently documents a live Arc testnet deployment and an explicit mainnet readiness review; mainnet registries are not yet deployed. The testnet runs the contracts as of `8f5e34a`, staking and the oracle bond as of `f3e69fe`: all four proxies were upgraded in place on 26 October 2026, the staking proxy again on 28 October and 2 November, the oracle bond proxy on 2 and 3 November, the reputation proxy on 4 November, the reputation and oracle bond proxies on 5 and 10 November, the reputation proxy on 15 November, the identity and reputation proxies on 16 November (blocks 72491463 and 72491520), the staking proxy on 24 November, once the slash drill had ended (block 73808194, tag `arc-testnet-2026-11-24`), and the identity and reputation proxies again on 7 December (blocks 76105616 and 76105684, tag `arc-testnet-2026-12-07`), and on 12 December staking and the oracle bond were redeployed on USDC (tag `arc-testnet-2026-12-12`), so the contract behaviour described below (the guardian pause, admin-ruled disputes, launch floors and ceilings, operator signers) is live there. `SigvaraReader` was deployed on 4 November at `7e461f4`, replaced on 24 November by one built from `4e8c56b`, which reads staking's `slashState`, and on 12 December by one for the USDC staking contract. `SigvaraValidator`, which answers ERC-8004 validation requests, was deployed in block 74645550, and it and every other current testnet contract, the eleven `check-bytecode.mjs` reads, match a build of the commit tagged `arc-testnet-2026-12-12`. The timelocked role grants are the one behaviour described below that is not live on testnet. Identity's and reputation's role administrators were written by the 21 September code when they were initialised, and on the new staking and bond contracts the deployer's key holds `UPGRADER_ROLE`, not a timelock. The Oracle service is designed for production with token-gated write endpoints, unauthenticated read paths, rate limiting, persistent state, and checker-mode redundancy. Which commit each service runs is in the runbook's table ([operations-runbook.md:20-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L20-L31)).

**Section sources**
- [overview.md:60-101](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L60-L101)
- [overview.md:158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L158-L158)
- [overview.md:686-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L686-L712)
- [overview.md:769-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L769-L782)

## Project Structure
At a high level, production concerns are split between:
- Protocol contracts and deployment/upgrade scripts under `script/`.
- The off-chain Oracle service under `oracle/`, with Docker Compose files in `deploy/`.
- Documentation and runbooks under `docs/` and `oracle/`.

```mermaid
graph TB
subgraph "Protocol"
DEPLOY["Deploy.s.sol"]
UPGRADE["Upgrade.s.sol"]
CONTRACTS["UUPS Proxies<br/>Identity / Reputation / Staking / Bond / Fees"]
end
subgraph "Oracle Service"
ORACLE["oracle/index.js"]
STORE["Persistent State<br/>oracle_state volume"]
METRICS["/metrics"]
HEALTH["/health"]
EVIDENCE["/evidence/:didHash"]
end
subgraph "Compliance & Redundancy"
CHECKER["Checker Operator"]
WATCHER["Divergence Watcher"]
end
subgraph "External"
RPC["Chain RPC"]
PROXY["Reverse Proxy / TLS"]
MONITOR["Prometheus / Alertmanager"]
end
DEPLOY --> CONTRACTS
UPGRADE --> CONTRACTS
ORACLE --> RPC
ORACLE --> STORE
ORACLE --> METRICS
ORACLE --> HEALTH
ORACLE --> EVIDENCE
CHECKER --> RPC
WATCHER --> CHECKER
WATCHER --> RPC
PROXY --> ORACLE
MONITOR --> METRICS
```

**Diagram sources**
- [Deploy.s.sol:13-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L13-L68)
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [oracle README.md:33-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L33-L46)
- [docker-compose.oracle.yml:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml#L1-L25)
- [docker-compose.checker.yml:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.checker.yml#L1-L32)
- [docker-compose.watcher.yml:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.watcher.yml#L1-L41)

**Section sources**
- [overview.md:104-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L158)
- [docker-compose.oracle.yml:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml#L1-L25)
- [docker-compose.checker.yml:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.checker.yml#L1-L32)
- [docker-compose.watcher.yml:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.watcher.yml#L1-L41)

## Core Components
- **Sigvara Identity**: Agent registration, Ed25519 key management, bond-gated status transitions, and operator transfer.
- **Sigvara Reputation**: Stores finalized scores, exposes threshold checks, and manages optimistic score proposals with challenge windows.
- **Sigvara Staking**: Manages agent bonds, slashing lifecycle, suspension, unbonding, and slash distribution.
- **Sigvara Oracle Bond**: Bonds oracle operators when enabled; only admitted bonded operators (or, on `main`, the signer one has named) may propose scores.
- **Sigvara Epoch Fees**: Optional fee registry for scoring fees. It has never been deployed and is left out of the mainnet launch.
- **Oracle Service**: Computes six-factor reputation scores, verifies payment-backed attestations, serves evidence, exposes metrics and health, and supports checker mode.

Key operational properties:
- Contracts use UUPS proxies controlled by roles; on mainnet, admin rights target a Safe and upgrade rights a 48 hour timelock.
- The Oracle service persists attestation and flag state to a mounted volume.
- Read endpoints are intentionally unauthenticated and rate-limited; write endpoints require per-integration bearer tokens.

**Section sources**
- [overview.md:144-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L144-L158)
- [overview.md:209-234](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L209-L234)
- [overview.md:237-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L237-L258)
- [overview.md:262-328](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L262-L328)
- [overview.md:686-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L686-L712)
- [oracle README.md:1-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1-L14)
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)

## Architecture Overview
The production system consists of on-chain registries and an off-chain Oracle that proposes scores backed by verifiable evidence. A second operator can run in checker mode, and a watcher alerts the slashing committee while proposals remain actionable.

```mermaid
sequenceDiagram
participant Client as "Client / CounterAudit / HoodScan"
participant Oracle as "Oracle Service"
participant Store as "Persistent State"
participant Chain as "Sigvara Contracts"
participant Checker as "Checker Operator"
participant Watcher as "Divergence Watcher"
participant Committee as "Slashing Committee"
Client->>Oracle : POST /attest (payment-backed or legacy)
Oracle->>Store : Record settlement / outcome
Oracle->>Chain : Query identity, feedback, staking
Oracle->>Oracle : Compute 6-factor score + Merkle root
Oracle->>Chain : proposeReputation(didHash, data, root)
Note over Chain : Challenge window open
alt Committee rejects during window
Committee->>Chain : rejectReputation(didHash)
else Window elapses unchallenged
Client->>Chain : finalizeReputation(didHash)
end
Checker->>Chain : Read pending score
Checker->>Checker : Recompute locally
alt Disagreement detected
Checker-->>Watcher : Divergence available
Watcher->>Chain : Re-check proposal status
Watcher-->>Committee : Actionable alert
end
```

**Diagram sources**
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [oracle README.md:247-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L247-L384)
- [oracle README.md:773-820](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L773-L820)
- [oracle README.md:822-910](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L822-L910)
- [oracle README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)

## Detailed Component Analysis

### Contract Deployment Strategy: Testnet vs Mainnet
- **Testnet**: Deployer, oracle, and committee addresses are configurable; role separation is warned but tolerated because testnet assets have no economic value. The script writes chain-specific artifacts to `deployments/{chainId}.json`. A broadcast writes the file when forge runs the script locally, before the transactions confirm, so a failed or interrupted broadcast can leave it naming contracts that were never deployed. Do not use `--resume`; check every proxy against the chain before committing the file.
- **Mainnet**: Role separation is enforced; deployer must not be oracle or committee, and the two must differ. On `main`, a pause guardian (`GUARDIAN_ADDRESS`) that is none of them is required as well. Admin and upgrade roles should move to a Safe and a timelock before mainnet launch. The stake token is supplied (`STAKE_TOKEN_ADDRESS`, which must be Arc's USDC, with 6 decimals) rather than deploying the testnet faucet token, and the oracle bond takes the same USDC from `BOND_TOKEN_ADDRESS`. The scripts also refuse the testnet default for the minimum stake and the oracle bond amount and anything under the published launch figures (5 USDC and 1,000 USDC), either one over 1,000,000 USDC, and a period or window outside the floors and ceilings the contracts enforce, naming the variable, and an unbonding period that is not longer than the challenge period. `DeployEpochFees.s.sol` refuses to run on chain 5042 at all.

Deployment steps include simulating the script, broadcasting, recording the deploy block (the script writes it to the artifact as `deployBlock`), verifying parameters and role wiring, checking each proxy against the chain, committing the artifact, and pointing the Oracle service at the new contracts.

On mainnet the post-deploy assertions are in `scripts/check-mainnet.sh`, which is sourced and then called step by step (`check_core`, `check_bond_and_fees`, `check_authority`, `check_timelock`, `check_treasury`, `check_treasury_queue`, `check_safes`, `check_code`, and `check_new_implementation` before the Safe schedules an upgrade). The addresses it expects come from the environment and not from the artifact, so a wrong artifact cannot vouch for itself, and a read that cannot reach the chain counts as a failure. `scripts/check-role-holders.mjs` replays every role grant and revocation from the deploy block and fails unless each role is held by exactly the expected addresses. Run it with `BEFORE_RENOUNCE=1` after the Safe has removed the deployer's admin and before the last phase of `SplitAuthority.s.sol` (the deployer is then expected to hold `UPGRADER_ROLE` beside the timelock), and again without it after the handover. `epochFees` is checked only when the artifact has an entry for it.

```mermaid
flowchart TD
Start(["Start Deploy"]) --> Env["Export keys and parameters"]
Env --> Simulate["Simulate with forge script"]
Simulate --> CheckRoles{"Role separation OK?"}
CheckRoles --> |No| Warn["Review warnings / adjust roles"]
Warn --> Simulate
CheckRoles --> |Yes| Broadcast["Broadcast deploy"]
Broadcast --> RecordBlock["Record deploy block number"]
RecordBlock --> VerifyParams["Verify minimum stake, challenge periods, maturity rate"]
VerifyParams --> VerifyRoles["Verify STAKING_CORE_ROLE, ORACLE_ROLE, SLASHING_COMMITTEE_ROLE"]
VerifyRoles --> CheckProxies["Check each proxy on chain:<br/>record-implementations.mjs"]
CheckProxies --> CommitArtifact["Commit deployments/{chainId}.json"]
CommitArtifact --> PointOracle["Configure Oracle .env"]
PointOracle --> End(["Ready for Oracle epochs"])
```

**Diagram sources**
- [deploy-testnet.md:11-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L11-L47)
- [deploy-testnet.md:49-112](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L49-L112)
- [deploy-testnet.md:118-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L118-L159)
- [Deploy.s.sol:13-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L13-L68)
- [Deploy.s.sol:133-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L133-L235)
- [Deploy.s.sol:237-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L237-L255)

**Section sources**
- [deploy-testnet.md:1-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L1-L12)
- [deploy-testnet.md:29-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L29-L47)
- [deploy-testnet.md:49-112](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L49-L112)
- [deploy-testnet.md:118-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L118-L159)
- [Deploy.s.sol:13-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L13-L68)
- [Deploy.s.sol:133-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L133-L235)
- [Deploy.s.sol:237-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L237-L255)

### Proxy Upgrade Procedures and Migration Scripts
All registries are UUPS proxies. Upgrades are performed via `script/Upgrade.s.sol`, which:
- Reads the proxy address from the committed deployment artifact or an override.
- Deploys a fresh implementation.
- Calls `upgradeToAndCall` with optional initializer calldata.
- Verifies the implementation slot changed.
- Checks dependency ordering to avoid calling functions missing on older dependencies.
- Refuses a `PROXY` override that is not the kind of contract `TARGET` names, since an implementation of one registry installs cleanly on another's proxy and bricks it.

The deployer key must hold `UPGRADER_ROLE`. After the handover that role belongs to the timelock, which this script cannot act as: it broadcasts with the key it is given and prints no timelock calldata. The upgrade then goes through the timelock. The implementation is deployed from any funded key, the Safe calls `schedule(proxy, 0, upgradeToAndCall(impl, data), predecessor, salt, delay)`, and once the delay has run anyone calls `execute`. Reinitializers are `DEFAULT_ADMIN_ROLE`-gated and the timelock is not the admin, so `data` cannot be one: the upgrade lands with empty data and the Safe calls the reinitializer in a second transaction, which is why a new reinitializer needs an unset state that fails closed.

After an upgrade, record the live implementation addresses so the deployment artifact matches the chain. `scripts/record-implementations.mjs` reads the Arc testnet artifact by default and `CHAIN_ID=5042` selects the mainnet one; it refuses an endpoint that reports a different chain from the artifact's, and `--check` fails if the file and the chain disagree. Then check that the new code is a build of this repository (`node scripts/check-bytecode.mjs`), verify it on the Arc explorer with `forge verify-contract`, set the implementation's `reproducedAt` in `deployments/5042002.json` to the commit it was built from, and tag the commit that records it `arc-testnet-<date>` (`docs/arc.md`, "Verifying the deployed code"). As of 12 December 2026 every current testnet contract, `SigvaraValidator` included, is verified there, and the eleven that the check reads match a build of the commit tagged `arc-testnet-2026-12-12`, which records the move of staking and the oracle bond to USDC.

```mermaid
sequenceDiagram
participant Dev as "Operator"
participant Script as "Upgrade.s.sol"
participant Chain as "UUPS Proxy"
participant Impl as "New Implementation"
participant Artifact as "deployments/{chainId}.json"
Dev->>Script : Set TARGET, optional INIT_CALLDATA, PROXY
Script->>Artifact : Read proxy address
Script->>Chain : Read current implementation slot
Script->>Impl : Deploy new implementation
Script->>Chain : upgradeToAndCall(newImpl, initData)
Script->>Chain : Read implementation slot again
Script-->>Dev : Log old/new implementations
Dev->>Dev : Run record-implementations.mjs --check
```

**Diagram sources**
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [Upgrade.s.sol:110-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L157)
- [Upgrade.s.sol:210-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L210-L223)

**Section sources**
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [Upgrade.s.sol:110-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L157)
- [Upgrade.s.sol:190-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L190-L223)

### Oracle Service Production Deployment
The Oracle service computes and proposes reputation scores, verifies payment-backed attestations, and exposes public read endpoints plus token-gated write endpoints.

Production deployment essentials:
- Use `docker compose --project-directory . -f deploy/docker-compose.oracle.yml up -d` from the repo root.
- Mount a persistent volume at `/data` for attestation and flag state.
- Bind to localhost by default; expose only selected endpoints through a reverse proxy.
- Configure `.env` with RPC URL, private key (or `ORACLE_PRIVATE_KEY_FILE`), contract addresses, `EXPECTED_CHAIN_ID`, and `ORACLE_ADMIN_TOKEN`; behind a reverse proxy also set `TRUSTED_PROXIES`.
- Enable `PAYMENT_VERIFICATION=required` and set `PAYMENT_ASSET` for mainnet-grade security.
- On mainnet use `docker-compose.mainnet.yml`: it builds from a pinned commit (`SIGVARA_REF`), reads the key from a file secret and runs read-only with every capability dropped.
- Copy the state volume off the host every night and rehearse a restore once a quarter, as `docs/operations-runbook.md` describes; the `.bak` beside the state file is one save behind and on the same disk.

```mermaid
flowchart TD
Start(["Compose Up"]) --> Build["Build oracle image"]
Build --> Env["Load .env variables"]
Env --> Persist["Mount oracle_state volume"]
Persist --> HTTP["Bind HTTP port (localhost)"]
HTTP --> Health["Serve /health"]
HTTP --> Metrics["Serve /metrics"]
HTTP --> Evidence["Serve /evidence/:didHash"]
HTTP --> Score["Serve /score/:didHash"]
HTTP --> Attest["Accept POST /attest (token policy)"]
Attest --> Verify["Verify payment on chain"]
Verify --> Epoch["Run epoch computation"]
Epoch --> Propose["proposeReputation on chain"]
```

**Diagram sources**
- [oracle README.md:33-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L33-L46)
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)
- [docker-compose.oracle.yml:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml#L1-L25)

**Section sources**
- [oracle README.md:33-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L33-L46)
- [oracle README.md:100-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L100-L205)
- [oracle README.md:247-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L247-L384)
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)
- [docker-compose.oracle.yml:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.oracle.yml#L1-L25)

### Environment Configuration and Scaling Considerations
Required Oracle configuration includes RPC URL, private key, and contract addresses. Recommended production settings include admin tokens, `EXPECTED_CHAIN_ID`, persistent state path, attestation cooldown, and payment verification parameters. Numeric settings are checked at startup: a value that is set and unusable stops the process, and a blank value means unset.

Scaling guidance:
- Keep read endpoints rate-limited; they rebuild Merkle trees and perform multiple RPC calls.
- Run a separate checker operator on different hardware and RPC provider.
- Run the divergence watcher on a third host with its own RPC provider.
- Run the slash keepers on two separate hosts, each with its own key and RPC endpoint.
- Avoid sharing state volumes between primary and checker.
- Tune payment scan pacing and confirmations to balance catch-up speed and RPC limits.

```mermaid
graph TB
Primary["Primary Oracle"]
Checker["Checker Operator"]
Watcher["Divergence Watcher"]
RPC1["RPC Provider A"]
RPC2["RPC Provider B"]
RPC3["RPC Provider C"]
Primary --> RPC1
Checker --> RPC2
Watcher --> RPC3
Watcher --> Checker
```

**Diagram sources**
- [docker-compose.checker.yml:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.checker.yml#L1-L32)
- [docker-compose.watcher.yml:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.watcher.yml#L1-L41)
- [oracle README.md:822-910](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L822-L910)
- [oracle README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)
- [oracle README.md:1065-1143](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1065-L1143)

**Section sources**
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)
- [docker-compose.checker.yml:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.checker.yml#L1-L32)
- [docker-compose.watcher.yml:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.watcher.yml#L1-L41)

### Monitoring and Alerting Setup
Monitoring relies on:
- `/health`: Operational signals including epoch freshness (a primary that has never completed an epoch reports 503 once it has been up two epoch intervals), store writability, persistence status, where the state was loaded from (`stateSource`), the chain the RPC is on, external feed reachability, payment scan progress, the agents the registry scan holds, each from its first bond (`agents`), on a checker when the divergence watcher last polled it (`watcherSeenMs`), and, with a payment chain configured, each chain's mode, cursor and last scan ([index.js:3564-3570](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L3564-L3570)).
- `/metrics`: Prometheus-format counters for epochs, proposals, attestations, flags, links, evidence cache hits, checker comparisons, and payment chain scans and the epochs they held ([metrics.js:384-397](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/metrics.js#L384-L397)).
- Divergence endpoint: Exposes disagreements for checker-mode operators.
- Watcher: Polls checker divergence, re-verifies against chain, and alerts while proposals remain actionable. It also alerts when the checker is unreachable, unreadable, not a checker, or has not completed an epoch within `MAX_SILENCE_MINUTES`, and when its own polls fail three times in a row, which includes a poll that could not read a disputed agent's proposal. A checker that reports itself not ok, its `/health` answering 503 included, still has the disputes it lists relayed, each re-read on chain first ([watcher.js:159-174](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L159-L174), [watcher.js:208-212](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/watcher.js#L208-L212)).
- Live checks: `scripts/check-live.mjs services` runs from GitHub Actions on a schedule, from a place that shares no account, host or credential with what it watches. It fails when `/health` fails on an operator or the event index, when the index is 80% full or more, when a Pending slash is more than six hours past its deadline unless it is held on purpose, and when one of the wallets in `deployments/5042002.json` is below its floor ([live-checks.yml:3-6](https://github.com/RunTimeAdmin/Sigvara/blob/main/.github/workflows/live-checks.yml#L3-L6), [check-live.mjs:202-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L202-L264), [check-live.mjs:290-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L290-L304), [check-live.mjs:348-366](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L348-L366)). It also fails when either operator has completed no epoch for three hours, which includes one that has completed none since it started (`timeSinceLastEpochMs: null` on `/health`) and has been up longer than that. It fails as well when the checker's `/health` shows no poll from the divergence watcher for half an hour (`watcherSeenMs`), or none in the half hour since the checker started: the watcher alerts on changes only, so a stopped one would look like one with nothing to say ([check-live.mjs:187-200](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L187-L200)). The slash check reads every page of the event index's `SlashInitiated` logs, following `next` for up to 20 pages, and fails with `slashes: could not read them` past that or when a page repeats ([check-live.mjs:173-215](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L173-L215), [check-live.mjs:324-365](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L324-L365)).
- Status page: [sigvara.xyz/status](https://sigvara.xyz/status) reads each service from its public endpoint in the visitor's browser, and holds the operators, the disagreements and the index's `/health` to the same limits. Since 13 November 2026 a second card shows the scores as a whole: how the matured scores of the Active agents spread across six bands, with the spread in bits, how many agents moved band each day, and how often each band was followed within 30 days by an executed slash or a payer's "not delivered" ([score-report.js:1-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/score-report.js#L1-L14)). It reads slash events only for that table, checks no wallet or certificate, and does not warn before the index is full ([status.html:52-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/status.html#L52-L54), [status.js:2-4](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/status.js#L2-L4)).

Alerting recommendations:
- Scrape `/metrics` with Prometheus.
- Alert on `/health` returning 503.
- Watch failed epochs and rejected attestations due to cooldown.
- Watch `sigvara_oracle_tx_refused_total` (a fee cap that trips, or a transaction never seen mined) and `stateSource` on `/health` (anything but `file` after a restart).
- Alert on checker silence or inability to see proposals.
- Alert on actionable divergences and final warnings near the challenge window close.

```mermaid
flowchart TD
Scrape["Prometheus scrapes /metrics"] --> Epochs["Epoch success/failure"]
Scrape --> Proposals["Propose/finalize attempts"]
Scrape --> Attests["Attest accept/reject/cooldown"]
Scrape --> Flags["Flags raised/resolved"]
Scrape --> Cache["Evidence cache hit/miss"]
Scrape --> Checker["Checker comparisons"]
HealthCheck["Health check probe"] --> HealthStatus["503 if stale/unwritable/unpersisted"]
Watcher["Divergence watcher"] --> Divergence["GET /divergence"]
Divergence --> Classify["Classify actionable/expired/superseded/closed"]
Classify --> Alert["Send webhook/alert"]
```

**Diagram sources**
- [oracle README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [oracle README.md:206-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L206-L245)
- [oracle README.md:777-820](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L777-L820)
- [oracle README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)

**Section sources**
- [oracle README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [oracle README.md:206-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L206-L245)
- [oracle README.md:777-820](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L777-L820)
- [oracle README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)

### Maintenance Tasks: Contract Upgrades, Parameter Tuning, Emergency Procedures
- Contract upgrades: Use `script/Upgrade.s.sol` with `TARGET` and optional `INIT_CALLDATA`; verify dependency ordering and implementation slot change; commit live implementations afterward. After the handover the upgrade goes through the timelock instead (see above).
- Parameter tuning: Adjust Oracle environment variables such as epoch interval, payment verification thresholds, half-life decay, max-per-payer caps, and scan pacing. A container reads its `env_file` when it is created, so apply a change with `docker compose up -d`; a plain `restart` re-runs the start command but keeps the old environment.
- Emergency procedures:
  - If a score proposal looks wrong, the slashing committee can reject it with `rejectReputation` within the challenge window.
  - If an agent key is compromised, suspend the agent, rotate the key, then reinstate.
  - If the Oracle service cannot persist state, stop exposing write endpoints until storage is restored.
  - On `main`, a slash that is wrong can be vetoed by the admin Safe while it is pending or disputed, and a live bug can be contained by the guardian key, which pauses new registrations, stake deposits, score proposals and bond deposits for three days at a time. A pause never covers withdrawals, disputes, rulings, slash execution or finalization, and the admin can lift it or revoke the guardian at once. The Arc testnet contracts have had both since the upgrade of 26 October 2026 ([overview.md:74-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L74-L77)).

```mermaid
flowchart TD
Start(["Maintenance Trigger"]) --> Decide{"Type of maintenance"}
Decide --> |Contract Change| Upgrade["Run Upgrade.s.sol"]
Decide --> |Policy Change| TuneEnv["Update Oracle .env"]
Decide --> |Security Incident| Suspend["Suspend agent / rotate key"]
Decide --> |Service Failure| Recover["Restore state / restart service"]
Upgrade --> VerifyImpl["record-implementations.mjs --check"]
TuneEnv --> Restart["Recreate Oracle container<br/>(docker compose up -d)"]
Suspend --> Reinstate["Reinstate after recovery"]
Recover --> HealthCheck["Validate /health and /metrics"]
```

**Diagram sources**
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [overview.md:429-438](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L429-L438)
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)

**Section sources**
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [overview.md:429-438](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L429-L438)
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)

### Security Hardening, Backup Strategy, Disaster Recovery
Security hardening:
- Do not bind the Oracle service to all interfaces without a reverse proxy. The service refuses a non-loopback bind with no write credential.
- Set `ORACLE_ADMIN_TOKEN` before exposing any write endpoints.
- Set `EXPECTED_CHAIN_ID`, and keep the signing key in a file secret (`ORACLE_PRIVATE_KEY_FILE`) rather than in the environment.
- Require payment verification on mainnet and configure the correct payment asset.
- Ensure oracle wallet is bonded and admitted (or, on `main`, is the named signer of a bonded operator) when `operatorBond` is enabled.
- Separate roles: deployer, oracle, committee and guardian should be distinct; mainnet enforces this.

Backup strategy:
- Persist Oracle state to a dedicated volume (`oracle_state`).
- Back up the state file regularly; attestations not persisted are lost on restart. Copy it off the host: the `<state>.bak` the oracle keeps is one save behind and on the same disk. The Arc testnet operators have run a nightly encrypted copy to the other operator's host since 1 November 2026 (`docs/operations-runbook.md`, section 1).
- Keep deployment artifacts and recorded implementations synchronized with the chain.

Disaster recovery:
- Restore state from backups with the Oracle service stopped, since it rewrites the file from memory at every save, putting the state file and its `.bak` back together; then start it. A state file that exists but cannot be read falls back to the `.bak`, and with no usable backup the process stops rather than start empty.
- If the checker becomes unreachable, the watcher alerts; ensure the watcher runs on a separate host.
- If a proposal is missed by the checker, rely on the slashing committee’s reject capability within the challenge window.

**Section sources**
- [oracle README.md:33-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L33-L46)
- [oracle README.md:48-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L48-L98)
- [oracle README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)
- [Deploy.s.sol:237-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L237-L255)
- [overview.md:686-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L686-L712)

### Operational Runbooks
Common operational tasks:
- Deploy to testnet: simulate, broadcast, record block, verify parameters and roles, check every proxy against the chain, commit artifact, point Oracle at contracts.
- Run Oracle locally: copy `.env.example`, configure RPC and keys, run `node index.js`, validate epochs.
- Deploy Oracle via Docker Compose: bring up service, mount state volume, expose through reverse proxy. On mainnet a deploy is a change to `SIGVARA_REF` followed by `docker compose up -d`.
- Add a second operator: fund bond, admit operator, grant `ORACLE_ROLE`, set checker mode, separate state and RPC.
- Monitor divergence: run watcher, configure webhook (`WEBHOOK_URL`; without it alerts reach the container log only), watch actionable alerts.
- Keep and restore state, follow payer-signed outcomes between the operators, triage a disagreement, and run the event index, the publisher, payment chains and the slash keepers: `docs/operations-runbook.md`, which opens with what runs what ([operations-runbook.md:20-33](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L20-L33)).

**Section sources**
- [deploy-testnet.md:49-159](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/deploy-testnet.md#L49-L159)
- [oracle README.md:16-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L16-L31)
- [oracle README.md:33-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L33-L46)
- [oracle README.md:822-910](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L822-L910)
- [oracle README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)

### Troubleshooting Guide for Production Issues
- `/health` returns 503:
  - State path not writable or last state write failed.
  - No successful epoch in the last two times the epoch interval (counted from process start until the first success).
- `/attest` returns 402 or 409:
  - Payment did not check out or settlement already credited.
- `/attest` returns 202:
  - Accepted, but the oracle could not save its state file (`durable: false`). Do not resend; `/health` is 503 until a save works.
- `/attest` returns 429:
  - Cooldown active; wait for remaining seconds.
- `/attest` returns 502:
  - RPC failure; retry later.
- Checker divergence:
  - Review `/divergence`, classify whether actionable, expired, superseded, or closed.
  - Ensure watcher is running on a third host and has a different RPC provider.
- Evidence audit mismatch:
  - Rebuild Merkle root from served evidence and compare with on-chain `evidenceRoots`.
  - Use `verifyEvidence` to validate individual leaves.

**Section sources**
- [oracle README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [oracle README.md:247-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L247-L384)
- [oracle README.md:458-589](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L458-L589)
- [oracle README.md:777-820](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L777-L820)
- [oracle README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)

### Event index

The explorer pages on sigvara.xyz read the contracts' history from an event index the team runs at `https://index.sigvara.xyz`, live since 3 November 2026. It reads every log of identity, reputation, staking and the oracle bond since they were deployed, through Alchemy's Arc testnet RPC, and serves them at `/events`, filtered by contract, topic and block and paged with a cursor, with `/health` beside it. It exists because the Arc explorer's per-contract log index stopped at block 70,337,205 on 2 November 2026 and allows ten requests an hour, while the public RPC answers at most 10,000 blocks a call and refuses a batch of four, which makes the history close to 800 calls. By 17 November 2026 the explorer had caught up and held every log after that block, so the pages' fallback, used when the event index does not answer, relies on it again ([#338](https://github.com/RunTimeAdmin/Sigvara/pull/338)).

- It reads finalized blocks less a 20-block margin, in order, and refuses a batch whose node does not have the batch's last block, so the index has no holes. A span the node refuses for its size, or an answer past 8 MiB, is asked for in pieces, and each piece is added as it arrives ([indexer.js:97-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L97-L100), [indexer.js:226-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L226-L245)). The save writes in pieces too ([indexer.js:119-132](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L119-L132)).
- A request never reaches the RPC, and the RPC URL, which carries the provider's key, is never logged or served.
- One answer holds at most 5,000 logs and 4 MiB of them as JSON, though always one log when one matches. A longer history ends with `next`, and a reader asks again with `after` set to it until `next` is null; only then does `toBlock` say the history is whole ([event-index.js:18-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L18-L25), [event-index.js:202-233](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/event-index.js#L202-L233)). The pages follow `next` for up to 20 answers ([explorer.js:33-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L33-L34), [explorer.js:526-543](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L526-L543)). The whole testnet history, about 750 logs and 400 KB on 4 November 2026, fits in one answer ([event-index.md:50](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L50-L50)).
- Each query's answer is encoded once and kept until the index moves on, at most 64 answers and 32 MiB of them, the oldest dropped first ([indexer.js:320-350](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L320-L350)). Building a new answer is limited to 120 a minute per client, read through `TRUSTED_PROXIES`, and past that the client gets 429 with `Retry-After: 60`. An answer already in the cache does not count ([indexer.js:325-328](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L325-L328), [indexer.js:383-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L383-L384)).
- It holds at most `INDEX_MAX_LOGS` logs, 100,000 by default, which fits the container's `mem_limit` of 256 MB ([indexer.js:81-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L81-L83), [docker-compose.indexer.vps.yml:56](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.indexer.vps.yml#L56-L56)). At the limit it stops reading on, keeps answering with what it has, and `/health` answers 503 with `full: true`. To carry on, raise `INDEX_MAX_LOGS` and `mem_limit` together, by about 2 MB per thousand logs, and restart ([indexer.js:211-224](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L211-L224), [event-index.md:56](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L56-L56)).
- `docs/event-index.md` lists what else is not bounded, all fine for the testnet history and to be settled before the index serves a much larger one ([event-index.md:54-61](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L54-L61)).
- It holds no key that signs. Each log names its transaction, so an added event would not match its transaction, but the pages do not catch a left-out one. An agent's current status, score, stake and evidence roots are still read from the contracts, two or more reads at a time through Multicall3 ([explorer.js:372-375](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L372-L375)).
- When it does not answer, the pages fall back to the Arc explorer and the newest blocks from the chain, and say so.

It runs on archipelago-standby from `docker-compose.indexer.vps.yml`, pinned to one commit, with the RPC URL as a compose secret. `docs/operations-runbook.md`, section 4, covers checking, redeploying and recovering it, and `scripts/check-live.mjs services` watches its `/health`, how full it is (failing from 80% of `maxLogs`) and its certificate. `/health` reports `toBlock`, `head`, `behind`, `logs`, `maxLogs`, `full`, `lastError` with any URL removed, and `commit` ([indexer.js:285-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L285-L304)).

**Section sources**
- [event-index.md:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L1-L31)
- [event-index.md:65-78](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/event-index.md#L65-L78)
- [indexer.js:3-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L3-L21)
- [indexer.js:90-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L90-L96)
- [indexer.js:163-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/indexer.js#L163-L193)
- [docker-compose.indexer.vps.yml:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.indexer.vps.yml#L1-L21)
- [explorer.js:513-568](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L513-L568)
- [operations-runbook.md:383-430](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L383-L430)
- [check-live.mjs:217-229](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L217-L229)
- [check-live.mjs:254-261](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L254-L261)

### Payment chains

A payment chain is a chain the oracle only reads payments from ([ADR 0009](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md), [operations-runbook.md:707](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L707-L707)). Payment chains are off by default: with `PAYMENT_CHAIN_IDS` unset no chain is read ([payment-chains.js:43-45](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/payment-chains.js#L43-L45)). Since 7 November 2026 both operators read Base Sepolia (84532) `on`, so its payments count an hour after they settle, and the checker also reads Elysium testnet (chain 99801) in `shadow`, which scans beside the epoch, reports what it would credit and credits nothing. A chain in shadow changes no score, proposal or evidence root ([0009-payments-on-base.md:253-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L253-L254), [operations-runbook.md:708-710](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L708-L710)).

- **Adding one in shadow.** One operator is enough, and the checker is the one to use: nothing needs the two to agree while a chain counts for nothing, and a bad endpoint then reaches only one of them. Set the chain's lines in the `.env` and run `docker compose up -d`, since a plain restart does not read `.env` again. It also needs `PAYMENT_VERIFICATION=required`, `PAYMENT_SCAN_ENABLED=1` and `EXPECTED_CHAIN_ID`, or the process refuses to start ([operations-runbook.md:724-742](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L724-L742)).
- **Checking it.** `curl -s https://checker.sigvara.xyz/health | jq .paymentChains` reports `mode`, `lastBlock`, `lastBlockTs` and `lastScan`. `canary: "unavailable"` is what a shadow scan with nothing to credit reports. `/health` moves only as each step of at most `MAX_BLOCKS` blocks and `MAX_READS` reads completes, so also check that `lastBlockTs` moves between epochs ([operations-runbook.md:744-749](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L744-L749), [index.js:1428-1443](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1428-L1443)).
- **When a scan fails.** The log says `payment chain 99801 scan failed`, and `sigvara_oracle_payment_chain_scan_errors_total` counts it. In shadow, scoring carries on, and the next epoch resumes from the last block saved. A range the node refuses for its size is halved, so a dense range alone should not stop a scan ([operations-runbook.md:751-758](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L751-L758)).
- **Removing one.** Delete its lines from the `.env` and run `docker compose up -d`. Its cursor stays in the state file under `99801/shadow`, where only a later scan of that chain reads it ([operations-runbook.md:760-761](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L760-L761)).
- **Rolling back the code.** A shadow cursor leaves the state file at format 1, so a build from before payment chains still loads it and drops the cursor. A chain that has been `on` writes format 2, which such a build refuses. A file holding a payer's "not delivered" is format 3, which a build from before the negative hold refuses rather than count the negative at once, and once pruning has dropped a payment's replay key the file is format 4, which a build from before the age limit on credits refuses rather than credit that payment again ([operations-runbook.md:763-766](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L763-L766), [store.js:267-306](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L267-L306)). A build from before `6c37c31` also needs the state file saved before that deploy, or a registry scan from `FROM_BLOCK`: it learns of an agent from its registration log, which later builds neither read nor keep ([0013-evidence-starts-at-the-first-bond.md:193-194](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#L193-L194)).
- **Going `on`.** Both operators need the same values first, and switching on or back has an order ([operations-runbook.md:725-726](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L725-L726), [README.md:1208-1217](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1208-L1217)). A chain that is `on` is scanned inside the epoch and holds it while its scan is behind ([index.js:1606-1609](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1606-L1609), [index.js:1705-1740](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1705-L1740)). Still open before Elysium could go `on`: a bound on a flood of payments, which Base Sepolia needs too, whether bridged USDC counts, a provider for each operator, and an endless answer from a hostile endpoint, which might exhaust an operator's memory and has not been tested ([0009-payments-on-base.md:275-287](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L275-L287)).

**Section sources**
- [operations-runbook.md:705-766](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L705-L766)
- [README.md:1149-1230](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1149-L1230)
- [0009-payments-on-base.md:251-292](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0009-payments-on-base.md#L251-L292)
- [0013-evidence-starts-at-the-first-bond.md:193-194](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0013-evidence-starts-at-the-first-bond.md#L193-L194)

### ERC-8004 publisher and signer

The publisher (`oracle/publisher.js`) posts the spendable score of each agent linked on chain to the ERC-8004 Reputation Registry as Sigvara's own feedback ([External Trust Integration](External-Trust-Integration)). With `SIGVARA_VALIDATOR_ADDRESS` set, the same process also answers ERC-8004 validation requests through `SigvaraValidator` after each feedback run, with the same key and in a mode of its own (`VALIDATE_MODE`, shadow by default), and the signer signs those `answer` and `retire` calls once `SIGNER_VALIDATOR_ADDRESS` names the validator. On Arc testnet it answers agent 897766 only, as of 29 November 2026 ([operations-runbook.md:603-673](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L603-L673)). It runs on the primary's host only, never on the checker, from `docker-compose.publisher.vps.yml`, pinned to one commit like the watcher ([docker-compose.publisher.vps.yml:1-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.publisher.vps.yml#L1-L12)). It holds no key: in live mode it signs through the policy signer (`oracle/signer.js`) on `packrai-vps`, run from `docker-compose.signer.vps.yml` ([docker-compose.signer.vps.yml:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.signer.vps.yml#L1-L8)). The signer listens on its own host's `127.0.0.1:28600`, so it opens no port ([docker-compose.signer.vps.yml:16-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.signer.vps.yml#L16-L18)). The publisher reaches it through a `signer-tunnel` container, an SSH local forward with its own key and a pinned host key, so requests and the signed transactions they return are encrypted on the way ([docker-compose.publisher.vps.yml:74-92](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.publisher.vps.yml#L74-L92)). That key works only from the publisher's host, and the account it logs in to may open that one forward and nothing else ([operations-runbook.md:472-473](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L472-L473), [sshd_config.signer-tunnel:10-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/sshd_config.signer-tunnel#L10-L20)). The signer also checks an HMAC on every request ([signer.js:206-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L206-L310)). It signs a post only when `feedbackHash` is the keccak256 of the file in the URI ([signer.js:86-93](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L86-L93)), and `SIGNER_HOST` defaults to `127.0.0.1` ([signer.js:336](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L336-L336)). The publisher posts through the signer's hash rule every day: on 16 November 2026 it made four posts at 00:04 UTC, each signed there. The signer reads the chain with an 8 second deadline a request, retried by `readWithBackoff`, and answers `chain read failed` when it still cannot ([signer.js:215-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L215-L223), [signer.js:277-280](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L277-L280), [signer.js:368-374](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L368-L374)). For 120 seconds after it starts, twice `MAX_SKEW_SECONDS`, it signs nothing: its record of requests already used does not survive a restart, and a request's time may be up to 60 seconds either side of its clock. A publisher send in that time fails with `starting; signing from 120 s after start`, and the agent stays pending for the next run ([signer.js:198-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L198-L216), [signer-auth.js:11](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer-auth.js#L11-L11)).

- Shadow mode, the default, reads and logs everything and sends nothing. Each run logs `[publisher] run: N planned, M sent, K skipped`, and a failed live gate logs `posting blocked: ...`. A send the registry refuses at the gas estimate for one agent, as EIP-8004 does when that agent's owner has approved the publisher's address, skips that agent, which stays pending and takes nothing from the run's cap; any other failed send ends the run ([publisher.js:222-245](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L222-L245)). A live run with a gate failing records nothing and logs each send it would make as `would send (blocked)`, so every pending update waits for a run that can send, an unlinked agent's revoke and a slashed agent's 0 included ([publisher.js:183-196](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L183-L196), [publisher.js:226-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L226-L235), [publisher.js:268-273](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L268-L273)). A send is confirmed by polling for its receipt every 2 seconds, for up to 120. A revert says `reverted` and names the transaction, and no receipt by then says `was sent, with no receipt after 120 seconds`, since it may still land. Either way the run stops there and the agent stays pending for the next one ([publisher.js:335-341](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L335-L341), [publisher.js:424-435](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L424-L435)).
- Its state volume holds the record of which 8004 agent each score went to. That record cannot be rebuilt from the chain, and without it a score left on an agent that is no longer linked is not revoked, so the runbook has the primary's nightly backup copy the volume with the oracle state. The publisher claims its record before a post and when it finds a score already live, so a post that lands late is still cleaned up on unlink ([publisher.js:208-214](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L208-L214), [publisher.js:252-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L252-L255), [publisher.js:319-322](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L319-L322)).
- Going live is a sequence of steps, each needing a go-ahead: the signer and its keystore, the `agentWallet` ceremony, then one end-to-end cycle with `PUBLISH_ALLOW_AGENT_IDS` set to one agent, before the allow list is emptied. On testnet the allow list was emptied on 4 November 2026, a few hours before that cycle's revoke, which ran later that day and read back as expected ([operations-runbook.md:569-601](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L569-L601)). `docs/operations-runbook.md`, section 5, covers each step, key rotation and what to do if the publisher's host is compromised.

**Section sources**
- [publisher.js:3-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/publisher.js#L3-L24)
- [docker-compose.publisher.vps.yml:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.publisher.vps.yml#L1-L8)
- [docker-compose.signer.vps.yml:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.signer.vps.yml#L1-L8)
- [signer.js:206-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/signer.js#L206-L310)
- [sshd_config.signer-tunnel:10-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/sshd_config.signer-tunnel#L10-L20)
- [operations-runbook.md:432-601](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L432-L601)
- [operations-runbook.md:603-673](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L603-L673)

### Slash keeper

An undisputed slash settles only when someone calls `executeSlash`, and from 14 days after its deadline anyone can drop it with `expireSlash`. `oracle/keeper.js` makes that call. It runs from `docker-compose.keeper.vps.yml`, pinned to one commit, with its settings from `oracle/.env.keeper.example`. Its key holds no role and only a little gas, since `executeSlash` is open to anyone ([keeper.js:6-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L6-L14), [operations-runbook.md:770-779](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L770-L779)).

- Each run reads `SlashInitiated` to learn who to watch, then each proposal, at chain time. For a Pending proposal past its deadline it simulates `executeSlash`, so the contract's own rules decide, then sends. It waits 500 ms between log reads and retries a throttled read ([keeper.js:65-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L65-L67), [keeper.js:85-100](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L85-L100), [keeper.js:415-417](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L415-L417)).
- It stops at the lapse though the contract does not: 14 days past a slash's deadline it raises an alert and leaves the decision to a person. It never calls `expireSlash` or `expireDispute`, since each reinstates an agent, and live mode will not start without `KEEPER_SKIP_AGENTS`, even if only set to `none` ([keeper.js:16-23](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L16-L23), [keeper.js:340-345](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L340-L345)). That list on Arc testnet named agent C of the slash drill, left to lapse on purpose; day 21 expired C on 24 November, so the entry now does nothing and can come off the list ([operations-runbook.md:795-799](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L795-L799)).
- Two run on separate hosts, each with its own key: the primary on `archipelago-standby` with no grace, and the backup on `packrai-vps` with an hour (`KEEPER_GRACE_SECONDS`). If both act, the second simulates, finds nothing Pending and sends nothing ([operations-runbook.md:801-803](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L801-L803)).
- `scripts/check-live.mjs services` watches the outcome from outside: it fails when a Pending slash is more than six hours past its deadline, unless it is held on purpose, and when a keeper's wallet in `deployments/5042002.json` is below its floor. Each keeper also alerts by webhook ([check-live.mjs:345-366](https://github.com/RunTimeAdmin/Sigvara/blob/main/scripts/check-live.mjs#L345-L366), [operations-runbook.md:805-819](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L805-L819)).
- `docker ps` shows a keeper unhealthy when no run has finished for an hour. The healthcheck reads `lastRunWallMs` from the state file, the host's clock when the last run finished (`lastRunAt` is chain time), and falls back to the file's age only for a file written before that field existed, since each run's scan rewrites the file before the run has finished ([docker-compose.keeper.vps.yml:42-51](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.keeper.vps.yml#L42-L51), [keeper.js:216-219](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L216-L219)).
- Both have been live on Arc testnet since 5 November 2026, funded with 20 USDC each, with alerts on, and on 19 November 2026 the primary keeper executed its first slash, against one of the simulation's ring agents, in [this transaction](https://explorer.testnet.arc.io/tx/0x801de41e50e7113b23c942265feea145d56f53cae6d8f483c85f9c2d14633337) ([operations-runbook.md:832-848](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L832-L848)). Mainnet needs its own pair, funded with their own keys ([launch-checklist.md:75-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/launch-checklist.md#L75-L82)).

**Section sources**
- [keeper.js:3-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/keeper.js#L3-L30)
- [docker-compose.keeper.vps.yml:1-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/deploy/docker-compose.keeper.vps.yml#L1-L18)
- [.env.keeper.example:1-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/.env.keeper.example#L1-L47)
- [operations-runbook.md:768-867](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/operations-runbook.md#L768-L867)

## Dependency Analysis
The deployment and upgrade scripts depend on OpenZeppelin proxies and the protocol contracts. The Oracle service depends on chain RPCs, contract addresses, and optionally external feeds. The checker and watcher depend on independent RPC providers and separate state.

```mermaid
graph TB
Deploy["Deploy.s.sol"] --> Identity["SigvaraIdentity"]
Deploy --> Reputation["SigvaraReputation"]
Deploy --> Staking["SigvaraStaking"]
Deploy --> Token["SVRToken"]
Upgrade["Upgrade.s.sol"] --> Identity
Upgrade --> Reputation
Upgrade --> Staking
Upgrade --> Bond["SigvaraOracleBond"]
Upgrade --> Fees["SigvaraEpochFees"]
Oracle["Oracle Service"] --> Reputation
Oracle --> Identity
Oracle --> RPC["Chain RPC"]
Checker["Checker"] --> RPC
Watcher["Watcher"] --> RPC
```

**Diagram sources**
- [Deploy.s.sol:4-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L4-L10)
- [Deploy.s.sol:133-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L133-L235)
- [Upgrade.s.sol:4-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L4-L10)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)

**Section sources**
- [Deploy.s.sol:4-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L4-L10)
- [Deploy.s.sol:133-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Deploy.s.sol#L133-L235)
- [Upgrade.s.sol:4-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L4-L10)
- [Upgrade.s.sol:82-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L82-L108)
- [oracle README.md:972-1267](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1267)

## Performance Considerations
- Oracle epoch cadence should be shorter than half the reputation challenge window so the checker can observe proposals before they expire.
- Payment scanning pace must respect RPC rate limits; default pacing avoids bucket exhaustion during long catch-ups.
- Evidence cache reduces expensive Merkle tree rebuilds; monitor hit rates.
- Badge endpoint caches results to reduce repeated RPC calls.
- Rate-limit read endpoints to prevent enumeration and expensive recomputation.
## Troubleshooting Guide
See the detailed troubleshooting section above for common error codes, divergence classification, and evidence auditing steps.

**Section sources**
- [oracle README.md:102-205](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L102-L205)
- [oracle README.md:247-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L247-L384)
- [oracle README.md:458-589](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L458-L589)
- [oracle README.md:777-820](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L777-L820)
- [oracle README.md:911-970](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L911-L970)

## Conclusion
Sigvara’s production model combines UUPS-upgradeable contracts with a robust Oracle service, checker-mode redundancy, and divergence alerting. Testnet deployment is straightforward, while mainnet requires strict role separation, governance controls, and payment-verified attestations. Operators should treat upgrades as high-risk operations, back up Oracle state, monitor health and metrics closely, and maintain independent RPC providers across primary, checker, and watcher components. Governance and upgrade safety are central: only authorized roles can upgrade, and the slashing committee retains the ability to reject bad proposals within the challenge window.
## Appendices

### Governance Processes and Upgrade Safety Mechanisms
- Roles:
  - `UPGRADER_ROLE` authorizes upgrades and, on `main`, the wiring of the stake view, reputation's operator bond registry and the slash beneficiary (on the Arc testnet proxies the admin does that); on mainnet it belongs to a 48 hour timelock. On `main` it also administers itself and the roles that move funds or change an agent's standing (the slasher, committee and staking core roles), so granting one takes the delay.
  - `DEFAULT_ADMIN_ROLE` is the admin Safe on mainnet. On `main` it sets parameters within their floors and ceilings, grants `ORACLE_ROLE` and `GUARDIAN_ROLE`, revokes any role except `UPGRADER_ROLE`, rules on disputed slashes and can veto a pending or disputed one.
  - `STAKING_CORE_ROLE` allows staking actions on identity and reputation.
  - `ORACLE_ROLE` permits proposing scores; when `operatorBond` is set, the oracle must also be admitted and bonded, or be the signer an admitted operator has named.
  - `SLASHING_COMMITTEE_ROLE` initiates and cancels slashes and rejects bad scores within the challenge window. On `main` it does not rule on disputes.
  - `GUARDIAN_ROLE` pauses new inflows for three days at a time, and nothing else.
  - The Arc testnet proxies have run this code since 26 October 2026, but their role administrators were written by the September code, so the admin also grants the slasher, committee and staking core roles there.
- Upgrade safety:
  - `Upgrade.s.sol` validates dependency ordering and implementation slot changes, and refuses a proxy that is not the kind its target names.
  - Post-upgrade, record live implementations and verify with `scripts/record-implementations.mjs --check`, then compare the deployed code with a build (`scripts/check-bytecode.mjs`) and verify the source on the Arc explorer.
- Mainnet readiness:
  - Move admin rights to a Safe and upgrade rights to a timelock with `script/SplitAuthority.s.sol` (rehearsed on a fork of the testnet, not yet run on a live deployment). Its renounce step refuses to run without a fresh passing report from `scripts/check-before-renounce.mjs`.
  - The documented end-to-end testnet slash is done (executed 3 October 2026). The external audit is not.
  - `docs/roadmap.md` is the one list of what comes next and what starts each step ([roadmap](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/roadmap.md)).
  - `docs/launch-checklist.md` opens with "Where this stands", the public list of what is open ([launch-checklist.md:5-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/launch-checklist.md#L5-L43)).

**Section sources**
- [overview.md:686-712](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L686-L712)
- [overview.md:769-782](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L769-L782)
- [Upgrade.s.sol:12-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L12-L70)
- [Upgrade.s.sol:110-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/Upgrade.s.sol#L110-L157)
