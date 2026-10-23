# SDK Overview & Setup

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [quickstart.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md)
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json)
- [SDK README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md)
- [index.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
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

## Introduction
This document explains the Sigvara TypeScript SDK, its purpose, installation, configuration, and core concepts for interacting with the Sigvara protocol smart contracts. The SDK provides:
- Agent identity management using `did:sigvara` identifiers and Ed25519 keys
- Cryptographic challenge-response authentication between agents
- On-chain reads for identity, reputation, stake, and threshold checks
- A gate that turns identity verification and reputation into a single admission decision

The repository also documents the broader protocol: ERC-8004-based agent identity, computed reputation, staked accountability, slashing, and an oracle-driven scoring system.

This page describes the SDK as it is on main. npm has 1.0.0-alpha.9 as its latest release, and the items under Unreleased in the [changelog](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/CHANGELOG.md) are not in it: `signChallengeFor`, the 30 second read timeout, the parallel status and score read, the refusal of a challenge dated in the future, the checks on a gate's `threshold` and `ttlSeconds`, and the agent keeping its secret key in a private field. They are marked "unreleased" below.

**Section sources**
- [README.md:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L1-L20)
- [SDK README.md:1-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L1-L11)

## Project Structure
At a high level, the SDK lives under `packages/sdk`. Its public API is re-exported from the package entry point, while domain modules implement agent identity, verification, gating, challenges, DID helpers, key utilities, types, and contract interaction.

```mermaid
graph TB
Entry["packages/sdk/src/index.ts<br/>Public exports"] --> Agent["agent.ts<br/>Agent identity + signing"]
Entry --> Verifier["verifier.ts<br/>On-chain reads + registration"]
Entry --> Gate["gate.ts<br/>Admission decision"]
Entry --> Types["types.ts<br/>Shared types"]
Verifier --> Abis["abis.ts (ABI bindings)"]
Verifier --> Did["did.ts (DID helpers)"]
Verifier --> Challenge["challenge.ts (payload handling)"]
Verifier --> Keys["keys.ts (key encoding)"]
```

**Diagram sources**
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

**Section sources**
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)

## Core Components
- **Agent**: Generates and holds an Ed25519 keypair, derives the agent’s DID and on-chain `didHash`, signs challenges, and exposes the bytes32 public key used during registration.
- **Verifier**: Connects to an RPC provider, reads identity and reputation data, verifies signatures against on-chain public keys, builds W3C-compliant DID Documents, and registers agents when called by an operator.
- **Gate**: Issues signed challenges, enforces nonce replay protection, validates proofs before it reads status or score (checking a proof costs one read of the agent's registered key), checks agent status, compares the matured score against a threshold, and returns a structured result with a reason code.
- **Types**: Shared interfaces for contract addresses, agent identity, reputation data, challenge payloads, verifier configuration, and DID documents.

Key responsibilities:
- Identity: `SigvaraAgent` and DID helpers
- Authentication: challenge generation, signing, and verification
- Reputation: reading factors, total score, and threshold checks
- Stake: deposit helper for moving an agent from pending to active
- Gating: end-to-end admission logic with replay protection

**Section sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L119)
- [verifier.ts:15-209](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L22-L222)
- [gate.ts:126-242](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L129-L264)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

## Architecture Overview
The SDK sits between your application and the Sigvara protocol contracts. It does not compute reputation itself; it reads on-chain state and performs local cryptographic operations.

```mermaid
graph TB
App["Your Application"] --> SDK["@sigvara/protocol-sdk"]
SDK --> Provider["ethers JsonRpcProvider"]
Provider --> RPC["RPC Endpoint"]
RPC --> Contracts["Sigvara Contracts"]
subgraph "Contracts"
Identity["SigvaraIdentity"]
Reputation["SigvaraReputation"]
Staking["SigvaraStaking"]
end
SDK --> Identity
SDK --> Reputation
SDK --> Staking
```

**Diagram sources**
- [verifier.ts:15-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L22-L61)
- [README.md:70-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L104-L155)

## Detailed Component Analysis

### Installation and Package Details
- Install via npm or yarn:
  - `npm install @sigvara/protocol-sdk`
  - `yarn add @sigvara/protocol-sdk`
- Runtime dependencies:
  - `ethers` v6
  - `tweetnacl`
- Node.js requirement:
  - Node 18 or newer

For web applications, you can bundle the SDK with your frontend toolchain. There is no separate CDN distribution declared in the package metadata; include it as a normal npm dependency and let your bundler resolve it.

