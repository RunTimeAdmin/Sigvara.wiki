# Testing Best Practices & Guidelines

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [foundry.toml](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml)
- [E2E.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol)
- [SigvaraIdentity.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol)
- [adversarial.test.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js)
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [integration.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts)
- [vitest.config.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts)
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
This document establishes testing best practices and guidelines for the Sigvara project across Solidity, TypeScript, and JavaScript layers. It codifies naming conventions, test organization, fixture management, shared utilities, security-focused testing, maintainability rules, coverage expectations, CI strategies, performance benchmarking, assertion patterns, debugging techniques, test data lifecycle, environment variable handling, and CI/CD integration. The guidance is grounded in the repository’s existing test suites and configuration.

## Project Structure
The repository uses a layered testing approach:
- Solidity tests under `test/` using Foundry (unit, fuzz, invariant, E2E).
- Oracle Node.js tests under `oracle/` using Node’s built-in test runner.
- TypeScript SDK tests under `packages/sdk/test/` using Vitest.

```mermaid
graph TB
subgraph "Solidity"
T1["test/E2E.t.sol"]
T2["test/SigvaraIdentity.t.sol"]
F["foundry.toml"]
end
subgraph "Oracle JS"
O1["oracle/adversarial.test.js"]
OP["oracle/package.json"]
end
subgraph "SDK TS"
S1["packages/sdk/test/integration.test.ts"]
VC["packages/sdk/vitest.config.ts"]
end
F --> T1
F --> T2
OP --> O1
VC --> S1
```

**Diagram sources**
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L1-L30)
- [E2E.t.sol:1-510](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L1-L510)
- [SigvaraIdentity.t.sol:1-848](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L1-L848)
- [adversarial.test.js:1-255](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L255)
- [package.json:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L20)
- [integration.test.ts:1-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L1-L123)
- [vitest.config.ts:1-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)

**Section sources**
- [README.md:486-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L486-L557)
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L1-L30)
- [package.json:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L20)
- [vitest.config.ts:1-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)

## Core Components
- Foundry test harness with default and CI profiles, fuzz runs, and RPC endpoints.
- End-to-end Solidity suite covering full agent lifecycle, slash dispute, reputation challenge, unbonding, and multi-agent isolation.
- Unit suite for identity contract including operator transfer, key rotation, status transitions, storage layout pinning, and access control.
- Oracle adversarial scoring tests validating economic resistance to wash rings, sybil payers, decay, and flagging.
- SDK integration tests that optionally run against a live chain when environment variables are present.

**Section sources**
- [foundry.toml:16-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L16-L20)
- [E2E.t.sol:13-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L13-L109)
- [SigvaraIdentity.t.sol:27-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L27-L50)
- [adversarial.test.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L29)
- [integration.test.ts:1-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L1-L41)

## Architecture Overview
Testing architecture spans three layers with clear separation of concerns:
- Solidity layer: deterministic in-memory EVM execution, fuzzing, and invariant checks.
- Oracle layer: pure function and pipeline validation with adversarial inputs.
- SDK layer: optional live-chain integration guarded by environment variables.

```mermaid
graph TB
A["Foundry Tests<br/>Unit/Fuzz/Invariant/E2E"]
B["Oracle Tests<br/>Adversarial Scoring"]
C["SDK Tests<br/>Vitest Integration"]
D["Contracts<br/>Identity/Staking/Reputation"]
E["Chain<br/>Arc Testnet (optional)"]
A --> D
B --> D
C --> E
C -.-> D
```
## Detailed Component Analysis

### Solidity Testing Patterns
- Naming conventions:
  - Test files mirror contracts: `SigvaraIdentity.t.sol`, `SigvaraStaking.t.sol`, etc.
  - Test functions use descriptive `test_` prefixes and state changes: `test_updateStatus_reverts_returningToActiveWithoutCollateral`.
  - Fuzz tests use `testFuzz_` prefix: `testFuzz_computeDidHash_unique`.
- Organization:
  - Shared helpers under `test/helpers/RegistrationHelper.sol`.
  - E2E suite in `test/E2E.t.sol` orchestrates multiple contracts and roles.
  - Invariant tests target staking/identity safety properties.
- Fixture management:
  - Contracts deployed in `setUp()` with proxies and role wiring.
  - Mock token `MockSVR` used for stake flows.
- Assertions:
  - Explicit revert selectors via `abi.encodeWithSelector`.
  - State assertions on identity status, stake balances, and reputation totals.
- Security focus:
  - Collateral checks before reactivation.
  - Slash immutability and terminal state enforcement.
  - Operator transfer integrity and index consistency.

```mermaid
flowchart TD
Start(["Test Entry"]) --> Setup["Deploy Proxies + Roles"]
Setup --> Act["Call Contract Function"]
Act --> AssertState{"Assert State"}
AssertState --> |Pass| Next["Next Scenario"]
AssertState --> |Fail| RevertCheck["Verify Expected Revert"]
RevertCheck --> Next
Next --> End(["Exit"])
```

**Diagram sources**
- [E2E.t.sol:53-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L53-L109)
- [SigvaraIdentity.t.sol:41-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L41-L50)

