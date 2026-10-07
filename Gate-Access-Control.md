# Gate Access Control

<cite>
**Referenced Files in This Document**
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts)
- [gate.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts)
- [reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/README.md)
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
This document explains the gate-based access control implementation in the Sigvara SDK. A gate is an authorization layer that requires an agent to prove identity, demonstrate active standing, and meet a reputation threshold before being admitted. It also manages nonces to prevent replay attacks and ensure each challenge-response pair is used exactly once.

The gate separates authentication from authorization:
- Authentication proves that the caller controls the claimed agent identity for this specific request.
- Authorization checks whether that agent is active and has sufficient matured reputation.

Gates are intended for off-chain services such as web applications, APIs, or tooling that need reputation-based access control without requiring on-chain calls for every decision.

## Project Structure
The gate logic lives in the SDK package under `packages/sdk`. The relevant files are:
- `packages/sdk/src/gate.ts`: the gate class, nonce store interface, and admission flow.
- `packages/sdk/test/gate.test.ts`: tests covering admission, refusal reasons, nonce handling, concurrency, and store behavior.
- `docs/reputation-model.md`: background on how reputation scores are computed, matured, and consumed.
- `packages/sdk/README.md`: integration notes about audience configuration and shared nonce stores.

```mermaid
graph TB
Client["Client Application"] --> Gate["SigvaraGate<br/>packages/sdk/src/gate.ts"]
Gate --> Verifier["SigvaraVerifier<br/>packages/sdk/src/verifier.ts"]
Gate --> NonceStore["NonceStore<br/>In-memory or custom"]
Verifier --> Chain["On-chain Reputation Data"]
```

**Diagram sources**
- [gate.ts:126-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L126-L241)

**Section sources**
- [gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L1-L243)
- [gate.test.ts:1-292](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L1-L292)
- [reputation-model.md:1-410](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L1-L410)
- [README.md:127-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/README.md#L127-L158)

## Core Components
- `SigvaraGate`: the main authorization component. It issues challenges, verifies signatures, tracks nonces, checks agent activity, reads matured reputation, and returns structured admission results.
- `NonceStore`: an interface for tracking spent nonces. It supports per-process memory storage by default and can be replaced with a distributed store for multi-instance deployments.
- `AdmitResult` and `AdmitReason`: typed responses describing whether access was granted and why it was refused.
- `GateConfig`: configuration for RPC connection, contract addresses, chain ID, reputation threshold, audience binding, challenge TTL, and optional nonce store.

Key responsibilities:
- Issue a signed challenge containing a nonce, timestamp, audience, and DID.
- Verify the signature against the on-chain verifier.
- Prevent replay using a nonce store.
- Check whether the agent is active.
- Compare the matured score against the configured threshold.
- Return a clear reason for every refusal.

**Section sources**
- [gate.ts:44-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L44-L72)
- [gate.ts:110-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L110-L149)
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L177-L241)

## Architecture Overview
The gate implements a challenge-response protocol with explicit replay protection and reputation gating.

```mermaid
sequenceDiagram
participant App as "Application"
participant Gate as "SigvaraGate"
participant Store as "NonceStore"
participant Verifier as "SigvaraVerifier"
participant Chain as "Reputation Contract"
App->>Gate : "challenge(did)"
Gate-->>App : "Challenge {payload, nonce, expiresAt}"
App->>App : "Agent signs payload"
App->>Gate : "admit(did, challenge, signature)"
Gate->>Gate : "Parse signed payload"
Gate->>Verifier : "verifySignature(did, payload, signature, ttl, audience)"
Verifier-->>Gate : "verified or not"
alt "Invalid proof"
Gate-->>App : "{ok : false, reason : 'bad_proof'}"
else "Valid proof"
Gate->>Store : "consume(nonce, expiresAt)"
Store-->>Gate : "allowed or already spent"
alt "Already spent"
Gate-->>App : "{ok : false, reason : 'replayed'}"
else "Allowed"
Gate->>Verifier : "isActive(did)"
Verifier-->>Gate : "active or not"
alt "Not active"
Gate-->>App : "{ok : false, reason : 'not_active'}"
else "Active"
Gate->>Verifier : "getTotalScore(did)"
Verifier->>Chain : "read matured score"
Chain-->>Verifier : "score"
Verifier-->>Gate : "score"
alt "Below threshold"
Gate-->>App : "{ok : false, reason : 'below_threshold', score}"
else "Meets threshold"
Gate-->>App : "{ok : true, score}"
end
end
end
end
```

