# AI Framework Integration

<cite>
**Referenced Files in This Document**
- [ai-frameworks.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md)
- [index.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
- [server.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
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
This document explains how to integrate Sigvara with popular AI frameworks and build reputation-aware agents that verify counterparties before sensitive operations. It covers:
- SDK patterns for identity, challenge-response authentication, and reputation checks
- Patterns for LangChain, AutoGen, CrewAI, and TypeScript/Node.js integrations
- Building gated toolchains where trust is enforced before execution
- Configuration templates, environment variables, and deployment considerations
- Performance optimization strategies for high-frequency reputation checks
- Testing approaches and debugging techniques for reputation-related issues

The integration pattern is consistent across frameworks:
- Create a deterministic agent identity at startup
- Audit actions by including the agent DID in audit events
- Verify signatures and reputation thresholds before trusting or delegating work

**Section sources**
- [ai-frameworks.md:1-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L1-L18)
- [ai-frameworks.md:269-278](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L269-L278)

## Project Structure
At a high level, the repository provides:
- A TypeScript SDK exposing identity, verification, gating, challenges, and types
- Example MCP server demonstrating a reputation-gated tool
- Oracle service computing and serving reputation data
- Documentation describing the reputation model and framework integration patterns

```mermaid
graph TB
subgraph "SDK"
IDX["index.ts"]
AGT["agent.ts"]
VER["verifier.ts"]
GAT["gate.ts"]
CHA["challenge.ts"]
TYP["types.ts"]
end
subgraph "Examples"
MCP["server.mjs"]
end
subgraph "Oracle"
ORA["index.js"]
end
subgraph "Docs"
AF["ai-frameworks.md"]
RM["reputation-model.md"]
end
IDX --> AGT
IDX --> VER
IDX --> GAT
IDX --> CHA
IDX --> TYP
MCP --> GAT
MCP --> VER
ORA --> RM
AF --> IDX
AF --> VER
```

**Diagram sources**
- [index.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L40)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L83)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L168)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)
- [server.mjs:1-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L1-L181)
- [index.js:1-800](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L800)
- [ai-frameworks.md:1-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L1-L286)
- [reputation-model.md:1-410](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L410)

**Section sources**
- [index.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L40)
- [ai-frameworks.md:1-286](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L1-L286)

## Core Components
The SDK exposes cohesive primitives for building reputation-aware agents:
- Identity and signing: `SigvaraAgent` generates keys, derives DIDs, and signs challenges
- Verification: `SigvaraVerifier` reads on-chain identity and reputation, verifies signatures, and checks thresholds
- Gating: `SigvaraGate` issues nonces, enforces replay protection, validates proofs, and admits/refuses based on status and score
- Challenge protocol: `generateChallenge`, `signChallenge`, `verifyChallenge`, payload parsing, and expiry checks
- Types: shared interfaces for contracts, statuses, reputation data, challenges, and verifier configuration

Key responsibilities:
- `SigvaraAgent`: deterministic DID derivation, Ed25519 key management, challenge issuance/signing
- `SigvaraVerifier`: RPC provider, contract wrappers, signature verification, reputation queries
- `SigvaraGate`: nonce store abstraction, audience binding, admission logic with clear refusal reasons
- `challenge.*`: v1/v2 payloads, base58 signatures, expiration semantics
- `types.*`: contract addresses, agent status, reputation fields, challenge structures

**Section sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L82)
- [verifier.ts:15-209](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L15-L209)
- [gate.ts:126-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L126-L241)
- [challenge.ts:43-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L168)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)

## Architecture Overview
The recommended architecture for reputation-aware AI agents:
- Agents generate a DID and sign challenges when challenged by peers or services
- Services gate access by verifying signatures and checking on-chain reputation thresholds
- Auditing is performed per action, typically fire-and-forget, to preserve critical-path performance
- Reputation is computed off-chain by the oracle and served via on-chain contracts

