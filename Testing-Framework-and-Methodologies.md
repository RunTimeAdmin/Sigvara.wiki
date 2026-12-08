# Testing Framework & Methodologies

<cite>
**Referenced Files in This Document**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)
- [RegistrationHelper.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/helpers/RegistrationHelper.sol)
- [vitest.config.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts)
- [integration.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts)
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [adversarial.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js)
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
This document explains Sigvara’s multi-layered testing approach across Solidity smart contracts, the TypeScript SDK, and the Oracle service. It covers:
- Foundry-based unit, integration, end-to-end, fuzz, and invariant tests for on-chain logic
- Vitest-based TypeScript SDK testing with environment-driven live chain integration
- Oracle service testing including adversarial scenarios and performance validation patterns
- Test organization, naming conventions, fixtures, helper utilities, and best practices

The goal is to make the testing strategy accessible while preserving technical depth for maintainers and contributors.

## Project Structure
Sigvara organizes tests by layer and runtime:
- Solidity tests under test/ using Foundry (Forge), including helpers and invariants
- TypeScript SDK tests under packages/sdk/test/ using Vitest
- Oracle service tests under oracle/ using Node’s built-in test runner

The contract suite has 870 tests in 38 files (each of the 22 invariants counts once), the oracle suite 1700 and the SDK suite 409, in 23 files. All three were counted on 29 November 2026, the oracle tests again on 8 December 2026, and the contract tests again on 7 December 2026. Without a fork URL, 839 of the contract tests run and 31 skip. After `npm run build`, 400 of the SDK tests pass and 9 skip: 8 integration tests that need a live deployment and one check that runs only in CI. Without a build, the 9 built-package tests skip too.

```mermaid
graph TB
subgraph "Solidity Tests"
E2E["E2E Integration<br/>test/E2E.t.sol"]
INV["Fuzz + Invariants<br/>test/StakingInvariant.t.sol"]
HELP["Helpers<br/>test/helpers/RegistrationHelper.sol"]
end
subgraph "TypeScript SDK Tests"
VCFG["Vitest Config<br/>packages/sdk/vitest.config.ts"]
INT["Integration Tests<br/>packages/sdk/test/integration.test.ts"]
end
subgraph "Oracle Service Tests"
PKG["Node Test Runner<br/>oracle/package.json"]
ADV["Adversarial Scoring<br/>oracle/adversarial.test.js"]
end
E2E --> HELP
INV --> HELP
INT --> VCFG
ADV --> PKG
```

**Diagram sources**
- [E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)
- [RegistrationHelper.sol:1-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/helpers/RegistrationHelper.sol#L1-L43)
- [vitest.config.ts:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)
- [integration.test.ts:1-129](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L1-L130)
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [adversarial.test.js:1-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L255)

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [vitest.config.ts:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)

## Core Components
- Foundry configuration defines source/output directories, remappings, optimizer settings, the EVM version (`cancun`, set explicitly), and fuzz profiles. It also configures RPC endpoints for Arc chains used by scripts and tests.
- End-to-end Solidity tests cover the full agent lifecycle: registration, staking, reputation proposal/finalization, slashing, unbonding, and terminal slash outcomes.
- Fuzz and invariant tests drive a handler contract that exercises all reachable transitions and asserts global properties like token conservation and collateralization.
- TypeScript SDK integration tests run against a live EVM deployment when environment variables are present; otherwise they skip automatically.
- Oracle adversarial tests validate scoring robustness against wash rings, sybil behavior, time decay, failure hiding, and flagging impacts.

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)
- [integration.test.ts:1-129](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L1-L130)
- [adversarial.test.js:1-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L255)

## Architecture Overview
The testing architecture spans three layers:

```mermaid
sequenceDiagram
participant Forge as "Foundry (forge test)"
participant Contracts as "On-chain Contracts"
participant Handler as "StakingHandler (fuzz)"
participant TS as "Vitest (SDK tests)"
participant Chain as "Live EVM (Arc testnet)"
participant Node as "Node test runner (Oracle)"
Note over Forge,Contracts : Unit, integration, E2E, fuzz, invariants
Forge->>Contracts : Deploy proxies, roles, mock SVR
Forge->>Contracts : Register, stake, propose, finalize, slash
Forge->>Handler : Execute randomized transitions
Handler-->>Forge : Assert invariants after each step
Note over TS,Chain : Live chain integration
TS->>Chain : Read identity, reputation, verify signatures
Chain-->>TS : On-chain state and events
Note over Node : Adversarial scoring
Node->>Node : Run scoring pipeline with attacker-crafted inputs
Node-->>Node : Validate caps, decay, community impact
```

