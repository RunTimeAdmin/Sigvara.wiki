# MCP Gated Tools

<cite>
**Referenced Files in This Document**
- [server.mjs](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/README.md)
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [SECURITY_AND_MAINNET_READINESS_REVIEW.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/SECURITY_AND_MAINNET_READINESS_REVIEW.md)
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
9. [The other direction: sigvara-mcp](#the-other-direction-sigvara-mcp)
10. [Conclusion](#conclusion)
11. [Appendices](#appendices)

## Introduction
This document explains how to implement Model Context Protocol (MCP) gated tools using Sigvara’s reputation system. It covers the MCP server pattern shown in the example, the authentication flow based on Ed25519 challenge-response, reputation threshold enforcement, and session management. It also provides guidance for building custom MCP servers that gate tool access by agent reputation, plus security considerations, client integration patterns, scalability advice, and monitoring strategies.

The example MCP server demonstrates a two-step handshake:
- The server issues a signed challenge bound to an audience.
- The client signs the challenge with its registered Ed25519 key and submits it along with a request for a restricted tool.
- The server verifies the signature against the on-chain identity, checks that the agent is active, reads the matured reputation score, and enforces a configurable threshold before executing the tool.

## Project Structure
The relevant implementation lives in three places:
- An example MCP server under `examples/mcp-gated-tool`.
- The Sigvara SDK under `packages/sdk`, which implements the gate, verifier, challenge protocol, and types used by the server.
- `sigvara-mcp` (`packages/sdk/src/mcp.ts` and `mcp-cli.ts`, from 1.0.0-alpha.15), the trust server for the other direction, described in [The other direction](#the-other-direction-sigvara-mcp).

```mermaid
graph TB
subgraph "Example MCP Server"
S["examples/mcp-gated-tool/server.mjs"]
R["examples/mcp-gated-tool/README.md"]
end
subgraph "Sigvara SDK"
G["packages/sdk/src/gate.ts"]
V["packages/sdk/src/verifier.ts"]
C["packages/sdk/src/challenge.ts"]
A["packages/sdk/src/agent.ts"]
T["packages/sdk/src/types.ts"]
end
subgraph "On-Chain Layer"
I["SigvaraIdentity"]
RP["SigvaraReputation"]
ST["SigvaraStaking"]
end
S --> G
G --> V
G --> C
A --> C
V --> I
V --> RP
V --> ST
R -. guides .-> S
```

**Diagram sources**
- [server.mjs:1-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L1-L205)
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/README.md)

**Section sources**
- [server.mjs:1-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L1-L205)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/README.md)

## Core Components
- MCP server example: Implements JSON-RPC over stdio, exposes tools, performs challenge-response, and gates access by reputation.
- SigvaraGate: Issues challenges, tracks nonces, verifies signatures, checks agent status, reads matured scores, and enforces thresholds.
- SigvaraVerifier: Reads identity, reputation, and staking state from the blockchain; verifies Ed25519 signatures against the registered public key.
- Challenge module: Generates and parses v1/v2 challenge payloads, handles TTL, nonce, and audience binding.
- Agent helper: Provides client-side helpers for generating keys, DID derivation, and signing challenges.
- Types: Shared interfaces for contract addresses, agent status, reputation data, and challenge structures.

Key responsibilities:
- Authentication: Prove control of the on-chain DID via Ed25519 signature over a server-issued challenge.
- Authorization: Enforce that the agent is active and meets the configured reputation threshold.
- Replay protection: Use single-use nonces and audience binding to prevent replay and relay attacks.
- Score semantics: Compare against the matured total score, not raw factors.

**Section sources**
- [server.mjs:43-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L43-L205)
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

## Architecture Overview
The gated tool architecture connects an MCP host, the example server, the Sigvara SDK, and the on-chain contracts.

```mermaid
sequenceDiagram
participant Host as "MCP Host"
participant Client as "Agent Client"
participant Server as "MCP Server<br/>server.mjs"
participant Gate as "SigvaraGate<br/>gate.ts"
participant Verifier as "SigvaraVerifier<br/>verifier.ts"
participant Identity as "SigvaraIdentity"
participant Reputation as "SigvaraReputation"
participant Staking as "SigvaraStaking"
Host->>Server : "initialize"
Server-->>Host : "capabilities + serverInfo"
Client->>Server : "tools/call sigvara_challenge{did}"
Server->>Gate : "challenge(did)"
Gate-->>Server : "payload, nonce, expiresAt"
Server-->>Client : "challenge payload"
Client->>Client : "signChallengeFor(payload, audience)"
Client->>Server : "tools/call restricted_search{did, challenge, signature, query}"
Server->>Gate : "admit(did, challenge, signature)"
Gate->>Verifier : "verifySignature(did, payload, signature, ttl, audience)"
Verifier->>Identity : "getIdentity(did)"
Identity-->>Verifier : "ed25519PubKey, status"
Verifier-->>Gate : "signature valid?"
Note over Gate,Verifier : isActive, hasMinimumStake and getTotalScore are sent together
Gate->>Verifier : "isActive(did) and hasMinimumStake(did)"
Verifier->>Identity : "isActive(didHash)"
Identity-->>Verifier : "active?"
Verifier-->>Gate : "active and bonded?"
Gate->>Verifier : "getTotalScore(did)"
Verifier->>Reputation : "getTotalScore(didHash)"
Reputation-->>Verifier : "matured score"
Verifier-->>Gate : "score"
Gate-->>Server : "ok or refusal reason"
Server-->>Client : "tool result or refusal"
```

**Diagram sources**
- [server.mjs:118-185](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L118-L185)
- [gate.ts:328-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L328-L444)
- [verifier.ts:338-418](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L338-L418)
- [verifier.ts:158-192](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L158-L192)

## Detailed Component Analysis

### MCP Server Pattern
The example server:
- Exposes `initialize` and `tools/list`.
- Implements `sigvara_challenge`: returns a challenge payload bound to the caller’s DID and the server’s audience.
- Implements `restricted_search`: looks up the submitted challenge among those issued by this server, calls `gate.admit`, which spends the nonce once the proof holds, and only executes the tool if admitted.
- Returns structured refusals with actionable reasons.

Configuration:
- Threshold from environment (`SIGVARA_THRESHOLD`).
- Audience from environment (`SIGVARA_AUDIENCE`) to bind responses to this deployment.
- Chain ID and RPC URL from environment.

Session management:
- In-memory map of outstanding challenges keyed by payload, so a second caller asking about one DID does not replace the first's. Expired ones are dropped when a new challenge is issued.
- Single-use per challenge; removed once the proof holds, so a bad signature from anyone leaves the real agent's challenge in place. If `gate.admit` throws because a chain read failed, the challenge is dropped too and the caller is answered `read_failed`: the gate may already have spent its nonce, and a retry with it would be refused as `replayed` ([server.mjs:155-166](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L155-L166)).

```mermaid
flowchart TD
Start(["Request received"]) --> Method{"Method?"}
Method --> |initialize| Init["Return capabilities"]
Method --> |tools/list| List["Return TOOLS"]
Method --> |tools/call| Call["Dispatch by tool name"]
Call --> Challenge{"Tool = sigvara_challenge?"}
Challenge --> |Yes| Issue["Issue challenge via gate.challenge()<br/>Store outstanding under its payload"]
Challenge --> |No| Restricted{"Tool = restricted_search?"}
Restricted --> |Yes| Validate["Look up challenge among those issued"]
Validate --> Admit["gate.admit(did, challenge, signature)<br/>Spends the nonce, and the challenge is dropped unless bad_proof"]
Admit --> Decision{"Admitted?"}
Decision --> |No| Refuse["Return structured refusal"]
Decision --> |Yes| Execute["Execute tool logic"]
Execute --> Result["Return result"]
Refuse --> End(["Response sent"])
Result --> End
Challenge --> |No| Unknown["Unknown tool error"]
Init --> End
List --> End
Unknown --> End
```

**Diagram sources**
- [server.mjs:63-185](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L63-L185)

**Section sources**
- [server.mjs:43-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L43-L205)
- [README.md:40-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/README.md#L40-L49)

### SigvaraGate
Responsibilities:
- Generate challenges with TTL and audience.
- Track nonces with optional distributed store support.
- Verify signatures through SigvaraVerifier.
- Check agent activity and read matured score.
- Enforce threshold and return detailed refusal reasons.
- Optionally refuse an agent holding less than `minBond`, and accept only challenges it issued (`challengeSecret`), both from 1.0.0-alpha.16.

Important behaviors:
- Nonce consumption prefers atomic `consume` when available; otherwise uses in-process lock to avoid double-spend within a process. What it spends is a hash of the agent, the audience and the nonce, so a spent nonce counts for one agent and one audience (from 1.0.0-alpha.16).
- Signature verification order keeps unauthenticated callers from triggering the status and score reads. Checking the proof itself costs one identity read, because the key it is checked against lives on chain, so rate-limit callers where the server is exposed.
- Uses matured total score to match on-chain `meetsThreshold` semantics.
- Reads the status, the bond held now and the score together once the proof and the nonce have passed, and abandons any chain read after 30 seconds by default (`timeoutMs`). Both are new in 1.0.0-alpha.10: alpha.9 reads the status and the score one after the other, does not read the bond, and waits as long as ethers does, which is five minutes.
- Refuses to be constructed with a `threshold` that is not a finite number of 0 or more, or a `ttlSeconds` or `maxScoreAgeSeconds` that is not a positive number. The example takes its threshold from `Number(process.env.SIGVARA_THRESHOLD || 35)`, so a setting that is not a number now stops the server at start-up. On alpha.9 it becomes `NaN`, which admits every active agent that can prove its key. From 1.0.0-alpha.13 the gate also refuses `instances: 'multiple'` without a nonce store whose `consume()` is atomic, and from 1.0.0-alpha.14, with `profile: 'production'`, it refuses to start until `instances` and `maxScoreAgeSeconds` are both set. The example sets neither, so it runs as one process with the in-memory store and no age limit. It sets neither `minBond` nor `challengeSecret` either (both from 1.0.0-alpha.16).

```mermaid
classDiagram
class SigvaraGate {
-verifier : SigvaraVerifier
-nonces : NonceStore
-ttl : number
-inFlight : Set<string>
+threshold : number
+audience : string
+challenge(did) Challenge
+admit(did, challenge, signature) AdmitResult
-consumeNonce(nonce, expiresAt, nowSeconds) boolean
}
class NonceStore {
<<interface>>
+seen(nonce) boolean
+add(nonce, expiresAt) void
+prune(nowSeconds) void
+consume(nonce, expiresAt) boolean
}
class MemoryNonceStore {
-spent : Map<string, number>
+seen(nonce) boolean
+add(nonce, expiresAt) void
+prune(nowSeconds) void
+consume(nonce, expiresAt) boolean
}
SigvaraGate --> NonceStore : "uses"
MemoryNonceStore ..|> NonceStore
```

**Diagram sources**
- [gate.ts:60-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L60-L216)
- [gate.ts:218-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L218-L444)

**Section sources**
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)

### SigvaraVerifier
Responsibilities:
- Resolve agent identity and Ed25519 public key.
- Verify challenge signatures with strict bounds checking.
- Query reputation and staking contracts.
- Provide convenience methods like `isActive`, `getTotalScore`, and `meetsThreshold`.

Security notes:
- Validates signature length before decoding to avoid expensive operations on malformed input.
- Rejects legacy v1 payloads, which name no audience, and throws if the expected audience is missing.
- Treats malformed inputs as failures rather than exceptions.

```mermaid
flowchart TD
Entry(["verifySignature(did, payload, sig, ttl, audience)"]) --> AudGiven{"audience given?"}
AudGiven --> |No| Throw["throw: expectedAudience is required"]
AudGiven --> |Yes| Parse["parseChallengePayload()"]
Parse --> DidCheck{"parsed.did == did?"}
DidCheck --> |No| Fail["return false"]
DidCheck --> |Yes| VersionCheck{"version == 2 && aud == expected?"}
VersionCheck --> |No| Fail
VersionCheck --> |Yes| Expired["isChallengeExpired(payload, ttl)"]
Expired --> |Yes| Fail
Expired --> |No| LenCheck{"sig length in [64,88]?"}
LenCheck --> |No| Fail
LenCheck --> ReadID["getIdentity(did)"]
ReadID --> ValidID{"registeredAt > 0 && pubKey != 0x0...?"}
ValidID --> |No| Fail
ValidID --> Verify["verifyChallenge(payload, sig, pubKey)"]
Verify --> Exit(["boolean"])
Fail --> Exit
```

**Diagram sources**
- [verifier.ts:338-418](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L338-L418)
- [challenge.ts:98-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L98-L168)

**Section sources**
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)

### Challenge Protocol
- v2 payloads include prover DID, audience, nonce, and timestamp, separated by newlines to avoid ambiguity with colon-bearing fields.
- TTL controls freshness; expiration is checked against the signed timestamp plus gate TTL.
- Audience binding prevents relay attacks across verifiers.

```mermaid
flowchart TD
Gen["generateChallenge(proverDid, audience, ttl)"] --> Fields["Build lines:<br/>V2 header<br/>did<br/>aud<br/>nonce<br/>ts"]
Fields --> Join["Join with newlines"]
Join --> Return["Return Challenge object"]
Parse["parseChallengePayload(payload)"] --> Detect{"Starts with V2?"}
Detect --> |Yes| Split["Split by newline"]
Split --> Validate["Validate fields and types"]
Validate --> Parsed["Return ParsedChallenge"]
Detect --> |No| Fallback["Parse v1 format"]
```

**Diagram sources**
- [challenge.ts:49-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L77)
- [challenge.ts:98-145](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L98-L145)

**Section sources**
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)

