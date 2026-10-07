# Token & Fee Contracts

<cite>
**Referenced Files in This Document**
- [SVRToken.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol)
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)
- [SVR.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol)
- [token.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md)
- [tokenomics.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md)
- [SigvaraPublicSale.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SigvaraPublicSale.sol)
- [TeamVesting.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/TeamVesting.sol)
- [TreasuryVesting.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/TreasuryVesting.sol)
- [FeeOnTransfer.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/FeeOnTransfer.t.sol)
- [SigvaraEpochFees.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraEpochFees.t.sol)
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
This document explains the tokenomics and fee management design centered on the SVR token and the SigvaraEpochFees registry. It covers:
- The role of SVR as a bond and fee asset for agent registration, oracle participation, and epoch coverage.
- How epoch fees are collected, routed, and distributed across protocol stages.
- The relationship between token holdings and protocol participation rights.
- Special token behaviors such as fee-on-transfer handling and rebasing restrictions.
- Legacy launch contracts and migration considerations.
- Economic modeling of supply dynamics, inflation/deflation pressures, and governance-tunable parameters.

## Project Structure
The relevant code is split between current protocol contracts and legacy token-launch artifacts:
- Current protocol:
  - `src/SVRToken.sol`: testnet mintable stake token with faucet controls.
  - `src/SigvaraEpochFees.sol`: upgradeable fee registry that gates oracle scoring epochs and distributes collected fees.
- Legacy token launch:
  - `archive/token-launch/src/SVR.sol`: fixed-supply mainnet token contract.
  - `archive/token-launch/src/SigvaraPublicSale.sol`, `TeamVesting.sol`, `TreasuryVesting.sol`: public sale and vesting infrastructure.
- Documentation:
  - `docs/token.md`: canonical token description, mainnet parameters, and utility rules.
  - `archive/token-launch/docs/tokenomics.md`: v0.3 token economics specification.

```mermaid
graph TB
subgraph "Current Protocol"
SVRToken["SVRToken.sol<br/>Testnet stake token"]
EpochFees["SigvaraEpochFees.sol<br/>Fee registry + distribution"]
end
subgraph "Legacy Launch"
SVRMain["SVR.sol<br/>Fixed-supply mainnet token"]
PublicSale["SigvaraPublicSale.sol<br/>Fixed-price sale"]
TeamVest["TeamVesting.sol<br/>20% team vest"]
TreasuryVest["TreasuryVesting.sol<br/>40% treasury vest"]
end
Docs["docs/token.md<br/>Canonical token page"]
Econ["archive/token-launch/docs/tokenomics.md<br/>v0.3 tokenomics"]
EpochFees --> SVRToken
EpochFees --> SVRMain
PublicSale --> SVRMain
TeamVest --> SVRMain
TreasuryVest --> SVRMain
Docs --> SVRMain
Econ --> SVRMain
```

