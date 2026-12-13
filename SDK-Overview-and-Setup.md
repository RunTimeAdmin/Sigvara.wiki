# SDK Overview & Setup

<cite>
**Referenced Files in This Document**
- [standing.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/standing.ts)
- [x402.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/x402.ts)
- [tools.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/tools.ts)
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
- A check on a bare address before paying or hiring it, under an x402 client or in an agent framework's tools

The repository also documents the broader protocol: ERC-8004-based agent identity, computed reputation, staked accountability, slashing, and an oracle-driven scoring system.

This page describes the SDK in 1.0.0-alpha.25, published to npm on 13 December 2026. New since 1.0.0-alpha.24: the trust server's `ARC_TESTNET` preset names the USDC staking contract that Arc testnet moved to on 12 December, `0xf608922C76Ba5a93CE2B233310cE8DcE23A359C3`, so `sigvara-mcp` reads stakes from it by default. Nothing else changed in what the SDK does. New since 1.0.0-alpha.23: `requestValidation`, which opens the one validation request an ERC-8004 agent needs for Sigvara to answer it and refuses a second; `readValidation`, which reads the answer as `answered`, with the score and `lastUpdate`, `retired` or `none`, at a cost that does not grow with the agent's requests; `validationRequestFile`, which builds the request's URI and hash; and `ARC_TESTNET_VALIDATION`, the Arc testnet addresses. Nothing else changed. New since 1.0.0-alpha.22: `sigvaraX402Fetch` refuses a 402 whose `PAYMENT-REQUIRED` header is there but cannot be read or names no offer, where it used to check the body's offers alone; `verifyPaymentOutcome` refuses a signature over 1,024 bytes, as the oracles do; and `verifySignature` answers false for a DID whose address has a bad checksum, instead of throwing. New since 1.0.0-alpha.21: a 402 that `sigvaraX402Fetch` refuses has its body cancelled, so a seller that keeps sending no longer holds the connection open. New since 1.0.0-alpha.20: `sigvara_verify_evidence` finds a finalized root a few payments behind a long list again, trying up to 64 settlement cut-offs within 20,000 hashes, and `SigvaraVerifier` asks the RPC its chain id once, before its first read, and given a `chainId` refuses to read from an RPC that serves another chain, so `sigvara-mcp`'s first `sigvara_check_agent` makes 14 calls where it made 18. New since 1.0.0-alpha.19: `sigvara_check_agent` gives `score.band`, the band of the matured score in the bands sigvara.xyz/status counts every agent in, `SCORE_BANDS` and `scoreBand` are exported, and `sigvara-mcp` is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.RunTimeAdmin/sigvara) as `io.github.RunTimeAdmin/sigvara`. New since 1.0.0-alpha.18: a spent gate nonce stays marked past its window, `registerAgent` derives the didHash when no event decodes, and `sigvaraX402Fetch` refuses a 402 whose header or body is over 64 KiB or that makes more than 16 offers, and checks at most four sellers at a time. New since 1.0.0-alpha.17: `sigvara_verify_evidence` confirms a finalized root's payments in one read through Multicall3, with `SigvaraVerifier.verifyEvidenceMany`, so a long payment history no longer fails against a public RPC. New since 1.0.0-alpha.16: `evidenceLeaf`, `matchEvidenceRoot` and `sigvara_verify_evidence` read a payment that settled on a payment chain. New since 1.0.0-alpha.15: `SigvaraTrustCheck`, which asks the gate's question about a bare address, with no proof; `sigvaraX402Fetch`, which checks the seller before an x402 payment is signed; `sigvaraTrustTool` and `requireTrustedAgent`, for LangChain and its like; `minBond` on `SigvaraGate`, with its `below_bond` refusal; `challengeSecret` on `SigvaraGate`, which accepts only challenges the gate issued, with `generateChallenge` taking an optional fourth argument that makes the nonce; a spent nonce recorded for one agent and one audience, as a hash a `NonceStore` is handed where it was handed the nonce; and `SigvaraVerifier` keeping to 20 calls in a batch. New since 1.0.0-alpha.14: `sigvara-mcp`, a read-only MCP trust server for an agent's MCP host (see [MCP Gated Tools](MCP-Gated-Tools#the-other-direction-sigvara-mcp)), the evidence-root functions `evidenceLeaf`, `evidenceRoot` and `matchEvidenceRoot`, and reads on `SigvaraVerifier` for a trust check, `verifyEvidence` and `getEvidenceRoot` among them. New since 1.0.0-alpha.13: `profile: 'production'` on `SigvaraGate`, which makes the constructor refuse to build the gate until `instances` and `maxScoreAgeSeconds` are both set. New since 1.0.0-alpha.12: `atomicNonceStore`; the gate's `instances` setting, with which a gate set to `'multiple'` refuses to start without a nonce store with an atomic `consume()`; and `signPaymentOutcome` and `verifyPaymentOutcome`, which sign and check a payer's statement of whether one payment's work was delivered. New since 1.0.0-alpha.11: the agent's `signChallenge` is removed, so a call does not compile in TypeScript and throws in JavaScript, and `signChallengeFor` is the way to sign. New since 1.0.0-alpha.10: `verifySignature` requires the expected audience (see the [changelog](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/CHANGELOG.md)). These items are new since 1.0.0-alpha.9 (listed in the [changelog](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/CHANGELOG.md)): `signChallengeFor`, the 30 second read timeout, the parallel status and score read, the gate also checking the bond held now, the optional `maxScoreAgeSeconds` limit and its `stale_score` refusal, the refusal of a challenge dated in the future, the checks on a gate's `threshold`, `ttlSeconds` and `maxScoreAgeSeconds`, and the agent keeping its secret key in a private field.

**Section sources**
- [overview.md:1-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L1-L18)
- [SDK README.md:1-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L1-L11)

## Project Structure
At a high level, the SDK lives under `packages/sdk`. Its public API is re-exported from the package entry point, while domain modules implement agent identity, verification, gating, challenges, DID helpers, key utilities, types, and contract interaction.

```mermaid
graph TB
Entry["packages/sdk/src/index.ts<br/>Public exports"] --> Agent["agent.ts<br/>Agent identity + signing"]
Entry --> Verifier["verifier.ts<br/>On-chain reads + registration"]
Entry --> Gate["gate.ts<br/>Admission decision"]
Entry --> Standing["standing.ts<br/>SigvaraTrustCheck + standingDecision"]
Entry --> X402["x402.ts<br/>sigvaraX402Fetch"]
Entry --> Tools["tools.ts<br/>sigvaraTrustTool + requireTrustedAgent"]
Entry --> Types["types.ts<br/>Shared types"]
Verifier --> Abis["abis.ts (ABI bindings)"]
Verifier --> Did["did.ts (DID helpers)"]
Verifier --> Challenge["challenge.ts (payload handling)"]
Verifier --> Keys["keys.ts (key encoding)"]
```

**Diagram sources**
- [index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

**Section sources**
- [index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)

## Core Components
- **Agent**: Generates and holds an Ed25519 keypair, derives the agent’s DID and on-chain `didHash`, signs challenges, and exposes the bytes32 public key used during registration.
- **Verifier**: Connects to an RPC provider, reads identity and reputation data, verifies signatures against on-chain public keys, builds W3C-compliant DID Documents, and registers agents when called by an operator.
- **Gate**: Issues signed challenges, enforces nonce replay protection, validates proofs before it reads status or score (checking a proof costs one read of the agent's registered key), checks agent status and the bond held now (and, if you set `minBond`, a larger bond), compares the matured score against a threshold (and, if you set a limit, how old it is), and returns a structured result with a reason code.
- **Trust check**: `SigvaraTrustCheck` asks the gate's question about a bare address, with no proof. `sigvaraX402Fetch` puts it under an x402 client, and `sigvaraTrustTool` and `requireTrustedAgent` put it in an agent framework's tools.
- **Types**: Shared interfaces for contract addresses, agent identity, reputation data, challenge payloads, verifier configuration, and DID documents.

Key responsibilities:
- Identity: `SigvaraAgent` and DID helpers
- Authentication: challenge generation, signing, and verification
- Reputation: reading factors, total score, and threshold checks
- Stake: deposit helper for moving an agent from pending to active
- Gating: end-to-end admission logic with replay protection
- Paying or hiring: the gate's rule for a bare address

**Section sources**
- [agent.ts:7-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L125)
- [verifier.ts:89-453](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L89-L453)
- [gate.ts:218-445](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L218-L445)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

## Architecture Overview
The SDK sits between your application and the Sigvara protocol contracts. It does not compute reputation itself; it reads on-chain state and performs local cryptographic operations. The one exception is `sigvara-mcp`'s `sigvara_verify_evidence`, which also fetches an oracle's public `/evidence` list to check it against the chain.

```mermaid
graph TB
App["Your Application"] --> SDK["@sigvara/protocol-sdk"]
SDK --> Provider["ethers JsonRpcProvider"]
Provider --> RPC["RPC Endpoint"]
RPC --> Contracts
subgraph Contracts["Sigvara Contracts"]
Identity["SigvaraIdentity"]
Reputation["SigvaraReputation"]
Staking["SigvaraStaking"]
end
SDK --> Identity
SDK --> Reputation
SDK --> Staking
```

**Diagram sources**
- [verifier.ts:89-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L89-L139)
- [overview.md:104-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L104-L157)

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
- [package.json:21-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L21-L24)
- [package.json:1-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L14)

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

These values are passed into `SigvaraVerifier` and `SigvaraGate` configuration objects. Both also take an optional `timeoutMs`, a positive number of milliseconds that one chain read may take before it is abandoned. It defaults to 30000 (alpha.9 uses ethers' own default, which is five minutes).

**Section sources**
- [quickstart.md:17-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L17-L32)
- [verifier.ts:100-112](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L100-L112)
- [gate.ts:164-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L164-L216)

### Module Import Patterns
The SDK exposes:
- Classes: `SigvaraAgent`, `SigvaraVerifier`, `SigvaraGate`
- Functions: `registerAgent`, `depositStake`, `atomicNonceStore`, `generateChallenge`, `signChallenge`, `verifyChallenge`, `parseChallengePayload`, `isChallengeExpired`
- Payment outcomes (from 1.0.0-alpha.13): `signPaymentOutcome`, `verifyPaymentOutcome` and `paymentOutcomeDomain`, the constants `PAYMENT_OUTCOME_TYPES`, `OUTCOME_DELIVERED`, `OUTCOME_NOT_DELIVERED` and `MAX_OUTCOME_DEADLINE_SECONDS`, and their types
- DID helpers: `computeDidHash`, `formatDid`, `parseDid`
- Key utilities: base58/hex conversion, seed/keypair helpers, bytes32/public-key conversions
- Evidence roots (from 1.0.0-alpha.15): `evidenceLeaf`, `evidenceLayers`, `evidenceRoot`, `evidenceProof`, `matchEvidenceRoot` and `outcomeCode`
- Before paying or hiring (from 1.0.0-alpha.16): `SigvaraTrustCheck`, `standingDecision`, `sigvaraX402Fetch`, `x402OffersFrom`, `X402SellerRefused`, `sigvaraTrustTool`, `requireTrustedAgent`, `UntrustedAgentError` and `TRUST_TOOL_SCHEMA`, and the types `TrustCheckConfig`, `TrustVerdict`, `TrustReason`, `StandingReason` and `X402Offer`
- ERC-8004 validation answers (from 1.0.0-alpha.24): `requestValidation`, `readValidation`, `validationRequestFile` and `ARC_TESTNET_VALIDATION`, and the types `ValidationDeployment`, `ValidationRequestFile`, `RequestValidationResult` and `SigvaraValidation`
- Types: `ContractAddresses`, `AgentIdentity`, `ReputationData`, `Challenge`, `ParsedChallenge`, `VerifierConfig`, `DidDocument`, `VerificationMethod`, `AgentStatus`, and from 1.0.0-alpha.15 `SlashState`, `PendingScore`, `PendingWithdrawal`, `SlashProposal`, `EvidenceRecord` and `RootMatch`

Import from the package root rather than internal files. The exception is the trust server: `createTrustServer` and `serveStdio` are only in `@sigvara/protocol-sdk/dist/mcp`, kept out of the main entry because they use Node's `readline`. The two newer constants, `MAX_FUTURE_SKEW_SECONDS` (60, in `challenge.ts`) and `DEFAULT_RPC_TIMEOUT_MS` (30000, in `verifier.ts`), are exported from their modules but not re-exported from the package root. From 1.0.0-alpha.25 the trust server's `ARC_TESTNET` preset names the USDC staking contract, `0xf608922C76Ba5a93CE2B233310cE8DcE23A359C3` ([mcp.ts:40-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/mcp.ts#L40-L50)). 1.0.0-alpha.24 and earlier name the SVR staking contract retired on 12 December 2026, `0xA69d62B2a6774D21A2c15d5d83b27277eD31d35B`, so a trust server built from one of them, the `sigvara-mcp` command included, reads every agent's bond from that contract unless it is given the USDC one, as `addresses.staking` to `createTrustServer` or as `SIGVARA_STAKING` for `sigvara-mcp` ([mcp-cli.ts:33-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/mcp-cli.ts#L33-L39)).

**Section sources**
- [index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)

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
- [agent.ts:43-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L43-L68)
- [verifier.ts:468-516](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L468-L516)
- [overview.md:332-352](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L332-L352)

**Section sources**
- [agent.ts:7-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L125)
- [verifier.ts:468-516](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L468-L516)

### Cryptographic Operations
The SDK handles:
- Ed25519 keypair generation
- Signing challenge payloads
- Verifying signatures against on-chain public keys
- Converting between hex, bytes32, base58, and multibase representations

Challenge-response flow:
1. Verifier issues a challenge payload bound to the prover’s DID and an audience.
2. Prover signs the payload with its Ed25519 private key. `signChallengeFor(payload, audience)` does this only if the payload is a v2 challenge naming the prover and exactly the audience the prover passes, and otherwise throws and signs nothing. The agent's `signChallenge(payload)` signed whatever it was handed and is removed in 1.0.0-alpha.12 (alpha.9 has only `signChallenge`, so on alpha.9 check the audience yourself before you sign).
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
- [agent.ts:70-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L70-L124)
- [verifier.ts:338-427](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L338-L427)
- [overview.md:361-384](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L361-L384)

**Section sources**
- [agent.ts:70-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L70-L124)
- [verifier.ts:338-427](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L338-L427)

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
- [verifier.ts:163-220](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L163-L220)
- [SDK README.md:83-85](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L83-L85)

### Gate: Admission Decision
`SigvaraGate` combines identity proof, replay protection, status checks, and reputation into one decision. It returns:
- `ok`: whether the agent is admitted
- `reason`: one of `bad_proof`, `replayed`, `not_active`, `below_bond` (only when `minBond` is set), `stale_score` (only when `maxScoreAgeSeconds` is set), `below_threshold`
- `score`: the agent’s on-chain score when available
- `threshold`: the configured threshold
- `did`: the agent’s DID

Nonce handling:
- Default store is per process
- For multiple instances, provide a shared `NonceStore` with atomic `consume` semantics and set `instances: 'multiple'`, which refuses to start the gate without one. `atomicNonceStore(setIfAbsent)` builds such a store from any atomic insert-if-absent, such as a Redis `SET NX` (both from 1.0.0-alpha.13)
- A spent nonce is recorded for one agent and one audience: the store is handed a hash of agent, audience and nonce (from 1.0.0-alpha.16). Nothing about a store needs to change

Construction and reads (new in 1.0.0-alpha.10):
- `new SigvaraGate(...)` throws when `threshold` is not a finite number of 0 or more, or `ttlSeconds` or `maxScoreAgeSeconds` is not a positive number. A `NaN` threshold, such as `Number(process.env.X)` with `X` unset, would otherwise admit every active agent that can prove its key
- The status, the bond held now and the score are read together once the proof and the nonce have passed, so an admit costs two round trips and not three. Standing is still named before score. An agent whose bond is under the minimum in force now is refused as `not_active`
- `maxScoreAgeSeconds` (optional, off by default) refuses a score proposed longer ago than that, or never, as `stale_score`, after standing and before the number. A healthy score reaches two of your oracle's proposals apart just before the next one lands, about 15 hours on Arc testnet and about two days on a daily epoch, so choose more than that: a day (`86_400`) on Arc testnet, and three days on a daily epoch to tolerate one late epoch (see [Gate Access Control](Gate-Access-Control#how-old-a-score-may-be)). It costs one more read per admit

Deployment settings:
- `instances` (from 1.0.0-alpha.13) says how many processes serve the gate. It defaults to `'single'`; `'multiple'` makes the constructor throw unless the `nonceStore` has a `consume()`, which must be atomic and shared by every instance
- `profile: 'production'` (from 1.0.0-alpha.14) makes the constructor throw until `instances` and `maxScoreAgeSeconds` are both set, and names everything missing in one error. Any other `profile` value throws too, so `'prod'` read from an environment variable does not build an unchecked gate
- `minBond` (from 1.0.0-alpha.16) refuses an agent holding less, as `below_bond`, after `not_active` and before `stale_score`. It is in the stake token's base units (6 decimals for USDC, on Arc mainnet and on Arc testnet since 12 December 2026), as a bigint or a string of digits, and a number is refused. It compares the same number as `SigvaraReader.isTrusted(agent, minScore, minBond)` and costs one more read per admit, only when set
- `challengeSecret` (from 1.0.0-alpha.16, at least 32 characters) makes the gate accept only challenges it issued, with no state shared between instances, and refuse any other as `bad_proof` before any read. Give every instance of a gate the same secret

```mermaid
flowchart TD
Start(["admit(did, challenge, signature)"]) --> Parse["Parse signed payload"]
Parse --> Issued{"Issued here? Only if challengeSecret is set"}
Issued --> |No| BadProof
Issued --> |Yes| Verify["Verify signature + audience + expiry"]
Verify --> |Invalid| BadProof["Return bad_proof"]
Verify --> Nonce["Check nonce uniqueness"]
Nonce --> |Seen| Replayed["Return replayed"]
Nonce --> Status["Check isActive() and hasMinimumStake()"]
Status --> |False| NotActive["Return not_active"]
Status --> Score["Read getTotalScore()"]
Score --> Bond{"Holds less than minBond? Only if minBond is set"}
Bond --> |Yes| BelowBond["Return below_bond"]
Bond --> |No| Fresh{"Score too old? Only if maxScoreAgeSeconds is set"}
Fresh --> |Yes| Stale["Return stale_score"]
Fresh --> |No| Threshold{"Score >= threshold?"}
Threshold --> |No| Below["Return below_threshold"]
Threshold --> |Yes| Admit["Return ok=true"]
```

**Diagram sources**
- [gate.ts:328-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L328-L444)

**Section sources**
- [gate.ts:8-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L8-L58)
- [gate.ts:164-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L164-L300)
- [gate.ts:328-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L328-L444)

### Before Paying or Hiring
The gate asks a caller to prove who it is. To decide whether to pay or hire an address, what matters is who the money goes to. `SigvaraTrustCheck` (from 1.0.0-alpha.16) asks the gate's question with no proof, and takes `rpcUrl`, `addresses`, `chainId` and `minScore`, with optional `minBond`, `maxScoreAgeSeconds` and `timeoutMs`. `check(agent)` returns `{ ok, agent, reason?, detail?, score? }`, with `not_an_address` as one more reason. A failed read throws, with URLs removed, since it is neither a yes nor a no.

`sigvaraX402Fetch(fetch, trust)` goes underneath an x402 client, `sigvaraTrustTool` takes LangChain's `tool` from you, and `requireTrustedAgent` wraps a function of yours that you then hand to `tool`, so neither x402 nor LangChain becomes a dependency of the SDK. [TypeScript SDK](TypeScript-SDK#before-paying-or-hiring-sigvaratrustcheck) has the detail.

**Section sources**
- [standing.ts:107-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/standing.ts#L107-L168)
- [x402.ts:113-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/x402.ts#L113-L155)
- [tools.ts:37-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/tools.ts#L37-L82)
- [SDK README.md:295-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L295-L364)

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
- [quickstart.md:55-131](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L55-L131)

#### Browser
1. Add `@sigvara/protocol-sdk` to your project dependencies.
2. Configure an RPC endpoint and contract addresses in your app settings.
3. Use `SigvaraAgent` for client-side signing if your agent runs in the browser.
4. Use `SigvaraVerifier` or `SigvaraGate` on the server side for secure verification and reputation checks.
5. If running verification in the browser, ensure your bundler supports `ethers` and `tweetnacl` and provides a `crypto` module for Node's `randomBytes`.

Note: The package metadata does not declare a CDN entry point; treat it as a normal npm module.

**Section sources**
- [package.json:1-14](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L1-L14)
- [SDK README.md:60-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L60-L75)

#### React Applications
1. Install the SDK and ethers in your React project.
2. Store RPC endpoints and contract addresses in environment variables.
3. Create a verifier instance for on-chain reads.
4. For agent-facing flows, generate and sign challenges in the browser using `SigvaraAgent`.
5. For admission decisions, prefer server-side verification with `SigvaraGate` to keep nonces and secrets safe.
6. If you need client-side gating, provide a distributed nonce store implementation through the `NonceStore` interface.

**Section sources**
- [gate.ts:71-88](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L71-L88)
- [SDK README.md:135-293](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L135-L293)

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
- [verifier.ts:181-192](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L181-L192)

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
  - A read gives up after 30 seconds and `timeoutMs` changes that. On alpha.9 ethers waits five minutes

**Section sources**
- [SDK README.md:11](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L11)
- [quickstart.md:17-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L17-L32)
- [gate.ts:230-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L230-L300)
- [verifier.ts:391-427](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L391-L427)

## Dependency Analysis
The SDK depends on:
- `ethers` for RPC connectivity, contract interactions, and signing
- `tweetnacl` for Ed25519 cryptography

Internal module relationships:
- `index.ts` re-exports the public surface
- `agent.ts` depends on key utilities, DID helpers, and challenge functions
- `verifier.ts` depends on ABIs, DID helpers, challenge functions, key utilities, and types
- `gate.ts` depends on `verifier.ts`, challenge functions and `standing.ts`
- `standing.ts` depends on `verifier.ts` and DID helpers
- `x402.ts` and `tools.ts` take a trust check as an argument and import only its types
- `types.ts` is consumed across modules

```mermaid
graph LR
Index["index.ts"] --> Agent["agent.ts"]
Index --> Verifier["verifier.ts"]
Index --> Gate["gate.ts"]
Index --> Standing["standing.ts"]
Index --> X402["x402.ts"]
Index --> Tools["tools.ts"]
Gate --> Standing
Standing --> Verifier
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
- [index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)
- [agent.ts:1-5](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L5)
- [verifier.ts:1-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L24)
- [gate.ts:2-6](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L2-L6)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

**Section sources**
- [package.json:21-24](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/package.json#L21-L24)
- [index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)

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
  - Confirm the challenge has not expired. A payload dated more than 60 seconds ahead of the verifier's clock is refused as well.
- Gate returns `replayed`:
  - Issue a fresh challenge; do not reuse a previous response.
  - Implement a shared nonce store if running multiple instances, and set `instances: 'multiple'` so the gate refuses to start without one.
- `new SigvaraGate(...)` throws:
  - Read the message. It names a `threshold`, `ttlSeconds` or `maxScoreAgeSeconds` that is not a usable number, an `instances` or `profile` value it does not accept, `instances: 'multiple'` with no `consume()` on the `nonceStore`, a `minBond` that is not a bigint or a string of digits, a `challengeSecret` shorter than 32 characters, or, with `profile: 'production'`, each setting still missing.
- Gate returns `not_active`:
  - The agent is unbonded (or bonded below the minimum stake in force now), suspended, or slashed. Fix the standing issue before adjusting reputation.
- Gate returns `below_bond` (only when `minBond` is set):
  - The agent is active and holds the protocol's minimum, but less than this gate asks for. A higher score would not change that.
- Gate returns `stale_score` (only when `maxScoreAgeSeconds` is set):
  - The score was proposed longer ago than the limit, or never. Check that the oracle is running and proposing, and that the limit is more than two of its proposals apart. Finalizing late does not make an old score read as new. The number itself is not the problem.
- Gate returns `below_threshold`:
  - Increase verified activity and reputation over time; the matured score climbs toward the earned score.

**Section sources**
- [verifier.ts:468-516](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L468-L516)
- [gate.ts:35-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L35-L58)
- [gate.ts:362-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L362-L444)

## Conclusion
The Sigvara TypeScript SDK is a focused client library for agent identity, cryptographic authentication, and reputation-aware admission decisions. Install it as a normal npm package, configure an RPC endpoint and contract addresses for your chosen network, and use the provided classes to manage agents, verify signatures, read reputation, and gate access. For production deployments, pay special attention to nonce replay protection, audience binding, and correct network configuration.