### Client-Side Integration Patterns
Use the SDK’s agent helper to:
- Generate an Ed25519 keypair and derive DID values.
- Issue challenges to peers or sign challenges received from servers.
- Sign a challenge received from a server with `signChallengeFor(payload, audience)`, passing an audience you already know for that server (pinned in your own configuration, or the origin you connected to), never the `audience` field in the server's own reply. It signs only a v2 challenge that names this agent as the prover and exactly that audience, so a server cannot hand an agent a payload meant for a different verifier and collect a signature it can use there. The agent's `signChallenge`, which signed whatever it was handed, is removed in 1.0.0-alpha.12. `signChallengeFor` is in 1.0.0-alpha.10 and later; alpha.9 has only `signChallenge`, so on alpha.9 check the payload's audience yourself before you sign.
- Integrate with MCP clients by calling the server’s `sigvara_challenge` tool first, then submitting the signed response to the gated tool.

```mermaid
sequenceDiagram
participant App as "Your Application"
participant Agent as "SigvaraAgent"
participant Server as "MCP Server"
App->>Agent : "generate({agentAddress, chainId})"
App->>Server : "tools/call sigvara_challenge{did}"
Server-->>App : "challenge payload"
App->>Agent : "signChallengeFor(payload, audience)"
App->>Server : "tools/call restricted_search{did, challenge, signature, query}"
Server-->>App : "result or refusal"
```