**Section sources**
- [SDK README.md:7-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L7-L11)
- [package.json:16-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L16-L19)
- [package.json:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L10)

### Environment Requirements
- Node.js: 18+
- Browser support: depends on your bundler and polyfills. The SDK builds as CommonJS and imports Node's `crypto` for random bytes (`challenge.ts`), so a browser bundle needs a `crypto` shim or fallback as well as `ethers` and `tweetnacl`.
- Network access: required for RPC calls unless you are only performing local cryptographic operations.

**Section sources**
- [SDK README.md:11](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L11)

### Basic Configuration
You need three things:
- RPC endpoint URL
- Contract addresses for identity, reputation, and staking
- Chain ID

Example environment variables commonly used in quickstart guides:
- `RPC_URL=https://rpc.testnet.arc.io`
- Testnet contract addresses for Arc testnet chain ID `5042002`

These values are passed into `SigvaraVerifier` and `SigvaraGate` configuration objects. Both also take an optional `timeoutMs`, a positive number of milliseconds that one chain read may take before it is abandoned. It defaults to 30000 (unreleased: alpha.9 uses ethers' own default, which is five minutes).

**Section sources**
- [quickstart.md:17-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L17-L32)
- [verifier.ts:25-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L32-L42)
- [gate.ts:110-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L111-L127)

### Module Import Patterns
The SDK exposes:
- Classes: `SigvaraAgent`, `SigvaraVerifier`, `SigvaraGate`
- Functions: `registerAgent`, `depositStake`, `generateChallenge`, `signChallenge`, `verifyChallenge`, `parseChallengePayload`, `isChallengeExpired`
- DID helpers: `computeDidHash`, `formatDid`, `parseDid`
- Key utilities: base58/hex conversion, seed/keypair helpers, bytes32/public-key conversions
- Types: `ContractAddresses`, `AgentIdentity`, `ReputationData`, `Challenge`, `ParsedChallenge`, `VerifierConfig`, `DidDocument`, `VerificationMethod`, and `AgentStatus`

Import from the package root rather than internal files. The two newer constants, `MAX_FUTURE_SKEW_SECONDS` (60, in `challenge.ts`) and `DEFAULT_RPC_TIMEOUT_MS` (30000, in `verifier.ts`), are exported from their modules but not re-exported from the package root (both unreleased).

**Section sources**
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)

### Agent Identity Management
An agent has:
- An Ethereum address used as part of the DID
- An Ed25519 keypair generated off-chain
- A DID string: `did:sigvara:<chainId>:<address>`
- A `didHash` derived on-chain at registration

Use `SigvaraAgent.generate` to create a new agent, then register it on-chain with an operator wallet. The agent must prove control of its Ethereum address during registration.

```mermaid
flowchart TD
Start(["Create Agent"]) --> Generate["Generate Ed25519 keypair"]
Generate --> DID["Derive did:sigvara DID"]
DID --> Hash["Compute didHash"]
Hash --> Register["Operator calls registerAgent()"]
Register --> Pending["Agent becomes PendingBond"]
Pending --> Stake["Deposit stake >= minimumStake"]
Stake --> Active["Agent becomes Active"]
```

**Diagram sources**
- [agent.ts:41-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L43-L68)
- [verifier.ts:224-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L237-L277)
- [README.md:271-291](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L322-L342)

**Section sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L119)
- [verifier.ts:224-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L237-L277)

### Cryptographic Operations
The SDK handles:
- Ed25519 keypair generation
- Signing challenge payloads
- Verifying signatures against on-chain public keys
- Converting between hex, bytes32, base58, and multibase representations

Challenge-response flow:
1. Verifier issues a challenge payload bound to the prover’s DID and an audience.
2. Prover signs the payload with its Ed25519 private key. `signChallengeFor(payload, audience)` does this only if the payload is a v2 challenge naming the prover and exactly the audience the prover passes, and otherwise throws and signs nothing. `signChallenge(payload)` signs whatever it is handed (unreleased: alpha.9 has only `signChallenge`, so check the audience yourself before you sign).
3. Verifier resolves the public key from the identity contract and verifies the signature.
4. Verifier may additionally check reputation thresholds.

```mermaid
sequenceDiagram
participant V as "Verifier"
participant A as "Agent"
participant I as "Identity Contract"
participant R as "Reputation Contract"
V->>A : Issue challenge payload
A->>A : Sign payload with Ed25519 key
A-->>V : Return signature
V->>I : Resolve public key
I-->>V : Public key
V->>V : Verify signature
V->>R : Check meetsThreshold()
R-->>V : Boolean
```