**Section sources**
- [E2E.t.sol:13-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L13-L109)
- [SigvaraIdentity.t.sol:52-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L52-L139)
- [SigvaraIdentity.t.sol:145-376](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L145-L376)
- [SigvaraIdentity.t.sol:409-555](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L409-L555)
- [SigvaraIdentity.t.sol:565-732](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L565-L732)
- [SigvaraIdentity.t.sol:778-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L778-L800)

### Oracle Adversarial Testing
- Purpose: Validate scoring resilience against wash rings, sybil payers, time decay, and flagging.
- Approach: Feed attacker-crafted payment sets through real scoring pipeline without stubs.
- Key scenarios:
  - Single-payer cap enforcement.
  - Wash ring ceiling bounds.
  - Zero-scored counterparties cannot inflate caps or propagation.
  - Tenure rewards elapsed activity; abandoned farms decay.
  - Flag damage bounded to community factor.

```mermaid
sequenceDiagram
participant T as "adversarial.test.js"
participant P as "payments module"
participant S as "scoring.computeScore"
T->>P : build events (wash ring / dust / flags)
P-->>T : grouped payments + metrics
T->>S : computeScore(measuredInputs)
S-->>T : score breakdown
T->>T : assert caps, decay, bounds
```

**Diagram sources**
- [adversarial.test.js:45-79](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L45-L79)
- [adversarial.test.js:96-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L149)
- [adversarial.test.js:156-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L156-L193)
- [adversarial.test.js:199-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L199-L218)
- [adversarial.test.js:224-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L224-L254)

**Section sources**
- [adversarial.test.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L29)
- [adversarial.test.js:96-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L149)
- [adversarial.test.js:156-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L156-L193)
- [adversarial.test.js:199-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L199-L254)

### SDK Integration Testing
- Optional execution: Skips when required environment variables are absent.
- Live-chain operations: Registers an agent, verifies signatures, builds DID documents, and checks reputation thresholds.
- Environment variables:
  - `SIGVARA_RPC_URL`, `SIGVARA_CHAIN_ID`, `SIGVARA_IDENTITY_ADDRESS`, `SIGVARA_REPUTATION_ADDRESS`, `SIGVARA_STAKING_ADDRESS`, `SIGVARA_OPERATOR_PRIVATE_KEY`.

```mermaid
sequenceDiagram
participant V as "integration.test.ts"
participant E as "ethers provider/wallet"
participant I as "Identity contract"
participant R as "Reputation contract"
V->>V : read env vars
V->>E : connect to RPC
V->>I : registerAgent(...)
V->>R : verifySignature(...)
V->>R : meetsThreshold(...)
V-->>V : assert outcomes
```

**Diagram sources**
- [integration.test.ts:31-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L31-L68)
- [integration.test.ts:70-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L70-L123)

**Section sources**
- [integration.test.ts:1-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L1-L41)
- [integration.test.ts:48-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L48-L68)
- [integration.test.ts:70-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L70-L123)

## Dependency Analysis
- Foundry configuration defines source/output paths, remappings, optimizer settings, fuzz runs, CI profile, and RPC endpoints.
- Oracle package declares Node test script and dependencies.
- SDK package configures Vitest globals and Node environment.

```mermaid
graph LR
FT["foundry.toml"] --> SU["Solidity Suite"]
OPJ["oracle/package.json"] --> OT["Oracle Tests"]
VC["packages/sdk/vitest.config.ts"] --> ST["SDK Tests"]
```

**Diagram sources**
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L1-L30)
- [package.json:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L20)
- [vitest.config.ts:1-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)

**Section sources**
- [foundry.toml:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L1-L30)
- [package.json:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L20)
- [vitest.config.ts:1-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)

## Performance Considerations
- Use Foundry’s CI fuzz profile for denser runs: `FOUNDRY_PROFILE=ci forge test`.
- Keep unit tests fast and isolated; reserve E2E and integration tests for critical flows.
- For oracle scoring, prefer adversarial scenarios over heavy network calls; they validate economic constraints deterministically.
- Avoid unnecessary chain reads in SDK tests; gate integration tests behind environment variables.
## Troubleshooting Guide
- Solidity:
  - Use verbose output for E2E: `forge test --match-contract E2EIntegrationTest -vvv`.
  - Check expected revert selectors match contract errors.
  - Verify proxy initialization and role grants in `setUp()`.
- Oracle:
  - Confirm configuration values like `PAYMENT_VERIFICATION` and asset addresses.
  - Inspect console logs from adversarial scenarios to understand score ceilings.
- SDK:
  - Ensure all required environment variables are set for integration tests.
  - Handle “AlreadyRegistered” errors gracefully during setup.

**Section sources**
- [README.md:509-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L509-L557)
- [E2E.t.sol:116-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L116-L216)
- [adversarial.test.js:115-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L115-L149)
- [integration.test.ts:48-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L48-L68)

## Conclusion
Sigvara’s testing strategy combines deterministic Solidity unit/fuzz/invariant suites, adversarial oracle scoring validation, and optional live-chain SDK integration. Following the naming, organization, fixture, and security guidelines here will keep tests reliable, maintainable, and aligned with mainnet readiness goals.
## Appendices

