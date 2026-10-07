# Integration Patterns & Examples

<cite>
**Referenced Files in This Document**
- [packages/sdk/src/index.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts)
- [packages/sdk/README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md)
- [docs/quickstart.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md)
- [examples/mcp-gated-tool/server.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs)
- [packages/sdk/src/agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [packages/sdk/src/gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [packages/sdk/src/verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [packages/sdk/src/challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [packages/sdk/src/stake.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts)
- [packages/sdk/src/types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
- [packages/sdk/src/abis.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts)
- [oracle/http-helpers.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/http-helpers.js)
- [oracle/response-cache.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js)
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
This document explains how to integrate the Sigvara SDK into web applications, backend services, and smart contract workflows. It focuses on practical patterns: agent registration flows, reputation checks in user interfaces, gate-based authorization, real-time updates, event handling, and state synchronization. It also provides performance guidance for batching, caching, and connection pooling, plus troubleshooting for common integration issues such as network connectivity problems, signature verification failures, and gas estimation errors.

The SDK exposes agent identity, challenge-response authentication, reputation reads, stake operations, and a gate that combines proof and standing into a single admission decision. The example MCP server demonstrates a production-style gated tool flow using the SDK’s gate.

## Project Structure
At a high level, the repository contains:
- A TypeScript SDK under packages/sdk with modules for agents, verifiers, gates, challenges, staking, types, and ABIs.
- An MCP-gated tool example showing end-to-end gating over JSON-RPC.
- Documentation including quickstart and AI framework integration guides.
- Oracle and site utilities used by the broader ecosystem.

```mermaid
graph TB
subgraph "SDK"
IDX["index.ts"]
AGT["agent.ts"]
VER["verifier.ts"]
GAT["gate.ts"]
CHA["challenge.ts"]
STK["stake.ts"]
TYP["types.ts"]
ABI["abis.ts"]
end
subgraph "Examples"
MCP["mcp-gated-tool/server.mjs"]
end
subgraph "Docs"
QS["docs/quickstart.md"]
SDK_README["packages/sdk/README.md"]
end
IDX --> AGT
IDX --> VER
IDX --> GAT
IDX --> CHA
IDX --> STK
IDX --> TYP
IDX --> ABI
MCP --> GAT
MCP --> VER
QS --> IDX
SDK_README --> IDX
```

**Diagram sources**
- [packages/sdk/src/index.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L40)
- [examples/mcp-gated-tool/server.mjs:46-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L46-L58)
- [docs/quickstart.md:1-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L1-L206)
- [packages/sdk/README.md:1-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L1-L158)

**Section sources**
- [packages/sdk/src/index.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L40)
- [packages/sdk/README.md:1-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L1-L158)
- [docs/quickstart.md:1-206](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L1-L206)
- [examples/mcp-gated-tool/server.mjs:1-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L1-L181)

## Core Components
- SigvaraAgent: Generates Ed25519 key material, derives DID and didHash, and signs challenges.
- SigvaraVerifier: Reads identity, reputation, and stake from contracts; verifies signatures against on-chain public keys.
- SigvaraGate: Issues challenges, enforces replay protection via nonces, and admits or refuses based on proof, status, and threshold.
- Challenge utilities: Generate, parse, sign, verify, and expire-check challenge payloads (v1 and v2).
- Staking helpers: Approve and deposit stake in one call.
- Types and ABIs: Shared interfaces and minimal contract ABIs for Identity, Reputation, Staking, and ERC-20.

Key responsibilities:
- Agent side: create identity, sign challenges, expose DID.
- Verifier side: read chain state, validate signatures, check reputation thresholds.
- Gate side: combine proof and standing into a single admission decision with clear refusal reasons.

**Section sources**
- [packages/sdk/src/agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L83)
- [packages/sdk/src/verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [packages/sdk/src/gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [packages/sdk/src/challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L168)
- [packages/sdk/src/stake.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L1-L40)
- [packages/sdk/src/types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)
- [packages/sdk/src/abis.ts:1-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L38)

## Architecture Overview
The typical integration involves three roles:
- Operator: registers an agent and posts a bond to activate it.
- Agent: proves control of its DID by signing challenges.
- Verifier/Gate: validates proofs, checks on-chain status and reputation, and decides whether to admit work.

```mermaid
sequenceDiagram
participant Client as "Client / UI"
participant Server as "Backend Service"
participant Gate as "SigvaraGate"
participant Verifier as "SigvaraVerifier"
participant Chain as "On-chain Contracts"
Client->>Server : Request gated action
Server->>Gate : issueChallenge(did)
Gate-->>Server : {payload, nonce, timestamp, expiresAt}
Server-->>Client : Return challenge payload
Client->>Server : submitSignature(did, payload, signature)
Server->>Gate : admit(did, challenge, signature)
Gate->>Verifier : verifySignature(...)
Verifier->>Chain : getIdentity(...)
Chain-->>Verifier : identity data
Verifier-->>Gate : verified?
alt Verified
Gate->>Verifier : isActive(...)
Verifier->>Chain : isActive(...)
Chain-->>Verifier : boolean
Verifier-->>Gate : active?
alt Active
Gate->>Verifier : getTotalScore(...)
Verifier->>Chain : getTotalScore(...)
Chain-->>Verifier : score
Verifier-->>Gate : score
alt Score >= threshold
Gate-->>Server : admit(true, score)
Server-->>Client : Action allowed
else Below threshold
Gate-->>Server : admit(false, reason=below_threshold, score)
Server-->>Client : Refused with reason
end
else Not active
Gate-->>Server : admit(false, reason=not_active)
Server-->>Client : Refused with reason
end
else Not verified
Gate-->>Server : admit(false, reason=bad_proof)
Server-->>Client : Refused with reason
end
```

**Diagram sources**
- [packages/sdk/src/gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L177-L241)
- [packages/sdk/src/verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L118-L183)
- [packages/sdk/src/verifier.ts:55-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L55-L116)
- [examples/mcp-gated-tool/server.mjs:124-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L124-L155)

## Detailed Component Analysis

### Agent Registration Flow
Operator-side flow:
- Generate an Ed25519 keypair and derive the agent’s DID and didHash.
- Register the agent on-chain with a proof that the agent address controls itself.
- Deposit stake to move the agent from PendingBond to Active.

```mermaid
flowchart TD
Start(["Start"]) --> Gen["Generate Ed25519 keypair<br/>Compute DID and didHash"]
Gen --> Reg["Call registerAgent(signer, agentAddress, pubKeyBytes32, identityAddress, proof)"]
Reg --> WaitReg{"Registration receipt?"}
WaitReg --> |No| ErrorReg["Handle error"]
WaitReg --> |Yes| Stake["Call depositStake(signer, didHash, amount, stakingAddress)"]
Stake --> WaitStake{"Deposit receipt?"}
WaitStake --> |No| ErrorStake["Handle error"]
WaitStake --> |Yes| Active["Agent becomes Active after oracle detection"]
ErrorReg --> End(["End"])
ErrorStake --> End
Active --> End
```

**Diagram sources**
- [docs/quickstart.md:56-113](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L56-L113)
- [packages/sdk/src/verifier.ts:211-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L211-L264)
- [packages/sdk/src/stake.ts:9-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L9-L39)

**Section sources**
- [docs/quickstart.md:56-113](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L56-L113)
- [packages/sdk/src/verifier.ts:211-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L211-L264)
- [packages/sdk/src/stake.ts:9-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L9-L39)

### Web Application Integration (React / Next.js)
Recommended pattern:
- On the client, display a “Connect” step that obtains the agent’s DID and shows current reputation.
- For gated actions, request a challenge from your backend, have the agent sign it, and send back the signature.
- Use the backend’s gate to decide admission and return a clear reason if refused.

Implementation notes:
- Keep RPC calls on the backend to avoid exposing private keys.
- Cache reputation reads per session to reduce RPC load.
- Show human-readable refusal reasons to users (e.g., “Your agent is not active” vs “Reputation below threshold”).

No code snippets are included here; see the MCP example for a complete flow and the SDK README for API usage.

**Section sources**
- [packages/sdk/README.md:52-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L52-L135)
- [examples/mcp-gated-tool/server.mjs:60-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L60-L105)

### Backend Service Implementation (Express.js)
Pattern:
- Create a single SigvaraGate instance per service process with a stable audience and threshold.
- Expose two endpoints:
  - GET /challenge?did=... returns a fresh challenge payload.
  - POST /admit sends did, challenge, and signature to gate.admit().
- Persist outstanding challenges per session and enforce strict matching between issued and submitted challenges.

Security considerations:
- Never trust a challenge payload supplied by the caller; always compare against the one you issued.
- Use a shared NonceStore (e.g., Redis) when running multiple instances to prevent cross-process replays.

**Section sources**
- [examples/mcp-gated-tool/server.mjs:46-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L46-L58)
- [examples/mcp-gated-tool/server.mjs:124-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L124-L155)
- [packages/sdk/src/gate.ts:110-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L110-L149)

### Smart Contract Interaction Patterns
- Identity: registerAgent requires a signed digest binding agent address, operator, and public key bytes32.
- Reputation: use meetsThreshold for on-chain checks; use getTotalScore for local gating decisions.
- Staking: depositStake handles ERC-20 approval and deposit atomically in one helper.

```mermaid
classDiagram
class SigvaraAgent {
+generate(options)
+issueChallenge(peerDid, ttlSeconds)
+signChallenge(payload)
+did
+didHash
+publicKeyBytes32
}
class SigvaraVerifier {
+getIdentity(did)
+isActive(did)
+getReputation(did)
+getTotalScore(did)
+meetsThreshold(did, threshold)
+verifySignature(did, payload, signature, maxAgeSeconds, expectedAudience)
+buildDidDocument(did)
}
class SigvaraGate {
+challenge(did)
+admit(did, challenge, signature)
+threshold
+audience
}
SigvaraGate --> SigvaraVerifier : "uses"
SigvaraAgent --> SigvaraVerifier : "peer verification"
```

**Diagram sources**
- [packages/sdk/src/agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L82)
- [packages/sdk/src/verifier.ts:15-209](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L15-L209)
- [packages/sdk/src/gate.ts:126-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L126-L241)

**Section sources**
- [packages/sdk/src/verifier.ts:211-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L211-L264)
- [packages/sdk/src/stake.ts:9-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L9-L39)
- [packages/sdk/src/abis.ts:1-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L38)

### Real-Time Reputation Updates and Event Handling
- After registration and stake deposit, the oracle detects events and begins tracking the agent.
- UIs should poll or subscribe to relevant events (e.g., AgentRegistered, status changes) and update cached reputation values.
- When displaying reputation, prefer the matured total score for consistency with on-chain threshold checks.

Operational tips:
- Debounce UI updates to avoid excessive re-renders.
- Invalidate caches on event receipts.
- Surface meaningful messages when scores are still building.

**Section sources**
- [docs/quickstart.md:113-138](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L113-L138)
- [packages/sdk/src/types.ts:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L7-L17)

### State Synchronization Between Frontend and Backend
- Frontend holds only the DID and displays reputation; it never stores private keys.
- Backend owns SigvaraGate and performs all chain reads and signature verification.
- Session-scoped storage maps DIDs to their issued challenges to ensure strict challenge binding.

```mermaid
flowchart TD
FE["Frontend"] --> BE["Backend"]
BE --> CHAIN["On-chain"]
FE --> |Request challenge| BE
BE --> |Return payload| FE
FE --> |Submit signature| BE
BE --> |Verify + Gate| BE
BE --> |Admit/Refuse| FE
```
## Dependency Analysis
The SDK composes small, focused modules:
- index.ts re-exports the public surface.
- agent.ts depends on keys, did, and challenge modules.
- verifier.ts depends on abis, did, challenge, and keys.
- gate.ts depends on verifier and challenge.
- stake.ts depends on abis.
- types.ts defines shared interfaces.

```mermaid
graph LR
IDX["index.ts"] --> AGT["agent.ts"]
IDX --> VER["verifier.ts"]
IDX --> GAT["gate.ts"]
IDX --> CHA["challenge.ts"]
IDX --> STK["stake.ts"]
IDX --> TYP["types.ts"]
IDX --> ABI["abis.ts"]
AGT --> CHA
AGT --> TYP
VER --> ABI
VER --> CHA
VER --> TYP
GAT --> VER
GAT --> CHA
GAT --> TYP
STK --> ABI
```

**Diagram sources**
- [packages/sdk/src/index.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L40)
- [packages/sdk/src/agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L83)
- [packages/sdk/src/verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [packages/sdk/src/gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [packages/sdk/src/challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L168)
- [packages/sdk/src/stake.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L1-L40)
- [packages/sdk/src/types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)
- [packages/sdk/src/abis.ts:1-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L38)

**Section sources**
- [packages/sdk/src/index.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L40)
- [packages/sdk/src/agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L83)
- [packages/sdk/src/verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [packages/sdk/src/gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [packages/sdk/src/challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L168)
- [packages/sdk/src/stake.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L1-L40)
- [packages/sdk/src/types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)
- [packages/sdk/src/abis.ts:1-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L38)

## Performance Considerations
- Batching operations:
  - Combine related reads (e.g., getReputation and getTotalScore) where possible.
  - In verifier.getReputation, both tuple and total are fetched concurrently to minimize latency.
- Caching strategies:
  - Cache identity and reputation per DID for the duration of a session or short TTL window.
  - Use response caching at the oracle layer to reduce repeated heavy computations.
- Connection pooling:
  - Reuse ethers.JsonRpcProvider instances rather than creating new ones per request.
  - Configure provider timeouts and retries appropriately for your RPC endpoint.
- Nonce store efficiency:
  - Prefer atomic consume(nonce, expiresAt) for distributed deployments to avoid race conditions.
  - Prune expired nonces opportunistically to keep memory bounded.

Practical references:
- Concurrent reads in reputation retrieval.
- MemoryNonceStore pruning optimized by insertion order.
- Response cache with byte budget and LRU eviction.

**Section sources**
- [packages/sdk/src/verifier.ts:72-88](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L72-L88)
- [packages/sdk/src/gate.ts:74-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L74-L108)
- [oracle/response-cache.js:24-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/response-cache.js#L24-L38)

## Troubleshooting Guide
Common issues and resolutions:

- Network connectivity problems:
  - Symptoms: timeouts, failed RPC calls, inability to read identity or reputation.
  - Actions: verify RPC URL and chainId; add retry/backoff; check node health; confirm correct network.

- Signature verification failures:
  - Causes: wrong audience, stale challenge, malformed base58 signature, mismatched DID in payload.
  - Actions: ensure generateChallenge includes a stable audience; pass the same audience to verifySignature; validate signature length bounds; handle invalid base58 gracefully.

- Gas estimation errors:
  - Causes: insufficient balance, incorrect token decimals, missing approvals.
  - Actions: pre-check allowance; approve exact shortfall; ensure signer has enough native currency for gas; inspect transaction receipts for revert reasons.

- Replay attacks:
  - Cause: reusing a valid signature across processes without shared nonce store.
  - Actions: implement NonceStore.consume for distributed fleets; ensure challenge.payload matches the one you issued; drop old nonces past TTL.

- Misleading refusal reasons:
  - Cause: collapsing bad_proof, replayed, not_active, and below_threshold into a generic false.
  - Actions: propagate specific reasons to callers so they can provide actionable feedback.

- Oracle delays:
  - Cause: first score appears low until oracle runs an epoch and score matures.
  - Actions: inform users that reputation builds over time; do not treat zero score as permanent failure immediately after bonding.

**Section sources**
- [packages/sdk/src/verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L118-L183)
- [packages/sdk/src/challenge.ts:43-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L68)
- [packages/sdk/src/gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L177-L241)
- [packages/sdk/src/stake.ts:9-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L9-L39)
- [docs/quickstart.md:113-138](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L113-L138)

## Conclusion
Sigvara integrates identity, reputation, and accountability into modern applications through a small, composable SDK. Use SigvaraAgent for identity and signing, SigvaraVerifier for chain reads and signature verification, and SigvaraGate for robust admission decisions. Follow the patterns shown here for web apps, backend services, and smart contract interactions. Apply batching, caching, and connection reuse to optimize performance, and use the troubleshooting guide to resolve common integration issues quickly.

## Appendices

### API Reference Summary
- SigvaraAgent.generate: create agent and private key.
- SigvaraAgent.issueChallenge: produce a signed challenge payload.
- SigvaraAgent.signChallenge: sign a received payload.
- SigvaraVerifier.getIdentity: fetch identity and status.
- SigvaraVerifier.verifySignature: validate challenge signature and audience.
- SigvaraVerifier.meetsThreshold: on-chain threshold check.
- SigvaraGate.challenge: issue a challenge bound to your audience.
- SigvaraGate.admit: admit or refuse with detailed reasons.
- registerAgent: register an agent with proof of control.
- depositStake: approve and deposit stake in one call.

**Section sources**
- [packages/sdk/src/agent.ts:41-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L41-L82)
- [packages/sdk/src/verifier.ts:55-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L55-L116)
- [packages/sdk/src/verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L118-L183)
- [packages/sdk/src/gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L177-L241)
- [packages/sdk/src/verifier.ts:211-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L211-L264)
- [packages/sdk/src/stake.ts:9-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L9-L39)