**Diagram sources**
- [agent.ts:68-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L70-L118)
- [verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L131-L196)
- [README.md:300-323](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md#L351-L374)

**Section sources**
- [agent.ts:68-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L70-L118)
- [verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L131-L196)

### Reputation System Interaction
The SDK reads:
- Raw six-factor reputation data
- Matured total score
- Threshold checks
- Stake and minimum-stake information

Important distinction:
- Earned score: what the oracle finalized
- Total score: the matured score used by `meetsThreshold`

Use `getTotalScore` when you only need the number compared against a threshold. Use `getReputation` when you need factor breakdowns.

**Section sources**
- [verifier.ts:72-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L85-L129)
- [SDK README.md:48-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L56-L58)

### Gate: Admission Decision
`SigvaraGate` combines identity proof, replay protection, status checks, and reputation into one decision. It returns:
- `ok`: whether the agent is admitted
- `reason`: one of `bad_proof`, `replayed`, `not_active`, `below_threshold`
- `score`: the agent’s on-chain score when available
- `threshold`: the configured threshold
- `did`: the agent’s DID

Nonce handling:
- Default store is per process
- For multiple instances, provide a shared `NonceStore` with atomic `consume` semantics

Construction and reads (unreleased, not in alpha.9):
- `new SigvaraGate(...)` throws when `threshold` is not a finite number of 0 or more, or `ttlSeconds` is not a positive number. A `NaN` threshold, such as `Number(process.env.X)` with `X` unset, would otherwise admit every active agent that can prove its key
- The status and the score are read together once the proof and the nonce have passed, so an admit costs two round trips and not three. Standing is still named before score

```mermaid
flowchart TD
Start(["admit(did, challenge, signature)"]) --> Parse["Parse signed payload"]
Parse --> Verify["Verify signature + audience + expiry"]
Verify --> |Invalid| BadProof["Return bad_proof"]
Verify --> Nonce["Check nonce uniqueness"]
Nonce --> |Seen| Replayed["Return replayed"]
Nonce --> Status["Check isActive()"]
Status --> |False| NotActive["Return not_active"]
Status --> Score["Read getTotalScore()"]
Score --> Threshold{"Score >= threshold?"}
Threshold --> |No| Below["Return below_threshold"]
Threshold --> |Yes| Admit["Return ok=true"]
```

**Diagram sources**
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L194-L263)

**Section sources**
- [gate.ts:5-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L5-L42)
- [gate.ts:110-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L111-L166)
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L194-L263)

### Step-by-Step Setup Instructions

#### Node.js
1. Install the SDK and ethers:
   - `npm install @sigvara/protocol-sdk ethers`
2. Configure environment variables:
   - `OPERATOR_PRIVATE_KEY`
   - `RPC_URL=https://rpc.testnet.arc.io`
3. Set testnet contract addresses for chain ID `5042002`.
4. Generate an Ed25519 keypair with `SigvaraAgent.generate`.
5. Register the agent with `registerAgent`.
6. Deposit stake with `depositStake` to move the agent from `PendingBond` to `Active`.
7. Read identity and reputation with `SigvaraVerifier`.

**Section sources**
- [quickstart.md:11-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L11-L32)
- [quickstart.md:56-132](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L56-L132)

#### Browser
1. Add `@sigvara/protocol-sdk` to your project dependencies.
2. Configure an RPC endpoint and contract addresses in your app settings.
3. Use `SigvaraAgent` for client-side signing if your agent runs in the browser.
4. Use `SigvaraVerifier` or `SigvaraGate` on the server side for secure verification and reputation checks.
5. If running verification in the browser, ensure your bundler supports `ethers` and `tweetnacl` and provides a `crypto` module for Node's `randomBytes`.

Note: The package metadata does not declare a CDN entry point; treat it as a normal npm module.

**Section sources**
- [package.json:1-10](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L10)
- [SDK README.md:31-46](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L39-L54)

#### React Applications
1. Install the SDK and ethers in your React project.
2. Store RPC endpoints and contract addresses in environment variables.
3. Create a verifier instance for on-chain reads.
4. For agent-facing flows, generate and sign challenges in the browser using `SigvaraAgent`.
5. For admission decisions, prefer server-side verification with `SigvaraGate` to keep nonces and secrets safe.
6. If you need client-side gating, provide a distributed nonce store implementation through the `NonceStore` interface.

**Section sources**
- [gate.ts:55-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L55-L72)
- [SDK README.md:92-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L103-L171)