**Diagram sources**
- [E2E.t.sol:53-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L53-L109)
- [StakingInvariant.t.sol:225-268](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L225-L268)
- [integration.test.ts:49-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L49-L71)
- [adversarial.test.js:59-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L59-L79)

## Detailed Component Analysis

### Foundry Smart Contract Testing Infrastructure
- Configuration and profiles:
  - Default profile sets source, output, libraries, remappings, optimizer, solc version, EVM version, and fuzz runs (1,000).
  - CI profile increases fuzz runs to 5,000 for stricter coverage.
  - RPC endpoints for Arc testnet/mainnet are defined for script/test usage.
  - Five suites fork Arc testnet. `SlashDrillFork.t.sol`, `SlashDrillAdversarialFork.t.sol` and `SigvaraValidatorFork.t.sol` fork it on every run, so they need the `arc_testnet` endpoint to answer. `SplitAuthorityFork.t.sol` and `MoveStakeFork.t.sol` skip their twelve and nineteen tests unless `--fork-url https://rpc.testnet.arc.io` is passed.
- End-to-end tests:
  - Deploy mock ERC20 token and proxy-backed implementations for Identity, Reputation, and Staking.
  - Wire roles between contracts and fund operators.
  - Exercise full lifecycle: register → stake → propose/finalize reputation → slash → claim proceeds → zero reputation.
  - Cover dispute flow, unbonding period enforcement, slash sweeping of queued withdrawals, multiple epochs, and multiple agents.
  - Enforce terminal slash semantics: slashed agents cannot be reactivated or rescored.
- Fuzz and invariants:
  - A handler contract exposes every externally reachable transition with bounded random inputs.
  - The fuzzer targets the handler and asserts invariants such as custody matching obligations, token conservation, slashed agents fully zeroed, burn address monotonicity, disputed agents staying bonded, and active agents being collateralized. The handler rules on disputes as the admin and also drives `expireSlash`, so the lapse path is reachable.
  - `OracleBondInvariantTest` is a second campaign over the operator bond registry. Its seven invariants say that signer mappings stay symmetric, a signer is never also an operator, standing comes only through a bonded Active operator, nobody is left signing for nobody, the active count and custody still add up, a named signer is bound to its operator, and a bonded address is bound to itself. Together the staking and operator bond campaigns hold 14 of the 22 invariants; the score store, the fee registry and the identity registry have campaigns of their own.

```mermaid
flowchart TD
Start(["setUp: deploy mocks, proxies, roles"]) --> Reg["Register agent"]
Reg --> Stake["Deposit stake"]
Stake --> Propose["Propose reputation"]
Propose --> Finalize["Finalize after challenge window"]
Finalize --> Slash["Initiate slash"]
Slash --> Dispute{"Disputed?"}
Dispute --> |Yes| Resolve["Resolve dispute"]
Dispute --> |No| Execute["Execute slash"]
Resolve --> Reinstated["Agent reinstated if resolved"]
Execute --> ZeroRep["Reputation zeroed, stake swept"]
ZeroRep --> End(["End"])
Reinstated --> End
```

**Diagram sources**
- [E2E.t.sol:53-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L53-L109)
- [E2E.t.sol:116-214](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L116-L214)
- [E2E.t.sol:216-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L216-L254)
- [E2E.t.sol:256-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L256-L329)
- [E2E.t.sol:331-359](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L331-L359)

**Section sources**
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)

#### Helper Utilities and Fixtures
- RegistrationHelper abstracts signing and registration so tests can create agents without repeating signature ceremony code.
- It computes the registration digest, signs it with the agent key, and submits the registration call on behalf of the operator.
- `StackFixture` (`test/helpers/StackFixture.sol`) deploys the three registries behind proxies wired the way the deploy scripts wire them, a funded operator, and a `SigvaraReader` pointed at them. `SigvaraReader.t.sol`, `GatedMarketplace.t.sol`, `InflowGuard.t.sol`, `OperatorCustody.t.sol` and `SmartWalletAgent.t.sol` use it instead of each carrying its own copy of that setup.