**Diagram sources**
- [agent.ts:7-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L125)
- [server.mjs:132-179](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L132-L179)

**Section sources**
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [server.mjs:132-179](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L132-L179)

## Dependency Analysis
High-level dependencies:
- The MCP server depends on `SigvaraGate`.
- `SigvaraGate` depends on `SigvaraVerifier` and a `NonceStore`.
- `SigvaraVerifier` depends on Ethereum provider and ABI-wrapped contracts for identity, reputation, and staking.
- Challenge utilities are shared between server and client flows.

```mermaid
graph LR
Server["server.mjs"] --> Gate["gate.ts"]
Gate --> Verifier["verifier.ts"]
Gate --> Challenge["challenge.ts"]
Verifier --> Contracts["Identity / Reputation / Staking"]
Client["agent.ts"] --> Challenge
```

**Diagram sources**
- [server.mjs:26-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L26-L58)
- [gate.ts:2-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L2-L216)
- [verifier.ts:1-132](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L132)
- [challenge.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L77)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)

**Section sources**
- [server.mjs:26-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L26-L58)
- [gate.ts:2-216](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L2-L216)
- [verifier.ts:1-132](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L132)

## Performance Considerations
- Prefer minimal chain reads: use `getTotalScore` instead of full reputation breakdown when only thresholding.
- Use a distributed nonce store (e.g., Redis) for multi-instance deployments to ensure single-use semantics across processes.
- Prune expired nonces opportunistically; the memory store prunes from the oldest entries efficiently.
- Cache provider and contract instances where appropriate; the verifier already lazily instantiates contracts.
- For high-throughput MCP environments:
  - Rate-limit challenge issuance and admission attempts.
  - Batch tool executions after successful admission within a short-lived session token.
  - Monitor RPC latency and back off on errors.
  - Consider local caching of `isActive` and `getTotalScore` with bounded TTLs, but always re-check at admission boundaries.