### Gas Optimization Settings
The SDK does not expose gas-specific configuration options. Gas behavior is controlled by:
- Your signer/provider configuration
- Contract-level parameters such as minimum stake and maturity
- Transaction submission strategy in your application

Optimization tips:
- Batch operations where possible
- Cache contract instances and network info
- Avoid unnecessary reads by using `getTotalScore` instead of full reputation tuples when only the threshold matters

**Section sources**
- [verifier.ts:90-101](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L103-L114)

### Common Setup Issues and Environment Requirements

- Node.js version too old:
  - Requirement: Node 18+
- Missing RPC endpoint:
  - Provide a valid RPC URL for the target network
- Wrong contract addresses:
  - Use the addresses matching your selected chain ID
- Using mainnet vs testnet incorrectly:
  - Arc testnet uses chain ID `5042002`; mainnet configuration differs
- Replay attacks:
  - Always use `SigvaraGate` or implement a shared nonce store with atomic `consume`
- Audience mismatch:
  - Pass the same stable audience value to challenge generation and verification
- Signature width or encoding errors:
  - The verifier rejects malformed signatures early; ensure clients send base58-encoded Ed25519 signatures within expected length bounds
- A request that hangs on a dead RPC:
  - On main a read gives up after 30 seconds and `timeoutMs` changes that. On alpha.9 ethers waits five minutes

**Section sources**
- [SDK README.md:11](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L11)
- [quickstart.md:17-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L17-L32)
- [gate.ts:135-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L138-L166)
- [verifier.ts:156-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L169-L196)

## Dependency Analysis
The SDK depends on:
- `ethers` for RPC connectivity, contract interactions, and signing
- `tweetnacl` for Ed25519 cryptography

Internal module relationships:
- `index.ts` re-exports the public surface
- `agent.ts` depends on key utilities, DID helpers, and challenge functions
- `verifier.ts` depends on ABIs, DID helpers, challenge functions, key utilities, and types
- `gate.ts` depends on `verifier.ts` and challenge functions
- `types.ts` is consumed across modules

```mermaid
graph LR
Index["index.ts"] --> Agent["agent.ts"]
Index --> Verifier["verifier.ts"]
Index --> Gate["gate.ts"]
Agent --> Keys["keys.ts"]
Agent --> Did["did.ts"]
Agent --> Challenge["challenge.ts"]
Verifier --> Abis["abis.ts"]
Verifier --> Did
Verifier --> Challenge
Verifier --> Keys
Verifier --> Types["types.ts"]
Gate --> Verifier
Gate --> Challenge
```

**Diagram sources**
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)
- [agent.ts:1-5](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L5)
- [verifier.ts:1-13](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L13)
- [gate.ts:1-3](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L3)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

**Section sources**
- [package.json:16-19](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L16-L19)
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)

## Performance Considerations
- Prefer `getTotalScore` when you only need the matured score for threshold checks.
- Avoid reading the full reputation tuple unless you need factor breakdowns.
- Use a shared nonce store with atomic `consume` in multi-instance deployments to avoid race conditions.
- Cache provider and contract instances where appropriate.
- Keep challenge TTLs reasonable to limit nonce storage growth.
## Troubleshooting Guide
- Registration fails because the agent did not sign:
  - Ensure the agent address signs the registration digest returned by the identity contract.
- Agent remains `PendingBond`:
  - Deposit at least `minimumStake` to activate the agent.
- Signature verification fails:
  - Confirm the payload names the correct DID and audience.
  - Confirm the signature is base58-encoded and within expected length bounds.
  - Confirm the challenge has not expired. On main a payload dated more than 60 seconds ahead of the verifier's clock is refused as well (unreleased).
- Gate returns `replayed`:
  - Issue a fresh challenge; do not reuse a previous response.
  - Implement a shared nonce store if running multiple instances.
- Gate returns `not_active`:
  - The agent is unbonded, suspended, or slashed. Fix the standing issue before adjusting reputation.
- Gate returns `below_threshold`:
  - Increase verified activity and reputation over time; the matured score climbs toward the earned score.

**Section sources**
- [verifier.ts:224-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L237-L277)
- [gate.ts:28-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L28-L42)
- [gate.ts:188-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L208-L263)

## Conclusion
The Sigvara TypeScript SDK is a focused client library for agent identity, cryptographic authentication, and reputation-aware admission decisions. Install it as a normal npm package, configure an RPC endpoint and contract addresses for your chosen network, and use the provided classes to manage agents, verify signatures, read reputation, and gate access. For production deployments, pay special attention to nonce replay protection, audience binding, and correct network configuration.
