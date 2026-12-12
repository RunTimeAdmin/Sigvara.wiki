# Token & Fee Contracts

<cite>
**Referenced Files in This Document**
- [SVRToken.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol)
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)
- [SVR.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol)
- [token.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md)
- [tokenomics.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/docs/tokenomics.md)
- [SigvaraPublicSale.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SigvaraPublicSale.sol)
- [TeamVesting.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/TeamVesting.sol)
- [TreasuryVesting.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/TreasuryVesting.sol)
- [FeeOnTransfer.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/FeeOnTransfer.t.sol)
- [SigvaraEpochFees.t.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraEpochFees.t.sol)
- [DeployEpochFees.s.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/script/DeployEpochFees.s.sol)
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
This document explains the tokenomics and fee management design centered on the SVR token and the SigvaraEpochFees registry. It covers:
- The role of SVR as the token the treasury pays rewards in, and of USDC as the stake and bond token on Arc mainnet and, since 12 December 2026, on Arc testnet, for agent activation and oracle participation.
- How epoch fees are collected, routed, and distributed across protocol stages.
- The relationship between token holdings and protocol participation rights.
- Special token behaviors such as fee-on-transfer handling and rebasing restrictions.
- Legacy launch contracts and migration considerations.
- Economic modeling of supply dynamics, inflation/deflation pressures, and governance-tunable parameters.

`SigvaraEpochFees` has never been deployed. It is left out of the Arc mainnet launch and of the first audit, `script/DeployEpochFees.s.sol` refuses to run on chain 5042, and its fee would be zero at launch. The fee flow below describes the contract in the repository, not a live deployment.

## Project Structure
The relevant code is split between current protocol contracts and legacy token-launch artifacts:
- Current protocol:
  - `src/SVRToken.sol`: testnet mintable token with faucet controls, the stake and bond token of the testnet contracts retired on 12 December 2026.
  - `src/SigvaraEpochFees.sol`: upgradeable fee registry that gates oracle scoring epochs and distributes collected fees.
- Archived token launch (never deployed):
  - `docs/archive/token-launch/src/SVR.sol`: the archived fixed-supply token design. The mainnet token is Tolly's `TollyToken` (`docs/token.md`).
  - `docs/archive/token-launch/src/SigvaraPublicSale.sol`, `TeamVesting.sol`, `TreasuryVesting.sol`: public sale and vesting infrastructure.
- Documentation:
  - `docs/token.md`: canonical token description, mainnet parameters, and utility rules.
  - `docs/archive/token-launch/docs/tokenomics.md`: v0.3 token economics specification.

```mermaid
graph TB
subgraph "Current Protocol"
SVRToken["SVRToken.sol<br/>Testnet stake token"]
EpochFees["SigvaraEpochFees.sol<br/>Fee registry + distribution"]
end
subgraph "Shelved Launch Design"
SVRMain["SVR.sol<br/>Archived fixed-supply design, never deployed"]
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
Econ --> SVRMain
```