### Naming Conventions
- Solidity:
  - Test file: `<ContractName>.t.sol`.
  - Test function: `test_<action>_<expected_behavior>` or `testFuzz_<property>_<uniqueness>`.
- Oracle JS:
  - Test file: `<module>.test.js`.
  - Test names: descriptive strings describing scenario and bound.
- SDK TS:
  - Test file: `<feature>.test.ts`.
  - Test names: describe blocks per feature; it blocks describe behavior.

**Section sources**
- [E2E.t.sol:116-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L116-L216)
- [SigvaraIdentity.t.sol:52-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L52-L139)
- [adversarial.test.js:96-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L149)
- [integration.test.ts:70-123](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L70-L123)

### Test Organization Patterns
- Separate unit, E2E, and invariant tests by purpose.
- Place shared helpers under `test/helpers/`.
- Keep oracle tests focused on pure logic and adversarial inputs.
- Gate SDK integration tests behind environment variables.

**Section sources**
- [README.md:509-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L509-L557)
- [E2E.t.sol:13-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L13-L109)
- [adversarial.test.js:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L1-L29)
- [integration.test.ts:1-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L1-L41)

### Fixture Management and Shared Utilities
- Deploy proxies and wire roles in `setUp()`.
- Use mock tokens for stake flows.
- Centralize registration helpers to avoid duplication.

**Section sources**
- [E2E.t.sol:53-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L53-L109)
- [SigvaraIdentity.t.sol:41-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L41-L50)

### Security-Focused Testing Requirements
- Validate collateral gates before reactivation.
- Enforce slash immutability and terminal states.
- Run adversarial scoring tests to bound wash rings and sybil inflation.
- Prepare for audits by documenting attack surfaces and invariants.

**Section sources**
- [SigvaraIdentity.t.sol:52-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L52-L139)
- [E2E.t.sol:454-508](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L454-L508)
- [adversarial.test.js:115-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L115-L193)

### Maintainability and Reliability
- Prefer explicit revert selectors in assertions.
- Keep tests deterministic; avoid flaky sleeps where possible.
- Isolate multi-agent scenarios to prevent cross-test interference.

**Section sources**
- [SigvaraIdentity.t.sol:63-69](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L63-L69)
- [E2E.t.sol:409-448](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L409-L448)

### Code Coverage and Continuous Integration
- Run full suite offline with `forge test`.
- Increase fuzz intensity with `FOUNDRY_PROFILE=ci forge test`.
- Execute oracle tests with `cd oracle && node --test`.
- Execute SDK tests with `cd packages/sdk && npx vitest run`.

**Section sources**
- [README.md:509-557](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L509-L557)
- [package.json:6-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L6-L9)
- [vitest.config.ts:1-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)

### Performance Benchmarking Standards
- Use adversarial scenarios to measure scoring ceilings and decay rates.
- Track tenure growth across spans to ensure time-based factors resist buying.
- Monitor community factor impact under flagging to bound blast radius.

**Section sources**
- [adversarial.test.js:199-218](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L199-L218)
- [adversarial.test.js:242-254](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L242-L254)

### Examples of Effective Descriptions and Assertion Patterns
- Clear scenario titles: “one payer cannot buy more than maxPerPayer points”.
- Bounds assertions: “ring reached <= 60 total”.
- Selector-based reverts: `expectRevert(abi.encodeWithSelector(...))`.

**Section sources**
- [adversarial.test.js:96-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L96-L109)
- [adversarial.test.js:136-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L136-L149)
- [SigvaraIdentity.t.sol:63-69](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraIdentity.t.sol#L63-L69)

### Debugging Techniques
- Verbose Forge output for E2E flows.
- Console logging in adversarial tests to inspect score breakdowns.
- Conditional skipping of integration tests when environment variables are missing.

**Section sources**
- [README.md:540-546](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L540-L546)
- [adversarial.test.js:115-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L115-L149)
- [integration.test.ts:31-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L31-L41)

### Test Data Lifecycle Management
- Generate deterministic keys and addresses with helper utilities.
- Use mock tokens for stake flows and slashing distributions.
- Manage time with warp to simulate challenge windows and unbonding periods.

**Section sources**
- [E2E.t.sol:53-109](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L53-L109)
- [E2E.t.sol:162-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/E2E.t.sol#L162-L216)

### Environment Variable Handling
- Oracle: configuration loaded via module-level config reader.
- SDK: integration tests gated by environment variables; skip if absent.

**Section sources**
- [adversarial.test.js:40-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/adversarial.test.js#L40-L43)
- [integration.test.ts:31-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/integration.test.ts#L31-L41)

### CI/CD Pipeline Integration
- Default Foundry profile for local runs; CI profile for fuzz intensity.
- Node test script for oracle suite.
- Vitest command for SDK suite.

**Section sources**
- [foundry.toml:16-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/foundry.toml#L16-L20)
- [package.json:6-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L6-L9)
- [vitest.config.ts:1-9](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/vitest.config.ts#L1-L9)