**Diagram sources**
- [SVRToken.sol:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)
- [SigvaraEpochFees.sol:1-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L1-L274)
- [SVR.sol:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol#L1-L76)
- [SigvaraPublicSale.sol:1-194](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SigvaraPublicSale.sol#L1-L194)
- [TeamVesting.sol:1-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/TeamVesting.sol#L1-L32)
- [TreasuryVesting.sol:1-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/TreasuryVesting.sol#L1-L28)
- [token.md:1-252](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L1-L252)
- [tokenomics.md:1-167](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md#L1-L167)

**Section sources**
- [SVRToken.sol:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)
- [SigvaraEpochFees.sol:1-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L1-L274)
- [SVR.sol:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol#L1-L76)
- [token.md:1-252](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L1-L252)
- [tokenomics.md:1-167](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md#L1-L167)

## Core Components
- SVRToken (testnet):
  - Mintable by owner; includes a permissionless faucet with per-call cap and cooldown to prevent unbounded inflation during testing.
- SigvaraEpochFees (fee registry):
  - Stores prepaid balances per agent identity hash.
  - Oracle charges one epoch fee per agent included in scoring runs.
  - Distributes collected fees according to a three-stage model: Bootstrap (100% reward pool), Transition (80% reward pool, 20% burn), Mature (50% reward pool, 50% burn).
  - Governance can set epoch fee, stage, and reward pool address.
- SVR (mainnet legacy token):
  - Fixed total supply of 1 billion tokens.
  - No mint, no owner, no upgrade path.
  - Allocations at TGE: treasury, team, ecosystem, public sale, liquidity.
- Legacy launch contracts:
  - Public sale: fixed-price purchase with hard/soft caps, claim/refund flows, unsold tokens burned.
  - Vesting: team (4-year linear, 1-year cliff) and treasury (5-year linear) release schedules.

**Section sources**
- [SVRToken.sol:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)
- [SigvaraEpochFees.sol:1-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L1-L274)
- [SVR.sol:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol#L1-L76)
- [SigvaraPublicSale.sol:1-194](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SigvaraPublicSale.sol#L1-L194)
- [TeamVesting.sol:1-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/TeamVesting.sol#L1-L32)
- [TreasuryVesting.sol:1-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/TreasuryVesting.sol#L1-L28)

## Architecture Overview
The fee flow connects operators, agents, the oracle, and the fee registry. Operators or applications prepay SVR for an agent’s epoch coverage. The oracle charges per inclusion; collected fees are swept into either the reward pool or burned based on the active stage.

```mermaid
sequenceDiagram
participant Operator as "Operator/App"
participant Fees as "SigvaraEpochFees"
participant Oracle as "Oracle"
participant RewardPool as "Reward Pool"
participant Burn as "Burn Address"
Operator->>Fees : "depositFor(didHash, amount)"
Note over Fees : "Credit balance[didHash] with tokens received"
Oracle->>Fees : "chargeEpoch(didHash)"
alt Agent covered
Fees-->>Oracle : "charged = true"
Fees->>Fees : "collected += epochFee"
else Agent uncovered
Fees-->>Oracle : "revert InsufficientBalance"
end
Fees->>Fees : "distributeFees()"
alt Stage Bootstrap
Fees->>RewardPool : "transfer(pool share)"
else Stage Transition
Fees->>RewardPool : "transfer(80%)"
Fees->>Burn : "transfer(20%)"
else Stage Mature
Fees->>RewardPool : "transfer(50%)"
Fees->>Burn : "transfer(50%)"
end
```

**Diagram sources**
- [SigvaraEpochFees.sol:143-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L143-L239)

**Section sources**
- [SigvaraEpochFees.sol:1-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L1-L274)

## Detailed Component Analysis

### SVRToken (Testnet Stake Token)
Responsibilities:
- Provide a mintable ERC-20 for testnet operations.
- Enforce a per-call cap and cooldown on the faucet to avoid inflation abuse.
- Allow owner-only minting for operator onboarding and faucet funding.

Key behaviors:
- Faucet enforces maximum amount per call and time-based cooldown per caller.
- Owner can mint arbitrary amounts for testnet needs.

```mermaid
flowchart TD
Start(["faucet(amount)"]) --> CheckCap["Check amount <= FAUCET_CAP"]
CheckCap --> |No| RevertCap["Revert max per call"]
CheckCap --> |Yes| CheckCooldown["Check lastFaucetUse + COOLDOWN"]
CheckCooldown --> |Active| RevertCooldown["Revert cooldown active"]
CheckCooldown --> |OK| UpdateTime["Update lastFaucetUse"]
UpdateTime --> Mint["mint(msg.sender, amount)"]
Mint --> End(["Done"])
```

**Diagram sources**
- [SVRToken.sol:22-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L22-L42)

**Section sources**
- [SVRToken.sol:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)

### SigvaraEpochFees (Fee Registry and Distribution)
Responsibilities:
- Maintain prepaid balances per agent identity hash.
- Gate oracle scoring inclusion via charge checks.
- Distribute collected fees according to governance-controlled stage.

Key behaviors:
- Funding: anyone can deposit for any registered agent; balances reflect actual tokens received (supports fee-on-transfer tokens).
- Withdrawals: only the agent’s operator can withdraw unspent prepaid fees.
- Charging: oracle-only; reverts if insufficient balance; returns true when charged.
- Distribution: sweep collected fees to reward pool and/or burn address based on stage.

```mermaid
classDiagram
class SigvaraEpochFees {
+IERC20 svr
+SigvaraIdentity identityRegistry
+address rewardPool
+uint256 epochFee
+Stage stage
+uint256 collected
+mapping(bytes32 => uint256) balance
+depositFor(didHash, amount) void
+withdraw(didHash, amount) void
+isCovered(didHash) bool
+chargeEpoch(didHash) bool
+distributeFees() void
+setEpochFee(newFee) void
+setStage(newStage) void
+setRewardPool(newRewardPool) void
}
class Stage {
<<enum>>
Bootstrap
Transition
Mature
}
SigvaraEpochFees --> Stage : "uses"
```

**Diagram sources**
- [SigvaraEpochFees.sol:35-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L35-L274)

**Section sources**
- [SigvaraEpochFees.sol:1-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L1-L274)

### SVR Mainnet Token (Legacy Launch Contract)
Responsibilities:
- Define fixed total supply and immutable allocation constants.
- Mint allocations to treasury, team, ecosystem, public sale, and liquidity at deployment.
- Ensure no post-deploy mint or admin privileges exist.

Key behaviors:
- Constructor mints predefined allocations and asserts total supply equals constant.
- Burns occur externally by transferring to burn address from other contracts.

```mermaid
flowchart TD
Deploy["Deploy SVR(treasury, team, ecosystem, publicSale, liquidity)"] --> MintAllocs["Mint allocations"]
MintAllocs --> AssertSupply["Assert totalSupply == TOTAL_SUPPLY"]
AssertSupply --> Live["Live: no mint/admin/upgrade"]
```

**Diagram sources**
- [SVR.sol:30-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol#L30-L74)

**Section sources**
- [SVR.sol:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol#L1-L76)

### Legacy Launch Contracts
- SigvaraPublicSale:
  - Fixed-price purchase with hard/soft caps and per-wallet limits.
  - Finalization routes proceeds to treasury and burns unsold SVR on success; refunds buyers on failure.
- TeamVesting:
  - 4-year linear vest with 1-year cliff; beneficiary receives vested tokens.
- TreasuryVesting:
  - 5-year linear vest; releases go to governance timelock.

```mermaid
sequenceDiagram
participant Buyer as "Buyer"
participant Sale as "SigvaraPublicSale"
participant Treasury as "Treasury"
participant Burn as "Burn Address"
Buyer->>Sale : "buy(tokenAmount)"
Sale->>Sale : "record purchased/paid"
Sale->>Sale : "transfer paymentToken"
Sale->>Sale : "finalize()"
alt Success (>= softCap)
Sale->>Treasury : "transfer raised stablecoins"
Sale->>Burn : "burn unsold SVR"
Buyer->>Sale : "claim()"
Sale->>Buyer : "transfer purchased SVR"
else Failure (< softCap)
Sale->>Buyer : "refund()"
Sale->>Treasury : "return SVR allocation"
end
```

**Diagram sources**
- [SigvaraPublicSale.sol:121-192](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SigvaraPublicSale.sol#L121-L192)

**Section sources**
- [SigvaraPublicSale.sol:1-194](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SigvaraPublicSale.sol#L1-L194)
- [TeamVesting.sol:1-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/TeamVesting.sol#L1-L32)
- [TreasuryVesting.sol:1-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/TreasuryVesting.sol#L1-L28)

## Dependency Analysis
- SigvaraEpochFees depends on:
  - IERC20 (SVR token address provided at initialization).
  - SigvaraIdentity (to validate agent registration and ownership).
  - AccessControlUpgradeable/UUPSUpgradeable for role-based admin and upgradeability.
- SVRToken and SVR are both ERC-20 implementations but serve different environments:
  - SVRToken: testnet, mintable, faucet-enabled.
  - SVR: mainnet, fixed supply, no privileges.

```mermaid
graph LR
EpochFees["SigvaraEpochFees"] --> IERC20["IERC20 (SVR)"]
EpochFees --> Identity["SigvaraIdentity"]
EpochFees --> AC["AccessControlUpgradeable"]
EpochFees --> UUPS["UUPSUpgradeable"]
SVRToken["SVRToken (testnet)"] --> ERC20["ERC20"]
SVRMain["SVR (mainnet)"] --> ERC20
```

**Diagram sources**
- [SigvaraEpochFees.sol:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L1-L40)
- [SVRToken.sol:1-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L12)
- [SVR.sol:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol#L1-L30)

**Section sources**
- [SigvaraEpochFees.sol:1-274](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L1-L274)
- [SVRToken.sol:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)
- [SVR.sol:1-76](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol#L1-L76)

## Performance Considerations
- Fee-on-transfer compatibility:
  - Both staking and fee registry paths measure actual balance deltas rather than trusting requested amounts. This prevents over-crediting and ensures solvency even with transfer taxes.
- Rebasing tokens:
  - Not supported; stake/balance accounting assumes fixed token balances.
- Upgrade safety:
  - SigvaraEpochFees uses UUPS and pinned storage layout to maintain mapping slot stability across upgrades.

**Section sources**
- [FeeOnTransfer.t.sol:1-307](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/FeeOnTransfer.t.sol#L1-L307)
- [token.md:195-222](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L195-L222)
- [SigvaraEpochFees.sol:58-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L58-L70)

## Troubleshooting Guide
Common issues and resolutions:
- Faucet cooldown errors:
  - Occur when requesting too frequently; wait until cooldown expires.
- Insufficient balance for epoch charging:
  - Prepay more SVR for the agent or adjust epoch fee via governance.
- Unauthorized oracle charge attempts:
  - Only addresses with ORACLE_ROLE can call chargeEpoch.
- Zero-amount deposits/withdrawals:
  - Revert with specific error; ensure non-zero amounts.
- Unregistered agent funding:
  - Cannot fund an identity not yet registered; register first.

Operational tips:
- Always approve the fee registry before depositing.
- Monitor collected fees and distribute periodically to keep reward pool funded.
- Use tests to verify fee-on-transfer behavior and storage layout integrity.

**Section sources**
- [SVRToken.sol:28-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L28-L42)
- [SigvaraEpochFees.sol:148-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L148-L239)
- [SigvaraEpochFees.t.sol:81-258](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraEpochFees.t.sol#L81-L258)

## Conclusion
SVR serves as the core bond and fee asset enabling agent registration, oracle participation, and epoch coverage. The fee registry provides a robust mechanism to collect, route, and distribute fees across evolving protocol stages while remaining compatible with fee-on-transfer tokens and upgrade-safe. Legacy launch contracts define the fixed-supply token distribution and vesting schedules, ensuring predictable economic dynamics and governance-controlled parameter evolution.

## Appendices

### Token Utility and Participation Rights
- Bonding:
  - Operators must stake SVR to register agents and participate in the protocol.
- Fees:
  - Epoch fees gate inclusion in the oracle’s scoring run; reads remain free.
- Governance:
  - Parameters like minimum stake and epoch fee are tunable by governance; burn activation follows staged thresholds.

**Section sources**
- [token.md:3-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L3-L10)
- [token.md:135-164](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L135-L164)
- [tokenomics.md:49-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md#L49-L67)

### Examples of Interactions
- Fee payments:
  - Deposit prepaid fees for an agent; oracle charges per epoch; collected fees are distributed by stage.
- Token transfers:
  - Testnet faucet minting; mainnet token transfers are exact and without tax.
- Reward distributions:
  - Bootstrap: 100% to reward pool; Transition: 80% pool/20% burn; Mature: 50% pool/50% burn.

**Section sources**
- [SigvaraEpochFees.t.sol:140-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraEpochFees.t.sol#L140-L223)
- [SVRToken.sol:22-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L22-L42)

### Economic Modeling Notes
- Supply dynamics:
  - Fixed total supply; deflationary pressure from fee burns and slashing burns.
- Inflation/deflation:
  - No mint function on mainnet; testnet has controlled minting via faucet and owner.
- Parameter sensitivity:
  - Minimum stake and epoch fee denominated in SVR scale with network value; governance reviews thresholds based on usage and price volatility.

**Section sources**
- [SVR.sol:30-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/src/SVR.sol#L30-L74)
- [tokenomics.md:16-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/archive/token-launch/docs/tokenomics.md#L16-L28)
- [token.md:158-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L158-L193)