```mermaid
sequenceDiagram
participant Client as "AI Agent"
participant Service as "Gated Service"
participant Gate as "SigvaraGate"
participant Verifier as "SigvaraVerifier"
participant Chain as "On-chain Contracts"
Client->>Service : "tools/call restricted_search(did, query)"
Service->>Gate : "challenge(did)"
Gate-->>Service : "{payload, expiresAt, audience}"
Service-->>Client : "challenge response"
Client->>Client : "signChallenge(payload)"
Client->>Service : "restricted_search(did, challenge, signature, query)"
Service->>Gate : "admit(did, challenge, signature)"
Gate->>Verifier : "verifySignature(...)"
Verifier->>Chain : "read identity + signature verify"
Verifier-->>Gate : "verified?"
Gate->>Verifier : "isActive(did)"
Verifier->>Chain : "read status"
Verifier-->>Gate : "active?"
Gate->>Verifier : "getTotalScore(did)"
Verifier->>Chain : "read matured score"
Verifier-->>Gate : "score"
Gate-->>Service : "admit result (ok, reason, score)"
Service-->>Client : "work or refusal"
```

**Diagram sources**
- [server.mjs:107-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L107-L157)
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L177-L241)
- [verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L118-L183)

## Detailed Component Analysis

### SDK Class Model
```mermaid
classDiagram
class SigvaraAgent {
-keyPair
-_agentAddress
-_chainId
-_challengeTtl
+constructor(options)
+static generate(options)
+agentAddress
+did
+didHash
+publicKeyBytes32
+issueChallenge(peerDid, ttlSeconds)
+signChallenge(payload)
}
class SigvaraVerifier {
-provider
-addresses
-_chainId
-_identity
-_reputation
-_staking
+constructor(config)
+getIdentity(did)
+isActive(did)
+getReputation(did)
+getTotalScore(did)
+meetsThreshold(did, threshold)
+getStake(did)
+hasMinimumStake(did)
+verifySignature(did, challengePayload, signatureBase58, maxAgeSeconds, expectedAudience)
+buildDidDocument(did)
}
class SigvaraGate {
-verifier
-nonces
-ttl
-inFlight
+threshold
+audience
+constructor(config)
+challenge(did)
+admit(did, challenge, signatureBase58)
}
class Challenge {
+payload
+nonce
+timestamp
+expiresAt
+audience
}
SigvaraGate --> SigvaraVerifier : "uses"
SigvaraAgent --> Challenge : "issues"
```

**Diagram sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L82)
- [verifier.ts:15-209](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L15-L209)
- [gate.ts:126-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L126-L241)
- [challenge.ts:43-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L68)

**Section sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L82)
- [verifier.ts:15-209](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L15-L209)
- [gate.ts:126-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L126-L241)

### LangChain Integration Pattern
- Wrap tools so every call includes the agent DID and posts an audit event
- Use a verifier to enforce minimum reputation before executing sensitive tasks
- The Python examples are illustrative pseudocode; production Python agents should call the oracle HTTP API directly or run the TypeScript SDK in a sidecar

Implementation guidance:
- Initialize `SigvaraAgent` from environment variables
- For each tool execution, post an audit event asynchronously
- Before running sensitive operations, check `meetsThreshold` with a policy-defined minimum score

**Section sources**
- [ai-frameworks.md:21-90](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L21-L90)

### AutoGen Integration Pattern
- Extend the assistant to attach Sigvara identity and audit every reply
- Include connector ID, agent DID, and message metadata in audit events
- Keep auditing fire-and-forget to avoid blocking LLM generation

**Section sources**
- [ai-frameworks.md:94-139](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L94-L139)

### CrewAI Integration Pattern
- Attach Sigvara identity to crew members and audit task results via callbacks
- Ensure the callback posts audit events with task name and result preview

**Section sources**
- [ai-frameworks.md:142-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L142-L184)

### TypeScript / Node.js Integration Pattern
- Use middleware to wrap async functions and emit audit events without blocking
- Implement challenge-response for agent-to-agent authentication
- Verify signatures and reputation thresholds before trusting peer output

```mermaid
flowchart TD
Start(["Start"]) --> Init["Initialize SigvaraAgent<br/>from private key and chain config"]
Init --> Wrap["Wrap async function with audit middleware"]
Wrap --> Call["Call wrapped function"]
Call --> Audit["Fire-and-forget audit POST"]
Audit --> Return(["Return result"])
```

