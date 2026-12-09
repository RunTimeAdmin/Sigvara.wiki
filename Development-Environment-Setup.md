# Development Environment Setup

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [oracle/package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [packages/sdk/package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json)
- [docs/quickstart.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md)
- [docs/arc.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md)
- [oracle/README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md)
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
This document explains how to set up a complete Sigvara development environment. It covers:
- Installing and configuring the Foundry toolchain for Solidity contracts
- Installing Node.js and project dependencies for the Oracle service and TypeScript SDK
- Understanding key directories such as `src/`, `oracle/`, `packages/sdk/`, and `test/`
- Explaining configuration files including `foundry.toml`, package scripts, and environment variables
- Running initial builds and tests
- Verifying that your local setup is correct
- Troubleshooting common issues across Windows, macOS, and Linux

Sigvara is an on-chain reputation and staking layer built on top of ERC-8004 identity. The repository contains:
- Solidity contracts under `src/`
- Foundry scripts under `script/`
- Oracle service under `oracle/`
- TypeScript SDK under `packages/sdk/`
- Tests under `test/` and per-package test folders
- Documentation under `docs/`

The repository’s own README provides the high-level contract setup commands and describes the protocol architecture, while the Arc deployment guide and quickstart provide chain-specific details and environment variable examples.

**Section sources**
- [overview.md:1-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L1-L18)
- [overview.md:557-578](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L578)

## Project Structure
At a high level, the repository is organized by responsibility:

| Directory | Purpose | What you will work with here |
|---|---|---|
| `src/` | Solidity contracts | Reputation, staking, identity, oracle bond, token, and epoch fees, plus the stateless `SigvaraReader` and the shared `InflowGuard` and `TimelockedGrants` contracts |
| `script/` | Foundry deployment and upgrade scripts | Deploy, upgrade, split authority, deploy the reader, and other on-chain operations |
| `scripts/` | Repository checks and tools | `fetch-deps.sh` (Solidity dependencies), `check-docs.mjs`, `check-headers.mjs`, `check-evidence-fixture.mjs`, and the chain and deployment helpers |
| `examples/` | Worked examples | The MCP-gated tool (`mcp-gated-tool/`) and a gated marketplace contract (`gated-marketplace/`) |
| `test/` | Foundry-based contract tests | Unit, fuzz, invariant, E2E, and upgrade tests |
| `oracle/` | Node.js reputation oracle | Epoch scoring, attestations, evidence, metrics, and HTTP endpoints |
| `packages/sdk/` | TypeScript SDK | Agent identity, reputation, challenge-response authentication, and verifier utilities |
| `docs/` | Protocol and developer documentation | Architecture, quickstart, Arc deployment, token model, and security notes |
| `site/` | Website assets and pages | Public site, docs, demo pages, the read-only explorer (agents, operators, slashes), the score epochs and simulation pages, and client-side code |
| `sim/` | Testnet simulation | A labelled simulation in two batches. The first ran 20 agents, 40 customers, a Sybil ring and two slashes on Arc testnet for four weeks, from 2 to 30 November 2026. The second (`sim/src/batch2/`, from 11 November to 9 December 2026) ran 22 agents on Arc and Base Sepolia, to drive Base payments through x402's public testnet facilitator, a change of operator, a bond withdrawn and returned, outcomes through CounterAudit, payer-reported negatives and refunds from 14 November, and ERC-8004 reviews; see `docs/simulation.md`. Its runner records a payment as done once it is sent, so a later tick does not pay it again (a payment whose transfer call failed after the transaction reached the chain is not recorded and can be sent again within its hour, which happened twice in the first batch), checks the pause file before each action, and moves a slash found `Disputed` on chain to the admin's ruling in its manual steps file ([run.mjs:139-142](https://github.com/RunTimeAdmin/Sigvara/blob/main/sim/src/run.mjs#L139-L142), [run.mjs:185-188](https://github.com/RunTimeAdmin/Sigvara/blob/main/sim/src/run.mjs#L185-L188), [run.mjs:247-249](https://github.com/RunTimeAdmin/Sigvara/blob/main/sim/src/run.mjs#L247-L249)) |
| `deployments/` | Live deployment artifacts | Chain ID-specific JSON files with proxy addresses and implementation history, and `5042002.simulation.json`, every address either batch of the testnet simulation controls |
| `deploy/` | Docker Compose files | One per service. The `.vps.yml` files are the ones the hosts run, from their own copies |
| `docs/archive/` | Historical material | The out-of-build token-launch contracts and docs, and the original build document |

```mermaid
graph TB
Root["Repository Root"] --> Src["src/ — Solidity contracts"]
Root --> Script["script/ — Foundry deploy/upgrade scripts"]
Root --> Test["test/ — Foundry contract tests"]
Root --> Oracle["oracle/ — Node.js reputation oracle"]
Root --> Sdk["packages/sdk/ — TypeScript SDK"]
Root --> Docs["docs/ — Protocol and developer guides"]
Root --> Site["site/ — Website assets"]
Root --> Deployments["deployments/ — On-chain deployment artifacts"]
```

**Diagram sources**
- [overview.md:144-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L144-L158)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)

**Section sources**
- [overview.md:144-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L144-L158)
- [overview.md:557-592](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L592)

## Core Components
This section summarizes the main components you will interact with during setup.

### Solidity Contracts (`src/`)
The core protocol contracts include:
- Computed reputation anchor
- Staked accountability and slashing logic
- Identity registry used today
- Oracle bond registry
- Token and epoch fee contracts

These contracts are compiled and tested with Foundry. The repository’s README documents the basic Foundry workflow: install dependencies, build, and run tests.

**Section sources**
- [overview.md:144-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L144-L158)
- [overview.md:557-578](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L578)

### Oracle Service (`oracle/`)
The Oracle is a Node.js service that:
- Scans registered agents
- Computes a six-factor score from payment-verified attestations and watchdog signals
- Proposes scores on-chain along with a Merkle root over the evidence
- Exposes health, metrics, attestation, flag, evidence, and badge endpoints

Its `package.json` declares Node.js 18 or newer, `dotenv`, and `ethers`. The Oracle README provides a quick start, Docker deployment guidance, API behavior, environment variables, and production checklist items.

**Section sources**
- [oracle/package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [oracle/README.md:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1-L31)
- [oracle/README.md:972-1106](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1106)

### TypeScript SDK (`packages/sdk/`)
The SDK provides:
- Agent identity management
- Reputation queries
- Challenge-response authentication
- On-chain registration helpers

Its `package.json` defines build, test, and typecheck scripts, a `prepublishOnly` hook that builds the package and runs the tests before a release, and depends on `ethers` and `tweetnacl`. The README shows how to install and use the SDK for gating, agent-to-agent verification, registration, and DID resolution.

**Section sources**
- [packages/sdk/package.json:1-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L55)
- [overview.md:442-554](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L442-L554)

### Tests (`test/` and per-package tests)
Foundry tests cover unit, fuzz, invariant, E2E, and upgrade scenarios. The Oracle has its own Node.js test suite, and the SDK uses Vitest. The README lists the default commands for running each suite.

**Section sources**
- [overview.md:580-684](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L580-L684)

## Architecture Overview
For development setup purposes, think of Sigvara as three layers:

1. **On-chain layer**: Solidity contracts manage identity, reputation, staking, bonds, and fees.
2. **Off-chain oracle layer**: A Node.js service reads chain data, verifies payments, computes scores, and proposes updates.
3. **Client layer**: Applications and agents use the TypeScript SDK to register agents, verify identities, and check reputation thresholds.

```mermaid
graph TB
Client["Client / Agent App"] --> Sdk["@sigvara/protocol-sdk"]
Sdk --> Contracts["Solidity Contracts<br/>Identity, Reputation, Staking, Oracle Bond"]
Client --> Oracle["Oracle Service<br/>Node.js"]
Oracle --> Contracts
Oracle --> Rpc["Chain RPC Endpoint"]
```

**Diagram sources**
- [overview.md:104-140](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L140)
- [overview.md:442-554](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L442-L554)
- [oracle/README.md:1-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1-L14)

## Detailed Component Analysis

### Foundry Toolchain and Contract Build Configuration
Foundry is required to compile, script, and test the Solidity contracts. The repository’s README gives the minimal workflow: clone, install dependencies, build, and run tests.

Key configuration lives in `foundry.toml`:
- Source directory is `src/`
- Output directory is `out/`
- Libraries are resolved from `lib/`
- Remappings point to OpenZeppelin contracts and Forge std
- Optimizer is enabled with a configured number of runs
- Solidity compiler version is pinned, and so is the EVM version (`cancun`)
- Fuzz profiles define default and CI iteration counts
- RPC endpoints for Arc testnet and Arc mainnet are defined

```mermaid
flowchart TD
Start(["Developer runs Foundry command"]) --> ReadConfig["Read foundry.toml"]
ReadConfig --> ResolveLibs["Resolve lib/ and remappings"]
ResolveLibs --> Compile["Compile src/ contracts"]
Compile --> RunTests["Run forge test"]
RunTests --> Result{"Tests pass?"}
Result --> |Yes| Ready["Contracts ready for scripting or deployment"]
Result --> |No| Debug["Inspect failing test and re-run"]
```

**Diagram sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [overview.md:557-578](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L578)

**Section sources**
- [overview.md:557-578](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L578)
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)

### Node.js Requirements and Package Scripts
The Oracle and SDK are Node.js projects with different responsibilities:

| Package | Main purpose | Node.js requirement | Key scripts |
|---|---|---:|---|
| `oracle/` | Reputation oracle service | 18+ | `start`, `test` |
| `packages/sdk/` | TypeScript SDK for clients | Not declared in `package.json`; the SDK README says Node 18 or newer, and CI runs Node 24 | `build`, `test`, `typecheck`, `prepublishOnly` |

The Oracle requires `dotenv` and `ethers`. The SDK depends on `ethers` and `tweetnacl`, and uses TypeScript and Vitest for building and testing.

**Section sources**
- [oracle/package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [packages/sdk/package.json:1-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L55)

### Environment Variables and Configuration
There are two major configuration surfaces:

#### Oracle Environment Variables
The Oracle README documents required, recommended, optional, payment verification, and payment scan pull variables. At minimum, you need:
- `RPC_URL`
- `ORACLE_PRIVATE_KEY` (or `ORACLE_PRIVATE_KEY_FILE`, a path to a file holding the key; setting both stops the process)
- `IDENTITY_ADDRESS`
- `REPUTATION_ADDRESS`

Production also recommends:
- `ORACLE_ADMIN_TOKEN`
- `ORACLE_STATE_PATH`
- `EXPECTED_CHAIN_ID`
- `ATTEST_COOLDOWN_MS`

Every numeric setting is checked before anything starts. A value that is set and is not a plain number in range stops the process, with every offending setting named.

Payment verification and scanning add many more variables, including `PAYMENT_VERIFICATION`, `PAYMENT_ASSET`, `PAYMENT_MIN_AMOUNT`, `PAYMENT_SCAN_ENABLED`, and others.

#### Quickstart and SDK Environment Variables
The quickstart shows example `.env` values for operator private key, RPC URL, and contract addresses. The Arc guide shows how to set SDK integration test environment variables such as `SIGVARA_RPC_URL`, `SIGVARA_CHAIN_ID`, and the contract addresses.

```mermaid
flowchart TD
EnvStart["Set environment variables"] --> OracleEnv["Oracle .env"]
EnvStart --> SdkEnv["SDK integration test env"]
OracleEnv --> Required["Required: RPC_URL, ORACLE_PRIVATE_KEY,<br/>IDENTITY_ADDRESS, REPUTATION_ADDRESS"]
OracleEnv --> Optional["Optional: PAYMENT_VERIFICATION,<br/>PAYMENT_SCAN_ENABLED, etc."]
SdkEnv --> TestVars["SIGVARA_RPC_URL, SIGVARA_CHAIN_ID,<br/>contract addresses, operator key"]
Required --> RunOracle["Run oracle service"]
Optional --> RunOracle
TestVars --> RunSdkTests["Run SDK integration tests"]
```

**Diagram sources**
- [oracle/README.md:972-1106](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1106)
- [docs/quickstart.md:17-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L17-L32)
- [docs/arc.md:245-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L245-L277)

**Section sources**
- [oracle/README.md:972-1106](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L1106)
- [docs/quickstart.md:17-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L17-L32)
- [docs/arc.md:245-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L245-L277)

### Step-by-Step Local Development Setup
Follow these steps to get a working local development environment.

#### Step 1: Install Foundry
Install Foundry so you can use `forge` and `cast`. The repository’s README states that Foundry is required for the contracts. CI pins it to v1.9.0 ([ci.yml:29-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/.github/workflows/ci.yml#L29-L32)).

#### Step 2: Clone and Initialize Dependencies
Clone the repository and fetch the Solidity dependencies with `sh scripts/fetch-deps.sh`. It fetches OpenZeppelin (v5.6.1) and forge-std, each by commit, into `lib/`, which is gitignored; the repository has no submodules and no `forge install` step.

#### Step 3: Build the Contracts
Run the Foundry build command. This compiles the Solidity contracts using the settings in `foundry.toml`.

#### Step 4: Run Contract Tests
Run the full Foundry test suite. For higher-intensity fuzzing, use the CI profile. Everything runs offline except five fork suites: `SlashDrillFork.t.sol`, `SlashDrillAdversarialFork.t.sol` and `SigvaraValidatorFork.t.sol` fork Arc testnet on every run, so they need the `arc_testnet` endpoint in `foundry.toml` to answer, and `SplitAuthorityFork.t.sol` and `MoveStakeFork.t.sol` skip their twelve and nineteen tests unless you pass `--fork-url https://rpc.testnet.arc.io`. Without a fork URL, 839 of the 870 contract tests run and 31 skip (as of 7 December 2026).

#### Step 5: Set Up Node.js
Use Node.js 18 or newer. The Oracle explicitly requires Node 18+.

#### Step 6: Install Oracle Dependencies
Navigate to `oracle/` and install dependencies.

#### Step 7: Configure the Oracle
Copy the Oracle environment template and configure it with your RPC URL, private key, and contract addresses. The Oracle README explains required and optional variables.

#### Step 8: Run the Oracle Locally
Start the Oracle service locally. You can also use Docker if you prefer containerized operation.

#### Step 9: Install and Build the SDK
Navigate to `packages/sdk/` and install dependencies. Use the SDK’s build script to compile TypeScript output.

#### Step 10: Run SDK Tests
Run the SDK test suite with Vitest.

#### Step 11: Verify the Environment
- Confirm `forge build` succeeds
- Confirm `forge test` passes
- Confirm the Oracle starts without missing required variables
- Confirm the Oracle tests pass
- Confirm the SDK builds and tests pass

**Section sources**
- [overview.md:557-578](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L578)
- [oracle/README.md:16-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L16-L31)
- [oracle/package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [packages/sdk/package.json:1-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L55)

## Dependency Analysis
This section maps the most important development-time dependencies.

```mermaid
graph LR
Dev["Developer Machine"] --> Foundry["Foundry<br/>forge, cast"]
Dev --> Node["Node.js >= 18"]
Foundry --> Contracts["src/ Solidity contracts"]
Foundry --> Scripts["script/ Foundry scripts"]
Foundry --> Tests["test/ Foundry tests"]
Node --> Oracle["oracle/ Node.js oracle"]
Node --> Sdk["packages/sdk/ TypeScript SDK"]
Oracle --> Ethers["ethers"]
Oracle --> Dotenv["dotenv"]
Sdk --> Ethers2["ethers"]
Sdk --> Nacl["tweetnacl"]
Sdk --> Tsc["typescript"]
Sdk --> Vitest["vitest"]
```

**Diagram sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [oracle/package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [packages/sdk/package.json:1-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L55)

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [oracle/package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [packages/sdk/package.json:1-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L55)

## Performance Considerations
For local development, performance considerations are mostly about toolchain speed and test scope:

- Foundry caching makes repeated builds faster after the first compilation.
- Default Foundry tests run quickly against an in-memory EVM.
- The CI fuzz profile increases iterations, which is useful for deeper checks but slower locally.
- The Oracle’s `/evidence` endpoint rebuilds Merkle trees and can be expensive; rate limiting protects it in production.
- SDK tests run through Vitest and should be fast unless they hit live chains.

When tuning your workflow:
- Use normal `forge test` for quick feedback.
- Use the CI profile when investigating fuzz failures.
- Avoid running live integration tests unless you have the required wallet funds and RPC access.
## Troubleshooting Guide

### Foundry Installation or Version Issues
- If `forge` is not recognized, ensure Foundry was installed and added to your system PATH.
- If a result differs from CI, compare `forge --version` with the v1.9.0 CI pins.
- If tests fail due to compiler or library issues, confirm that `sh scripts/fetch-deps.sh` ran successfully and that `lib/` contains the expected dependencies. If a directory under `lib/` is at another commit the script stops and says so; it never deletes anything, so remove that directory and run it again.
- If deployment scripts fail at fee estimation on Arc, the Arc guide mentions retrying with legacy mode.

**Section sources**
- [overview.md:557-578](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L578)
- [docs/arc.md:36-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L36-L44)

### Node.js Version Problems
- The Oracle requires Node.js 18 or newer. If you see engine-related errors, switch to a compatible Node.js version.
- If the Oracle fails to load environment variables, ensure `dotenv` is installed and the `.env` file exists with the required keys.

**Section sources**
- [oracle/package.json:14-16](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L14-L16)
- [oracle/README.md:16-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L16-L31)

### Missing Environment Variables
Common symptoms include runtime errors when connecting to the chain, inability to sign transactions, or the Oracle refusing to start.

Checklist:
- Oracle: `RPC_URL`, `ORACLE_PRIVATE_KEY`, `IDENTITY_ADDRESS`, `REPUTATION_ADDRESS`
- Quickstart: `OPERATOR_PRIVATE_KEY`, `RPC_URL`, and contract addresses
- SDK integration tests: `SIGVARA_RPC_URL`, `SIGVARA_CHAIN_ID`, and contract addresses

**Section sources**
- [oracle/README.md:972-983](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L972-L983)
- [docs/quickstart.md:17-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L17-L32)
- [docs/arc.md:245-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L245-L277)

### Oracle State Persistence
If the Oracle appears to lose attestations or flags after restarts, check the state path configuration and volume mount. The Oracle README warns that only certain state can be recovered by rescanning, and attestation state may require re-submission. Before each save the file it replaces is kept as `<state>.bak`. If the state file cannot be read, the oracle starts from the `.bak` and `/health` reports `stateSource: "backup"`; with no usable backup it stops and says why instead of starting empty.

**Section sources**
- [oracle/README.md:40-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L40-L47)
- [oracle/README.md:984-992](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L984-L992)

### Payment Verification Misconfiguration
If attestations are rejected unexpectedly, verify:
- `PAYMENT_VERIFICATION` mode
- `PAYMENT_ASSET` address
- Minimum amount and confirmation settings
- Whether the settlement transaction actually transfers to the agent’s address

**Section sources**
- [oracle/README.md:1032-1055](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L1032-L1055)

### SDK Build or Type Errors
If the SDK build fails:
- Ensure TypeScript and Vitest are installed via the package manager.
- Run the typecheck script to catch type errors before building.
- Confirm that the SDK’s source files compile into the expected `dist/` output.

**Section sources**
- [packages/sdk/package.json:15-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L15-L29)

### Arc-Specific Issues
Arc uses USDC as native gas, which differs from typical Ethereum setups. Keep these points in mind:
- Fund the deployer/operator wallet with Arc testnet USDC.
- Be aware that fee estimation may require legacy mode in some cases.
- Do not add unsupported Etherscan-style entries until Foundry supports the chain metadata.

**Section sources**
- [docs/arc.md:20-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L20-L44)

## Conclusion
You now have a complete view of how to set up Sigvara locally:
- Use Foundry for Solidity contracts, scripts, and tests
- Use Node.js 18+ for the Oracle and SDK
- Configure `foundry.toml`, Oracle environment variables, and SDK integration test variables
- Build and test all layers: contracts, Oracle, and SDK
- Use the troubleshooting sections to resolve common platform, dependency, and configuration issues

Once the environment is verified, you can proceed to local development, testing, and, if needed, deployment to Arc testnet following the dedicated deployment and quickstart guides.
## Appendices

### Appendix A: Recommended Development Workflow
1. Install Foundry and Node.js
2. Clone the repository
3. Fetch the Solidity dependencies (`sh scripts/fetch-deps.sh`)
4. Build contracts
5. Run contract tests
6. Install Oracle dependencies and configure `.env`
7. Run Oracle tests
8. Start the Oracle locally
9. Install SDK dependencies
10. Build and test the SDK
11. Optionally run SDK integration tests against Arc testnet with the documented environment variables

**Section sources**
- [overview.md:557-592](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L557-L592)
- [oracle/README.md:16-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/README.md#L16-L31)
- [docs/arc.md:245-277](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/arc.md#L245-L277)