## Troubleshooting Guide
Common refusal reasons and remediation:
- `bad_proof`: Signature does not verify against the registered Ed25519 key, or was issued for a different agent, audience, or challenge. Ensure the client signs the exact payload returned by `sigvara_challenge` and that the server’s audience matches the configuration.
- `replayed`: The same challenge has already been consumed. Request a fresh challenge.
- `unknown_challenge`: The example's own refusal, when the submitted challenge is not one it has outstanding. Call `sigvara_challenge` first.
- `read_failed`: The example's own refusal, when a chain read failed during `gate.admit`. The challenge is gone, so call `sigvara_challenge` for a new one. The detail, like any error the server returns, carries only the error's short message, with every URL replaced by `<url>` and cut to 200 characters, because a failed read's full message holds the RPC URL and often its key ([server.mjs:107-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L107-L116), [server.mjs:195-199](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L195-L199)).
- `not_active`: The agent is not Active (unbonded, bonded below the current minimum stake, suspended, or slashed). Deposit minimum stake or address slashing status.
- `below_bond`: Only if the server sets `minBond`. The agent is active and holds the protocol's minimum, but less than this server asks for.
- `stale_score`: Only if the server sets `maxScoreAgeSeconds`. The score was proposed longer ago than the limit, or never; the oracle may have stopped writing, or the limit may be under two of its proposals apart.
- `below_threshold`: The agent is active and authenticated but its matured score is below the configured threshold. Increase reputation by earning payments and attestations.