**Diagram sources**
- [ai-frameworks.md:188-233](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L188-L233)

**Section sources**
- [ai-frameworks.md:188-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L188-L265)

### Reputation-Gated Toolchain (MCP Example)
The MCP example demonstrates a two-step handshake:
- Step 1: Request a challenge for the caller’s DID
- Step 2: Submit the signed challenge along with the requested operation

The server enforces:
- Signature verification against the registered public key
- Audience binding to prevent cross-service replay
- Nonce uniqueness to prevent replays
- Active status and maturity-based score threshold

```mermaid
sequenceDiagram
participant Host as "MCP Host"
participant Server as "Gated MCP Server"
participant Gate as "SigvaraGate"
participant Verifier as "SigvaraVerifier"
participant Chain as "On-chain Contracts"
Host->>Server : "tools/list"
Server-->>Host : "sigvara_challenge, restricted_search"
Host->>Server : "sigvara_challenge{ did }"
Server->>Gate : "challenge(did)"
Gate-->>Server : "{ payload, expiresAt, audience }"
Server-->>Host : "challenge object"
Host->>Host : "signChallenge(payload)"
Host->>Server : "restricted_search{ did, challenge, signature, query }"
Server->>Gate : "admit(did, challenge, signature)"
Gate->>Verifier : "verifySignature(...)"
Verifier->>Chain : "read identity + verify"
Verifier-->>Gate : "verified?"
Gate->>Verifier : "isActive(did)"
Verifier->>Chain : "read status"
Verifier-->>Gate : "active?"
Gate->>Verifier : "getTotalScore(did)"
Verifier->>Chain : "read matured score"
Verifier-->>Gate : "score"
Gate-->>Server : "admit result"
Server-->>Host : "admitted or refusal"
```

**Diagram sources**
- [server.mjs:63-157](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L63-L157)
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L177-L241)
- [verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L118-L183)

**Section sources**
- [server.mjs:1-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L1-L181)
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L177-L241)

### Challenge Protocol Flow
```mermaid
flowchart TD
Issue["Generate challenge<br/>(prover DID, audience, TTL)"] --> Sign["Sign payload with agent private key"]
Sign --> Submit["Submit (did, payload, signature)"]
Submit --> Parse["Parse payload and validate version"]
Parse --> Expire{"Expired?"}
Expire --> |Yes| Reject["Reject as bad proof"]
Expire --> |No| Verify["Verify signature against on-chain public key"]
Verify --> Valid{"Valid?"}
Valid --> |No| Reject
Valid --> CheckNonce["Check nonce uniqueness"]
CheckNonce --> NonceOK{"Nonce used?"}
NonceOK --> |Yes| Replay["Reject as replayed"]
NonceOK --> |No| Status["Check active status"]
Status --> Active{"Active?"}
Active --> |No| NotActive["Reject as not active"]
Active --> Score["Read matured score"]
Score --> Threshold{"Meets threshold?"}
Threshold --> |No| Below["Reject as below_threshold"]
Threshold --> |Yes| Admit["Admit"]
```

**Diagram sources**
- [challenge.ts:43-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L168)
- [gate.ts:188-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L188-L241)
- [verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L118-L183)

**Section sources**
- [challenge.ts:43-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L168)
- [gate.ts:188-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L188-L241)

## Dependency Analysis
The SDK components have clear dependencies:
- `index.ts` re-exports core classes and utilities
- `SigvaraAgent` depends on cryptographic helpers and challenge generation
- `SigvaraVerifier` depends on ethers RPC, ABIs, DID utilities, challenge verification, and key encoding
- `SigvaraGate` depends on `SigvaraVerifier` and challenge utilities, plus a nonce store abstraction
- The MCP example depends on `SigvaraGate` and environment configuration

```mermaid
graph LR
IDX["index.ts"] --> AGT["agent.ts"]
IDX --> VER["verifier.ts"]
IDX --> GAT["gate.ts"]
IDX --> CHA["challenge.ts"]
IDX --> TYP["types.ts"]
GAT --> VER
GAT --> CHA
VER --> CHA
VER --> TYP
MCP["server.mjs"] --> GAT
MCP --> VER
```