**Diagram sources**
- [SVRToken.sol:1-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)
- [SVR.sol:1-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol#L1-L76)
- [SigvaraPublicSale.sol:1-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SigvaraPublicSale.sol#L1-L194)
- [TeamVesting.sol:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/TeamVesting.sol#L1-L32)
- [TreasuryVesting.sol:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/TreasuryVesting.sol#L1-L28)
- [token.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md)
- [tokenomics.md:1-166](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/docs/tokenomics.md#L1-L167)

**Section sources**
- [SVRToken.sol:1-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)
- [SVR.sol:1-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol#L1-L76)
- [token.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md)
- [tokenomics.md:1-166](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/docs/tokenomics.md#L1-L167)

## Core Components
- SVRToken (testnet):
  - Mintable by owner; includes a permissionless faucet with per-call cap and cooldown to prevent unbounded inflation during testing.
- SigvaraEpochFees (fee registry):
  - Stores prepaid balances per agent identity hash.
  - Oracle charges one epoch fee per agent included in scoring runs, at most once per agent per epoch.
  - Distributes collected fees according to a three-stage model: Bootstrap (100% reward pool), Transition (80% reward pool, 20% burn), Mature (50% reward pool, 50% burn).
  - Governance can set epoch fee, stage, reward pool address, epoch length and the operator registry.
- SVR.sol (archived, never deployed):
  - Fixed total supply of 1 billion tokens.
  - No mint, no owner, no upgrade path.
  - Allocations at TGE in this design: treasury, team, ecosystem, public sale, liquidity. The token that launched has none of these: SVR launched on Arc mainnet on 9 November 2026 as Tolly's `TollyToken`, at [`0xc79298521Ae84e7a43d20E71A2B2A1BB540E889B`](https://explorer.arc.io/address/0xc79298521Ae84e7a43d20E71A2B2A1BB540E889B), with no team or treasury allocation, vesting or sale (`docs/token.md`).
- Shelved launch contracts (never deployed):
  - Public sale: fixed-price purchase with hard/soft caps, claim/refund flows, unsold tokens burned.
  - Vesting: team (4-year linear, 1-year cliff) and treasury (5-year linear) release schedules.

**Section sources**
- [SVRToken.sol:1-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)
- [SVR.sol:1-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol#L1-L76)
- [SigvaraPublicSale.sol:1-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SigvaraPublicSale.sol#L1-L194)
- [TeamVesting.sol:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/TeamVesting.sol#L1-L32)
- [TreasuryVesting.sol:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/TreasuryVesting.sol#L1-L28)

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
else Already charged this epoch
Fees-->>Oracle : "revert AlreadyCharged"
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
- [SigvaraEpochFees.sol:214-334](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L214-L334)

**Section sources**
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)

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
- [SVRToken.sol:1-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)

### SigvaraEpochFees (Fee Registry and Distribution)
Responsibilities:
- Maintain prepaid balances per agent identity hash.
- Gate oracle scoring inclusion via charge checks.
- Distribute collected fees according to governance-controlled stage.

Key behaviors:
- Funding: anyone can deposit for any registered agent; balances reflect actual tokens received (supports fee-on-transfer tokens).
- Withdrawals: only the agent’s operator can withdraw unspent prepaid fees.
- Charging: oracle-only; reverts if insufficient balance; returns true when charged. A second charge for the same agent in the same epoch reverts `AlreadyCharged`, and a caller treats that as paid. An epoch is `block.timestamp / epochLength`, with `epochLength` at least one hour; until it is set, charging refuses once a fee is set. When an operator registry is configured the caller must also be an active operator in it, or its signer. With a fee of 0 the call is a no-op that returns true.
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
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)

**Section sources**
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)

### SVR.sol (Archived Launch Contract, Never Deployed)
Shelved and never deployed. SVR launched on 9 November 2026 as Tolly's `TollyToken`, with no team or treasury allocation, vesting or sale; see `docs/token.md`. What follows describes the archived design.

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
- [SVR.sol:30-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol#L30-L74)

**Section sources**
- [SVR.sol:1-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol#L1-L76)

### Archived Launch Contracts (Never Deployed)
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
- [SigvaraPublicSale.sol:121-192](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SigvaraPublicSale.sol#L121-L192)

**Section sources**
- [SigvaraPublicSale.sol:1-193](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SigvaraPublicSale.sol#L1-L194)
- [TeamVesting.sol:1-31](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/TeamVesting.sol#L1-L32)
- [TreasuryVesting.sol:1-27](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/TreasuryVesting.sol#L1-L28)

## Dependency Analysis
- SigvaraEpochFees depends on:
  - IERC20 (SVR token address provided at initialization).
  - SigvaraIdentity (to validate agent registration and ownership).
  - AccessControlUpgradeable/UUPSUpgradeable for role-based admin and upgradeability. `UPGRADER_ROLE` administers itself here too, so the admin cannot grant it.
  - The operator bond registry (through `IOperatorSet`), when one is configured.
- SVRToken and SVR are both ERC-20 implementations but serve different environments:
  - SVRToken: testnet, mintable, faucet-enabled.
  - SVR: the mainnet token, launched through Tolly on 9 November 2026 at [`0xc79298521Ae84e7a43d20E71A2B2A1BB540E889B`](https://explorer.arc.io/address/0xc79298521Ae84e7a43d20E71A2B2A1BB540E889B), with a fixed supply and no privileges (the archived `SVR.sol` is not what shipped). Of the team's launch-day buy, the 17,283,004 SVR treasury share is locked until 9 May 2027 in [`0xE246eaF919a39d7E0ff656320f7132Ee8AfBB8FB`](https://explorer.arc.io/address/0xE246eaF919a39d7E0ff656320f7132Ee8AfBB8FB), which releases to the treasury timelock [`0xBc6acE041434368dBD20a092425F6008bCFe50d4`](https://explorer.arc.io/address/0xBc6acE041434368dBD20a092425F6008bCFe50d4), and the 5,000,000 bought for the two oracle operator bonds is to be sent to the treasury timelock, since each operator now posts its own bond in USDC (`docs/token.md`). On 12 November 2026 the creator fees accrued since launch, 7.070578 USDC, were claimed and, with 3.788880 USDC of the deployer's own, bought SVR, and 1,890,000 of it went to the treasury timelock. `docs/token.md` records the two buys as team acquisitions and says this departs from the fee policy, under which a claim reaches the treasury as USDC. SVR's pool has a third-party chart on [DexScreener](https://dexscreener.com/arc/0xa9Be080545C6d61529c27294512bDb3Bde67A735).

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
- [SigvaraEpochFees.sol:1-54](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L1-L54)
- [SVRToken.sol:1-12](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L12)
- [SVR.sol:1-30](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol#L1-L30)

**Section sources**
- [SigvaraEpochFees.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol)
- [SVRToken.sol:1-43](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L1-L44)
- [SVR.sol:1-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol#L1-L76)

## Performance Considerations
- Fee-on-transfer compatibility:
  - Both staking and fee registry paths measure actual balance deltas rather than trusting requested amounts. This prevents over-crediting and ensures solvency even with transfer taxes.
- Rebasing tokens:
  - Not supported; stake/balance accounting assumes fixed token balances.
- Upgrade safety:
  - SigvaraEpochFees uses UUPS and pinned storage layout to maintain mapping slot stability across upgrades.

**Section sources**
- [FeeOnTransfer.t.sol:1-320](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/FeeOnTransfer.t.sol#L1-L321)
- [token.md:280-310](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L280-L310)
- [SigvaraEpochFees.sol:72-84](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L72-L84)

## Troubleshooting Guide
Common issues and resolutions:
- Faucet cooldown errors:
  - Occur when requesting too frequently; wait until cooldown expires.
- Insufficient balance for epoch charging:
  - Prepay more SVR for the agent or adjust epoch fee via governance.
- Unauthorized oracle charge attempts:
  - Only addresses with ORACLE_ROLE can call chargeEpoch, and with an operator registry configured only an active operator or its signer (`OracleNotBonded` otherwise).
- Charging reverts with `AlreadyCharged` or `EpochLengthNotSet`:
  - The agent was already charged in this epoch, which counts as paid; or the epoch length has not been set with `initializeV2` or `setEpochLength`.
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
- [SigvaraEpochFees.sol:219-334](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SigvaraEpochFees.sol#L219-L334)
- [SigvaraEpochFees.t.sol:94-284](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraEpochFees.t.sol#L94-L284)

## Conclusion
SVR is the token the treasury pays rewards in, and no registry holds it at launch. Agents are activated by a stake and oracle operators admitted on a bond, both in USDC, on Arc mainnet and, since 12 December 2026, on Arc testnet. The fee registry provides a robust mechanism to collect, route, and distribute fees across evolving protocol stages while remaining compatible with fee-on-transfer tokens and upgrade-safe. The archived launch contracts describe an earlier fixed-supply, vesting and sale design that was never deployed; the current token plan is in `docs/token.md`.

## Appendices

### Token Utility and Participation Rights
- Bonding:
  - Operators must stake to activate agents (registration itself costs only gas), in USDC on Arc mainnet and, since 12 December 2026, on Arc testnet. Oracle operators bond the same token to propose scores.
- Fees:
  - Epoch fees gate inclusion in the oracle’s scoring run once the fee module is deployed; reads remain free.
- Governance:
  - Parameters like minimum stake and epoch fee are tunable by governance; burn activation follows staged thresholds.

**Section sources**
- [token.md:6-15](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L6-L15)
- [token.md:183-222](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L183-L222)
- [tokenomics.md:49-67](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/docs/tokenomics.md#L49-L67)

### Examples of Interactions
- Fee payments:
  - Deposit prepaid fees for an agent; oracle charges per epoch; collected fees are distributed by stage.
- Token transfers:
  - Testnet faucet minting; mainnet token transfers are exact and without tax.
- Reward distributions:
  - Bootstrap: 100% to reward pool; Transition: 80% pool/20% burn; Mature: 50% pool/50% burn.

**Section sources**
- [SigvaraEpochFees.t.sol:153-249](https://github.com/RunTimeAdmin/Sigvara/blob/main/test/SigvaraEpochFees.t.sol#L153-L249)
- [SVRToken.sol:22-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/src/SVRToken.sol#L22-L42)

### Economic Modeling Notes
- Supply dynamics:
  - Fixed total supply. Fee burns would reduce it only if the epoch-fee module is deployed charging SVR, which is decided then. A slash on Arc mainnet burns no SVR: an agent's stake and an oracle bond there are both USDC, and a slashed oracle bond goes to the slash beneficiary.
- Inflation/deflation:
  - No mint function on mainnet; testnet has controlled minting via faucet and owner.
- Parameter sensitivity:
  - The operator bond is what a corrupt oracle loses, and what one gains from a corrupted score is paid work in USDC. A bond fixed in SVR would follow that payoff only if SVR's price followed what Sigvara is worth to corrupt, and nothing in SVR's design ties the two. The agent stake's jobs are all measured in dollars too: it gates who is scored, it is what a slash takes when a payer has lost USDC, and it is the floor a consumer compares with a job. So on Arc mainnet both are USDC ([ADR 0015](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0015-agent-stake-in-usdc.md), [ADR 0016](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/adr/0016-operator-bond-in-usdc.md)), and the epoch fee's token is decided when the fee module is deployed. The stake is still not cover for a payer's loss: the payer named as victim receives a quarter of the slashed stake, 1.25 USDC at the minimum. Governance reviews both figures before an operator run by another party is admitted and on the triggers that apply to each in [token.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#when-these-get-revisited).
  - At launch the registries are initialized with a minimum stake of 5 USDC and an operator bond of 1,000 USDC (`docs/token.md`), and the mainnet deploy scripts refuse less than either figure, and more than 1,000,000 USDC for either. The epoch fee is not part of the launch.

**Section sources**
- [SVR.sol:30-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/src/SVR.sol#L30-L74)
- [tokenomics.md:16-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/archive/token-launch/docs/tokenomics.md#L16-L28)
- [token.md:213-278](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/token.md#L213-L278)