Operational tips:
- Log structured refusal reasons and scores for diagnostics.
- Validate environment variables: threshold, audience, RPC URL, chain ID.
- Inspect on-chain state via the verifier’s methods to confirm identity status and score.

**Section sources**
- [server.mjs:93-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L93-L105)
- [gate.ts:35-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L35-L58)
- [README.md:101-113](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/README.md#L101-L113)

## The other direction: `sigvara-mcp`
The gated tool above refuses work to callers without standing. `sigvara-mcp`, in the SDK from 1.0.0-alpha.15, is the other side: an MCP server that lets an agent check another agent on chain before paying or relying on it. Every tool reads, none signs or sends a transaction, and it speaks MCP over stdio with no dependency beyond the SDK's own.

```bash
claude mcp add sigvara -- npx -y -p @sigvara/protocol-sdk sigvara-mcp
```

In Codex it is `codex mcp add sigvara -- npx -y -p @sigvara/protocol-sdk sigvara-mcp`. From 1.0.0-alpha.20, published on 13 November 2026, it is in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.RunTimeAdmin/sigvara) as `io.github.RunTimeAdmin/sigvara`, so a host that reads the registry finds it by name.

| Tool | What it answers |
|---|---|
| `sigvara_check_agent` | Registered, Active and holding the minimum stake now; the agent's and operator's addresses on chain; matured and earned score, the band the matured score is in (from 1.0.0-alpha.20, the bands sigvara.xyz/status counts), and when it was proposed; what a slash could take; and anything pending. With `threshold`, the yes or no `SigvaraGate` gives, without the proof. It has no `minBond` argument |
| `sigvara_score`, `sigvara_stake`, `sigvara_identity` | The detail behind that check |
| `sigvara_verify_evidence` | Whether the payments the oracle lists are the ones the finalized root on chain committed to, with up to the last 100 covered payments confirmed by the contract's `verifyEvidence` (the root match covers the rest). From 1.0.0-alpha.17 it reads a payment chain's payment too, and each row names its `chainId`. In that version it could fail on a long payment history, when the public RPC refused its burst of calls. From 1.0.0-alpha.18 it confirms them in one read through Multicall3. From 1.0.0-alpha.21 it tries up to 64 settlement cut-offs again, within 20,000 hashes, so a busy agent whose finalized root is a few payments behind its list is found; 1.0.0-alpha.20 and earlier tried fewer as a list grew. Offered only with an evidence source: `SIGVARA_EVIDENCE_URL`, the primary operator by default on Arc testnet |
| `sigvara_challenge`, `sigvara_verify_proof` | That the agent's key signed a challenge naming you. Offered only with `SIGVARA_AUDIENCE`. Here the checker calls `sigvara_challenge` and sends the challenge on to the agent being checked, the reverse of the example server's tool of the same name |