**Diagram sources**
- [index.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L40)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L83)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L168)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)
- [server.mjs:1-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L1-L181)

**Section sources**
- [index.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L40)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [server.mjs:1-181](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L1-L181)

## Performance Considerations
Optimization strategies for high-frequency reputation checks:
- Use `getTotalScore` instead of full reputation tuples when only the total matters
- Batch independent RPC calls using ethers’ built-in batching to reduce round trips
- Cache contract instances and chain IDs to avoid repeated initialization
- Prefer view calls and read-only operations for reputation checks
- Use fire-and-forget auditing to keep critical paths fast
- Employ a distributed nonce store for multi-instance deployments to prevent replays
- Tune TTL and audience values to balance security and latency

Oracle-side optimizations include:
- Chunked epoch processing to avoid releasing too many RPC requests at once
- Concurrent reads within chunks to leverage JSON-RPC batching
- Payer score caching per epoch to reduce repeated chain reads
- Deterministic timekeeping using chain timestamps to ensure reproducibility

**Section sources**
- [verifier.ts:20-48](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L20-L48)
- [verifier.ts:72-101](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L72-L101)
- [gate.ts:74-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L74-L108)
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L511-L547)
- [index.js:201-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L201-L235)

## Troubleshooting Guide
Common issues and diagnostics:
- Bad proof: signature does not verify, wrong audience, or malformed payload
- Replayed: valid signature but nonce already consumed
- Not active: agent is unbonded, suspended, or slashed
- Below threshold: agent proved itself but matured score is insufficient

Debugging steps:
- Validate challenge payload format and version
- Confirm audience matches the service identifier
- Check nonce lifecycle and storage backend
- Inspect agent status and stake requirements
- Compare matured score vs earned score to understand threshold behavior
- Review oracle logs for epoch failures, payment scan errors, and divergence records

Environment and configuration checks:
- Ensure required environment variables are set for RPC, addresses, and credentials
- Verify chain ID consistency between SDK and oracle
- Confirm threshold settings align with policy goals

**Section sources**
- [gate.ts:28-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L28-L42)
- [gate.ts:188-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L188-L241)
- [verifier.ts:118-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L118-L183)
- [index.js:74-107](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L74-L107)
- [index.js:452-482](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L452-L482)

## Conclusion
Sigvara enables reputation-aware AI agents through a consistent SDK pattern:
- Establish deterministic identity and audit every action
- Authenticate counterparties with challenge-response and audience binding
- Enforce gates based on active status and matured reputation scores
- Optimize for performance with batching, caching, and fire-and-forget auditing
- Deploy with robust configuration, monitoring, and testing practices

These patterns apply uniformly across LangChain, AutoGen, CrewAI, and custom TypeScript/Node.js adapters, while the MCP example demonstrates a production-ready gated toolchain.
## Appendices

### Framework-Specific Configuration Templates
- LangChain/AutoGen/CrewAI (Python): use environment variables for agent seed, address, chain ID, and CounterAudit API key; call oracle HTTP endpoints directly if no Python SDK exists
- TypeScript/Node.js: initialize `SigvaraAgent` with private key, agent address, and chain ID; configure `SigvaraVerifier` and `SigvaraGate` with RPC URL, contract addresses, threshold, and audience

**Section sources**
- [ai-frameworks.md:21-184](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L21-L184)
- [ai-frameworks.md:188-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/ai-frameworks.md#L188-L265)

### Environment Variables and Deployment Notes
- Required oracle variables: RPC URL, oracle private key, identity address, reputation address, admin token, optional fee registry and external registry settings
- SDK variables: RPC URL, contract addresses, chain ID, threshold, audience
- MCP server variables: chain ID, threshold, audience, RPC URL

**Section sources**
- [index.js:40-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L40-L72)
- [server.mjs:43-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L43-L58)

### Reputation Model Summary
- Six-factor deterministic score: fee activity, success rate, tenure, external trust, community, propagation
- Maturity controls spendable score growth
- Bonding requirement before scoring
- Slashing resets all factors and marks agent terminal

**Section sources**
- [reputation-model.md:1-410](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L410)