**Diagram sources**
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L177-L241)
- [gate.test.ts:45-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L45-L106)

## Detailed Component Analysis

### Gate Evaluation Flow
The gate evaluates requests in a strict order designed to avoid unnecessary chain reads and to provide actionable refusal reasons.

```mermaid
flowchart TD
Start(["Request received"]) --> Parse["Parse signed payload"]
Parse --> ValidPayload{"Payload valid?"}
ValidPayload --> |No| BadProof["Return 'bad_proof'"]
ValidPayload --> |Yes| Verify["Verify signature and audience"]
Verify --> Verified{"Signature valid?"}
Verified --> |No| BadProof
Verified --> |Yes| Consume["Consume nonce"]
Consume --> Spent{"Nonce already spent?"}
Spent --> |Yes| Replayed["Return 'replayed'"]
Spent --> |No| Active["Check agent activity"]
Active --> IsActive{"Agent active?"}
IsActive --> |No| NotActive["Return 'not_active'"]
IsActive --> |No| Score["Read matured total score"]
Score --> Threshold{"Score >= threshold?"}
Threshold --> |No| BelowThreshold["Return 'below_threshold' with score"]
Threshold --> |Yes| Admit["Return ok with score"]
```

**Diagram sources**
- [gate.ts:188-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L188-L241)

**Section sources**
- [gate.ts:188-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L188-L241)
- [gate.test.ts:45-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L45-L106)

### Nonce Management and Replay Prevention
Nonces are central to preventing replay attacks. The gate owns nonce lifecycle because it issued the challenge and knows which nonces are outstanding.

Important behaviors:
- Each challenge contains a unique nonce inside the signed payload.
- The gate spends the nonce only after successful signature verification, so invalid proofs cannot burn nonces.
- The expiration time comes from the signed timestamp plus the gate’s TTL, not from a caller-supplied wrapper field.
- The default `MemoryNonceStore` is process-local. For multiple instances behind a load balancer, implement a shared `NonceStore`, preferably with an atomic `consume` method.
- Pruning removes expired entries opportunistically; it does not replace the replay check.

```mermaid
classDiagram
class SigvaraGate {
-verifier : SigvaraVerifier
-nonces : NonceStore
-ttl : number
-inFlight : Set~string~
+threshold : number
+audience : string
+challenge(did) Challenge
+admit(did, challenge, signature) AdmitResult
-consumeNonce(nonce, expiresAt, nowSeconds) boolean
}
class NonceStore {
<<interface>>
+seen(nonce) boolean | Promise<boolean>
+add(nonce, expiresAt) void | Promise<void>
+prune(nowSeconds) void | Promise<void>
+consume?(nonce, expiresAt) boolean | Promise<boolean>
}
class MemoryNonceStore {
-spent : Map~string,number~
+seen(nonce) boolean
+add(nonce, expiresAt) void
+prune(nowSeconds) void
+consume(nonce, expiresAt) boolean
}
SigvaraGate --> NonceStore : "uses"
MemoryNonceStore ..|> NonceStore : "implements"
```

**Diagram sources**
- [gate.ts:55-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L55-L108)
- [gate.ts:126-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L126-L175)