The yes or no applies the gate's rule, `standingDecision`: Active with the minimum stake now, then a score proposed recently enough if `maxScoreAgeSeconds` is set, then the matured score against the threshold ([mcp.ts:583-589](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/mcp.ts#L583-L589)). With no `minBond` argument, `sigvara_check_agent` never answers `below_bond`. A test runs both over 96 chain states. The proof tools need an audience the checked agent can verify about you, such as your own DID or origin, because a proof resists relay only when the agent checks the audience before it signs, which `SigvaraAgent.signChallengeFor` does. Use an audience no `SigvaraGate` of yours also uses: a gate without `challengeSecret` admits any fresh challenge signed for its audience, so a proof given to `sigvara-mcp` would pass that gate within its lifetime. A check names the on-chain `agentAddress` and `operator`, the addresses to pay, never one the counterparty supplies. The server reads Arc testnet unless `SIGVARA_RPC_URL`, `SIGVARA_CHAIN_ID` and the registry addresses say otherwise (off Arc testnet, `sigvara_verify_evidence` also needs `SIGVARA_EVIDENCE_URL`), and refuses to read if the RPC serves another chain. From 1.0.0-alpha.21 that check is the verifier's one `eth_chainId`, asked before its first read, so a first `sigvara_check_agent` makes 14 calls where it made 18.

To ask the same question from your own code rather than over MCP, `SigvaraTrustCheck` in the SDK (from 1.0.0-alpha.16) applies the same rule to a bare address, and does take `minBond`. `sigvaraX402Fetch` puts it under an x402 client, and `sigvaraTrustTool` and `requireTrustedAgent` put it in an agent framework's tools. See [TypeScript SDK](TypeScript-SDK#before-paying-or-hiring-sigvaratrustcheck).