```mermaid
sequenceDiagram
participant Test as "Test Contract"
participant Helper as "RegistrationHelper"
participant Identity as "SigvaraIdentity"
Test->>Helper : registerSigned(identity, operator, agentPk, pubKey)
Helper->>Helper : signRegistration(...)
Helper->>Identity : registerAgent(agentAddress, pubKey, sig)
Identity-->>Helper : didHash
Helper-->>Test : didHash
```

**Diagram sources**
- [RegistrationHelper.sol:13-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/helpers/RegistrationHelper.sol#L13-L42)

**Section sources**
- [RegistrationHelper.sol:1-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/helpers/RegistrationHelper.sol#L1-L43)

### TypeScript SDK Testing Strategy with Vitest
- Vitest configuration enables globals and node environment for tests.
- The unit suites need no chain: the verifier's and the gate's contract reads are stubbed, and `ethers.Contract` is replaced by a fake for `registerAgent` and `depositStake`. The 8 integration tests are the only ones that need a live deployment.
- Integration tests:
  - Require environment variables for RPC URL, addresses, and operator private key.
  - Skip automatically when required env vars are missing, preventing CI blockage.
  - Initialize verifier with chain ID and contract addresses.
  - Register an agent once per suite and then exercise identity queries, DID document building, challenge-response verification, and reputation checks.

```mermaid
sequenceDiagram
participant VT as "Vitest"
participant SDK as "@sigvara/protocol-sdk"
participant Provider as "ethers JsonRpcProvider"
participant Chain as "Arc Testnet"
VT->>SDK : new SigvaraVerifier({ rpcUrl, addresses, chainId })
VT->>Provider : connect to RPC_URL
VT->>Chain : registerAgent(operator, agentAddress, pubKey)
VT->>SDK : verifySignature(agentDid, payload, signature, maxAge, audience)
Chain-->>SDK : on-chain verification result
SDK-->>VT : boolean
```

**Diagram sources**
- [vitest.config.ts:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)
- [integration.test.ts:49-71](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L49-L71)
- [integration.test.ts:92-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L92-L106)

**Section sources**
- [vitest.config.ts:1-8](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)
- [integration.test.ts:1-129](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L1-L130)

### Oracle Service Testing Approach
- Node test runner is configured via package.json scripts (`npm test` runs `node --test`).
- Adversarial tests:
  - Feed attacker-crafted payment sets into the real scoring pipeline without stubs.
  - Validate per-payer caps, wash ring ceilings, sybil bootstrap resistance, tenure decay, abandonment decay, failure reporting bounds, and flagging damage limits.
  - Measure how many wallets and what durations affect scores, ensuring economic assumptions hold.

```mermaid
flowchart TD
Inputs["Attacker-crafted payments"] --> Pipeline["payments.* + computeScore"]
Pipeline --> Metrics["feeScore, successScore, ageScore,<br/>communityScore, propagationScore, total"]
Metrics --> Checks{"Caps and invariants hold?"}
Checks --> |Yes| Pass["Pass"]
Checks --> |No| Fail["Fail regression"]
```

**Diagram sources**
- [package.json:6-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L6-L9)
- [adversarial.test.js:59-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L59-L79)
- [adversarial.test.js:96-150](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L150)
- [adversarial.test.js:157-194](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L157-L194)
- [adversarial.test.js:200-219](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L200-L219)
- [adversarial.test.js:225-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L225-L255)

**Section sources**
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [adversarial.test.js:1-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L255)

## Dependency Analysis
Testing dependencies and relationships:
- Solidity tests depend on Foundry stdlib, OpenZeppelin contracts, and project contracts.
- E2E tests depend on RegistrationHelper for signing and registration.
- Invariant tests depend on a handler contract that encapsulates all transitions and accounting.
- TypeScript SDK tests depend on ethers and tweetnacl for provider interaction and cryptography.
- Oracle tests depend on internal modules for payments, scoring, and configuration.

```mermaid
graph LR
Forge["Foundry"] --> E2E["E2E.t.sol"]
Forge --> INV["StakingInvariant.t.sol"]
E2E --> HELP["RegistrationHelper.sol"]
INV --> HELP
TS["Vitest"] --> INT["integration.test.ts"]
Node["Node test runner"] --> ADV["adversarial.test.js"]
```

**Diagram sources**
- [E2E.t.sol:1-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L1-L12)
- [StakingInvariant.t.sol:1-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L1-L12)
- [integration.test.ts:18-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L18-L29)
- [adversarial.test.js:31-34](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L31-L34)

**Section sources**
- [E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)
- [integration.test.ts:1-129](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L1-L130)
- [adversarial.test.js:1-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L255)

## Performance Considerations
- Foundry fuzz profiles:
  - Default fuzz runs set to a moderate level for local iteration.
  - CI fuzz runs increased to strengthen coverage and catch edge cases.
- Oracle adversarial tests:
  - Use realistic payment volumes and time spans to measure scoring behavior under stress.
  - Ensure caps and decay functions remain efficient and bounded.

Recommendations:
- Keep fuzz runs proportional to CI budget; use targeted fuzz for hot paths.
- For Oracle scoring, batch payment processing and avoid unnecessary recomputation in hot loops.
- Profile SDK integration tests to ensure RPC calls do not dominate runtime; cache static reads where safe.
## Troubleshooting Guide
Common issues and resolutions:
- Foundry setup:
  - Verify remappings and solc version match foundry.toml.
  - Ensure deployments directory permissions allow read-write for scripts/tests.
- E2E tests:
  - If role grants fail, confirm admin prank context and correct role constants.
  - If slash disputes behave unexpectedly, check challenge windows and warp timestamps.
- TypeScript SDK integration tests:
  - Missing environment variables cause tests to skip; set SIGVARA_RPC_URL, addresses, and operator key.
  - Network errors: verify RPC_URL and chain ID; adjust timeouts if necessary.
- Oracle adversarial tests:
  - If scoring caps appear violated, inspect payerScores and externalScore inputs.
  - Ensure half-life and feeUnit configuration matches expected units.

**Section sources**
- [foundry.toml:17-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L17-L27)
- [E2E.t.sol:97-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L97-L109)
- [E2E.t.sol:163-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L163-L169)
- [integration.test.ts:31-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L31-L41)
- [adversarial.test.js:40-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L40-L43)

## Conclusion
Sigvara’s testing framework combines rigorous Foundry-based Solidity tests (unit, integration, E2E, fuzz, invariants), environment-driven TypeScript SDK integration tests, and adversarial Oracle scoring tests. Together, they validate functional correctness, economic security, and resilience against attack vectors. Following the documented organization, naming conventions, and helper patterns will keep suites maintainable and effective.
## Appendices

### Writing Effective Tests: Patterns and Examples
- Solidity E2E pattern:
  - Deploy mock token and proxy-backed contracts.
  - Wire roles and fund operators.
  - Exercise lifecycle steps with explicit assertions at each phase.
  - Cover dispute, unbonding, slash sweep, multiple epochs, and multiple agents.
- Invariant pattern:
  - Build a handler exposing all transitions.
  - Seed initial state deterministically.
  - Assert conservation, collateralization, and terminal-state properties after fuzzing.
- TypeScript SDK pattern:
  - Gate tests behind environment variables.
  - Initialize verifier and provider once per suite.
  - Test identity, challenge-response, DID document, and reputation thresholds.
- Oracle adversarial pattern:
  - Construct attacker-crafted payment sets mirroring production pipelines.
  - Validate caps, decay, community flags, and bootstrap resistance.

**Section sources**
- [E2E.t.sol:53-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L53-L109)
- [E2E.t.sol:116-506](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L116-L506)
- [StakingInvariant.t.sol:225-268](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L225-L268)
- [StakingInvariant.t.sol:271-377](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol#L271-L377)
- [integration.test.ts:49-129](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L49-L129)
- [adversarial.test.js:96-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L255)

### Test Organization and Naming Conventions
- Solidity:
  - Place E2E tests in test/E2E.t.sol and invariants in test/StakingInvariant.t.sol.
  - Share common signing and registration logic in test/helpers/.
  - Name test functions with descriptive prefixes indicating scenario and outcome.
- TypeScript SDK:
  - Group related tests in dedicated files under packages/sdk/test/.
  - Use describe blocks for feature areas (identity, challenge-response, DID, reputation).
- Oracle:
  - Keep adversarial scenarios in oracle/adversarial.test.js with clear comments describing economic assumptions.

**Section sources**
- [E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [StakingInvariant.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/StakingInvariant.t.sol)
- [integration.test.ts:73-129](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L73-L129)
- [adversarial.test.js:1-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L255)

### Best Practices for Maintainable Test Suites
- Isolate setup and teardown; reuse helpers for repeated operations.
- Prefer deterministic fixtures and bounded fuzz ranges.
- Gate external dependencies behind environment variables and skip gracefully.
- Document economic assumptions and expected bounds in adversarial tests.
- Keep assertions granular to pinpoint failures quickly.