**Section sources**
- [gate.ts:14-26](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L14-L26)
- [gate.ts:55-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L55-L108)
- [gate.ts:151-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L151-L175)
- [gate.test.ts:83-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L83-L106)
- [gate.test.ts:132-153](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L132-L153)
- [README.md:127-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/README.md#L127-L151)

### Refusal Reasons and Their Meaning
The gate distinguishes four refusal reasons so callers can respond appropriately:

| Reason | Meaning | Recommended Caller Action |
|---|---|---|
| `bad_proof` | Signature verification failed, wrong agent, wrong audience, or malformed payload. | Reject the request; do not treat it as a reputation problem. |
| `replayed` | Valid signature but nonce already spent. | Ask for a fresh challenge; investigate possible replay attempts. |
| `not_active` | Agent proved itself but is not bonded, suspended, or slashed. | Do not suggest earning points; address standing instead. |
| `below_threshold` | Agent is active and proved itself, but matured score is below threshold. | Inform the agent they need more reputation; include the current score. |

Only `below_threshold` is about reputation. Collapsing all failures into a single boolean makes debugging impossible.

**Section sources**
- [gate.ts:28-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L28-L41)
- [gate.test.ts:45-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L45-L70)

### Reputation Thresholds and Maturity
The gate compares the agent’s matured total score against the configured threshold. It uses the same value the reputation contract uses for threshold checks, avoiding disagreement between off-chain gates and on-chain policies.

Key points:
- The gate reads the matured total score, not the raw sum of factors.
- Raw factors may temporarily exceed the matured total while maturity ramps up.
- The maturity mechanism prevents farm-and-cash-out attacks by limiting how fast earned reputation becomes spendable.
- On networks where external trust and propagation are not yet reachable, the practical ceiling is lower than 100, so thresholds should be chosen carefully.

```mermaid
flowchart TD
Earned["Earned score finalized"] --> Matured["Matured score climbs toward earned"]
Matured --> Spendable["Spendable for gates and contracts"]
Earned --> RawFactors["Raw factor breakdown"]
RawFactors --> NotUsedByGate["Gate does not use raw sum"]
Matured --> ThresholdCheck["Gate compares matured score to threshold"]
```

**Diagram sources**
- [reputation-model.md:222-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L239)
- [gate.ts:228-240](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L228-L240)

**Section sources**
- [gate.ts:228-240](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L228-L240)
- [reputation-model.md:222-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L239)
- [reputation-model.md:275-303](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L275-L303)
- [reputation-model.md:319-340](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L319-L340)

### Practical Examples

#### Implementing a Custom Gate
To integrate reputation-based access control:
1. Create a `SigvaraGate` with your RPC URL, contract addresses, chain ID, threshold, and a stable audience.
2. When a user wants to perform a protected action, call `challenge(did)` and return the challenge object to the client.
3. Have the agent sign `challenge.payload`.
4. Call `admit(did, challenge, signature)` and inspect the result.
5. If `ok` is false, handle the specific `reason`.

For multi-instance deployments, provide a shared `NonceStore` with an atomic `consume` method.

**Section sources**
- [gate.ts:110-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L110-L149)
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L177-L241)
- [README.md:127-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/README.md#L127-L151)

#### Integrating With Existing Access Control Systems
Use the gate as an authorization middleware:
- Protect routes or API endpoints by calling the gate before executing business logic.
- Map refusal reasons to HTTP status codes or application-specific errors.
- Cache or log decisions for observability, but do not cache admission results across challenge lifetimes.
- Treat `not_active` differently from `below_threshold` in user-facing messaging.

**Section sources**
- [gate.ts:28-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L28-L41)
- [gate.test.ts:45-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L45-L70)

#### Handling Authorization Failures
- `bad_proof`: reject immediately; ask the client to retry with a fresh challenge if needed.
- `replayed`: reject and warn about replay attempts; require a new challenge.
- `not_active`: inform the operator that the agent is not active; do not direct them to earn points.
- `below_threshold`: inform the agent that their reputation is too low; include the current score and threshold.

**Section sources**
- [gate.ts:28-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L28-L41)
- [gate.test.ts:53-70](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L53-L70)

### Security Considerations

#### Nonce Expiration and Bounded State
- Challenges expire based on the signed timestamp plus the gate’s TTL.
- Nonces are dropped after expiry through opportunistic pruning.
- The default in-memory store keeps state bounded by issue rate rather than uptime.

#### Distributed Replay Protection
- The default store is process-local.
- Behind a load balancer, implement a shared store with atomic `consume`.
- Without atomic consume, two concurrent requests with the same nonce could both observe it unspent; the gate adds an in-process guard, but that does not protect across processes.

#### Attack Prevention
- Invalid proofs never consume nonces, preventing denial-of-service via nonce exhaustion.
- Audience binding prevents relay attacks where one service’s response is reused at another.
- Using matured score prevents short-lived farms from passing gates before maturity catches up.
- Threshold selection should account for the reachable ceiling when external trust and propagation are limited.

**Section sources**
- [gate.ts:14-26](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L14-L26)
- [gate.ts:151-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L151-L175)
- [gate.test.ts:96-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L96-L106)
- [gate.test.ts:156-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L156-L183)
- [gate.test.ts:210-238](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L210-L238)
- [reputation-model.md:222-239](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L222-L239)
- [reputation-model.md:319-340](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/reputation-model.md#L319-L340)

### Integration Patterns for Web Applications
Recommended pattern:
1. Server-side gate instance with a stable audience.
2. Client-side agent signs challenge payloads.
3. Middleware enforces admission before route handlers.
4. Clear error messages distinguish authentication failures from reputation failures.
5. Shared nonce store for horizontally scaled deployments.
6. Monitoring for replay attempts and repeated `bad_proof` failures.

```mermaid
flowchart TD
Request["HTTP Request"] --> Auth["Authentication Layer"]
Auth --> GateCall["SigvaraGate.admit()"]
GateCall --> Decision{"Admitted?"}
Decision --> |No| Error["Return error with reason"]
Decision --> |Yes| Handler["Business Logic Handler"]
Error --> Log["Log reason and metadata"]
Handler --> Response["Authorized Response"]
```
## Dependency Analysis
The gate depends on:
- `SigvaraVerifier` for signature verification, activity checks, and reputation queries.
- `NonceStore` for replay prevention.
- Configuration values for threshold, audience, TTL, and chain connectivity.

```mermaid
graph LR
Gate["SigvaraGate"] --> Verifier["SigvaraVerifier"]
Gate --> NonceStore["NonceStore"]
Verifier --> Chain["Reputation Contract"]
Gate --> Config["GateConfig"]
```

**Diagram sources**
- [gate.ts:126-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L126-L149)

**Section sources**
- [gate.ts:126-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L126-L149)

## Performance Considerations
- The gate avoids chain reads until after signature verification, reducing unnecessary RPC work.
- It reads the matured total score directly rather than fetching the full reputation breakdown, minimizing contract calls.
- Nonce pruning runs opportunistically and stops at the first live entry in the default store, keeping admission cost proportional to recent activity rather than total lifetime state.
- Use a shared nonce store with atomic `consume` in production fleets to avoid race conditions and reduce round trips.

**Section sources**
- [gate.ts:182-187](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L182-L187)
- [gate.ts:228-235](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L228-L235)
- [gate.ts:74-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L74-L108)
- [gate.test.ts:241-291](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L241-L291)

## Troubleshooting Guide

### Common Issues and Resolutions
- **Repeated `bad_proof`**: Check that the client signs `challenge.payload` and returns the correct signature format. Ensure the audience matches the gate configuration.
- **Unexpected `replayed`**: Ensure the client requests a fresh challenge for each attempt. If using multiple server instances, configure a shared nonce store with atomic `consume`.
- **Agents stuck at `not_active`**: Investigate bonding, suspension, or slashing status. Do not advise earning points as the fix.
- **Agents failing at `below_threshold`**: Review the current score and threshold. Consider adjusting the threshold relative to the reachable reputation ceiling.

### Debugging Tips
- Inspect the `reason` field in `AdmitResult`; it tells you exactly which layer failed.
- Confirm that the nonce comes from the signed payload, not a caller-modified wrapper.
- Verify that the TTL and audience are set consistently across clients and servers.
- Monitor nonce store growth and pruning behavior in production.

**Section sources**
- [gate.ts:28-41](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L28-L41)
- [gate.test.ts:72-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L72-L106)
- [gate.test.ts:156-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/gate.test.ts#L156-L183)
- [README.md:127-151](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/README.md#L127-L151)

## Conclusion
The Sigvara SDK gate provides a focused, secure, and debuggable authorization layer. It combines challenge-response authentication, nonce-based replay protection, activity checks, and matured reputation threshold enforcement. By returning explicit refusal reasons and separating authentication from authorization, it enables integrators to build robust reputation-based access control for web applications and other systems.

When deploying in production, prioritize:
- A stable audience per service.
- A shared nonce store with atomic consume.
- Careful threshold selection aligned with the reachable reputation ceiling.
- Clear handling of each refusal reason in user-facing flows.
## Appendices

### Gate Configuration Reference
| Field | Description | Notes |
|---|---|---|
| `rpcUrl` | Ethereum RPC endpoint | Used by the verifier to read on-chain data |
| `addresses` | Contract addresses | Identity, reputation, and staking addresses |
| `chainId` | Optional chain identifier | Helps bind signatures to a specific chain |
| `threshold` | Minimum matured score required | Choose against the reachable ceiling |
| `audience` | Stable service identifier | Signed into every challenge to prevent relays |
| `ttlSeconds` | Challenge validity duration | Default applies if omitted |
| `nonceStore` | Optional custom nonce store | Required for multi-instance safety |

**Section sources**
- [gate.ts:110-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/gate.ts#L110-L124)