**Section sources**
- [README.md:415-518](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L415-L518)
- [mcp.ts:196-279](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/mcp.ts#L196-L279)
- [standing.ts:27-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/standing.ts#L27-L42)
- [mcp.ts:671-796](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/mcp.ts#L671-L796)

## Conclusion
The MCP gated tool pattern combines strong authentication with economic accountability. By requiring agents to prove control of an on-chain identity and meet a maturity-aware reputation threshold, servers can refuse low-standing callers without maintaining allowlists. The SDK provides robust primitives for challenge-response, nonce management, and on-chain verification. Production deployments should harden replay protection with distributed nonces, enforce audience binding, validate all inputs, and monitor usage patterns to detect anomalies and maintain service quality.
## Appendices

### Step-by-Step: Creating a Custom MCP Server
1. Initialize your MCP server with JSON-RPC over stdio.
2. Import `SigvaraGate` from the SDK. It ships in `@sigvara/protocol-sdk` from 1.0.0-alpha.9; earlier versions do not contain it, so an older install fails on the import. The example's README asks for 1.0.0-alpha.12 or later; 1.0.0-alpha.21 is current, 1.0.0-alpha.14 was the first with `profile: 'production'`, and 1.0.0-alpha.16 the first with `minBond` and `challengeSecret`.
3. Configure:
   - `rpcUrl`, `chainId`, and contract addresses for identity, reputation, and staking.
   - `threshold` from environment.
   - `audience` as a stable identifier for your deployment.
   - If more than one process serves the tool, `instances: 'multiple'` and a shared `nonceStore` with an atomic `consume()`, such as `atomicNonceStore`. For a deployment, `profile: 'production'` with `instances` and `maxScoreAgeSeconds` set, the limit more than two of your oracle's proposals apart.
   - Optionally, `minBond` for a larger bond than the protocol's minimum, and `challengeSecret` to accept only challenges this gate issued.
4. Implement `sigvara_challenge`:
   - Accept `did`.
   - Call `gate.challenge(did)` and store the challenge keyed by its payload, so a second request about one DID does not replace the first's.
   - Return the payload, expiry, and audience.
5. Implement your gated tool (e.g., `restricted_search`):
   - Require `did`, `challenge`, `signature`, and your tool parameters.
   - Look up the submitted payload among the challenges you issued, and refuse one you did not issue.
   - Call `gate.admit`, which spends the nonce once the proof holds. Drop your copy of the challenge only then, so a bad signature from anyone does not cancel the real agent's.
   - If admitted, execute the tool; otherwise return a structured refusal.
6. Handle unknown tools and methods with proper JSON-RPC errors.
7. Run and test via terminal or MCP host.

**Section sources**
- [server.mjs:43-204](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/server.mjs#L43-L205)
- [README.md:40-49](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/README.md#L40-L49)

### Security Considerations
- Always bind challenges to an audience to prevent relay attacks. The binding protects an agent only if the agent checks the audience before it signs, which `signChallengeFor` does.
- Never trust wrapper fields for nonce or expiry; parse and validate the signed payload.
- Enforce signature length bounds before decoding.
- Reject legacy v1 payloads, which name no audience; `verifySignature` does.
- To accept only challenges a gate issued, with no state shared between instances, set `challengeSecret`.
- Use a distributed nonce store for fleet deployments, and set `instances: 'multiple'` so the gate refuses to start without one.
- Validate all inputs and treat malformed data as failures.
- Gate on matured score to align with on-chain semantics.

**Section sources**
- [gate.ts:17-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L17-L58)
- [verifier.ts:338-418](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L338-L418)
- [challenge.ts:27-47](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L27-L47)

### Reputation Threshold Guidance
- Understand what numbers mean today: current deployment caps reachable scores due to external trust and propagation being zero.
- Choose thresholds aligned with the intended risk profile; very high thresholds may refuse everyone.
- Remember that new agents start with no score and must build standing through verified payments and attestations.

**Section sources**
- [README.md:80-99](https://github.com/RunTimeAdmin/Sigvara/blob/main/examples/mcp-gated-tool/README.md#L80-L99)
- [reputation-model.md:1-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L1-L17)
- [reputation-model.md:347-375](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L347-L375)

### Monitoring Strategies
- Track admission decisions and refusal reasons.
- Measure latency of challenge issuance, signature verification, and chain reads.
- Alert on spikes in `bad_proof` or `replayed` to detect misuse.
- Monitor RPC health and backoff behavior.
- Correlate gated tool usage with on-chain reputation changes over epochs.
