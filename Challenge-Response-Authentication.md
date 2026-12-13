# Challenge-Response Authentication

<cite>
**Referenced Files in This Document**
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [challenge.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts)
- [quickstart.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md)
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
This document explains the challenge-response authentication mechanism used by Sigvara for secure peer-to-peer agent identity verification. The system uses cryptographic challenges signed with Ed25519 keys, time-bound validity through a TTL, and dual-binding to prevent relay attacks. It covers how challenges are generated, how responses are signed, how signatures are verified, and how both prover and audience identities are bound to protect against replay and relay threats. Practical bidirectional flows between two agents are included, along with security considerations, integration patterns, and error handling guidance.

This page describes the SDK in 1.0.0-alpha.25, published to npm on 13 December 2026. Nothing on this page changed in 1.0.0-alpha.25 or 1.0.0-alpha.24. New since 1.0.0-alpha.22: `verifySignature` answers false for a DID whose address has a bad checksum, before any read, instead of throwing. Nothing on this page changed in 1.0.0-alpha.22. New since 1.0.0-alpha.20: `SigvaraVerifier`, whose `verifySignature` reads the agent's key on chain, asks the RPC its chain id once, before its first read, and given a `chainId` refuses to read from an RPC that serves another chain. Nothing on this page changed in 1.0.0-alpha.20. New since 1.0.0-alpha.18: a gate keeps a spent nonce marked for `MAX_FUTURE_SKEW_SECONDS` plus a second past the challenge's window. Nothing on this page changed in 1.0.0-alpha.18 or 1.0.0-alpha.17. New since 1.0.0-alpha.15: `generateChallenge` takes an optional fourth argument that makes the nonce, which is how a gate with `challengeSecret` marks the challenges it issues, and a gate records a spent nonce for one agent and one audience. Nothing on this page changed in 1.0.0-alpha.13, 1.0.0-alpha.14 or 1.0.0-alpha.15. The last of those added `sigvara-mcp`, whose proof tools issue and check these challenges; the two before it added `atomicNonceStore`, the gate's `instances` and `profile` settings, and payment outcomes signed by the payer. New since 1.0.0-alpha.11: the agent's `signChallenge` is removed, so a call does not compile in TypeScript and throws in JavaScript, and `signChallengeFor` is the way to sign. New since 1.0.0-alpha.10: `verifySignature` requires the expected audience (see the [changelog](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/CHANGELOG.md)). These changes are new since 1.0.0-alpha.9 (listed in the [changelog](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/CHANGELOG.md)): `SigvaraAgent.signChallengeFor`, the refusal of a challenge dated more than 60 seconds ahead, and the agent keeping its secret key in a private field.

## Project Structure
The challenge-response authentication is implemented in the SDK under the packages directory:
- Core challenge generation, signing, parsing, and expiration logic lives in the challenge module.
- The agent class exposes high-level methods for issuing and responding to challenges.
- Tests validate nonce uniqueness, signature correctness, payload parsing, TTL behavior, and relay attack prevention.
- Documentation shows an end-to-end example of agent-to-agent authentication.

```mermaid
graph TB
subgraph "SDK"
A["agent.ts<br/>High-level agent API"]
B["challenge.ts<br/>Challenge generation, signing, parsing, TTL"]
T["challenge.test.ts<br/>Behavioral tests"]
end
D["quickstart.md<br/>End-to-end usage example"]
A --> B
T --> B
D --> A
D --> B
```

**Diagram sources**
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [challenge.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts)
- [quickstart.md:139-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L139-L171)

**Section sources**
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [challenge.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts)
- [quickstart.md:139-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L139-L171)

## Core Components
- SigvaraAgent: Provides a high-level interface for agents to issue challenges and sign challenge payloads. It encapsulates key management, DID derivation, and default TTL configuration.
- Challenge Module: Implements challenge payload construction (v2), Ed25519 signing and verification, payload parsing, and TTL-based expiration checks. It also enforces audience binding to prevent relay attacks.

Key responsibilities:
- Generate time-bound challenges with unique nonces and explicit audience binding.
- Sign challenge payloads using the agent’s private key, and (with `signChallengeFor`) only when the challenge is addressed to the verifier the agent means to prove itself to.
- Verify signatures and parse payloads safely.
- Enforce expiration and reject malformed, unparseable or far-future-dated payloads.

**Section sources**
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)

## Architecture Overview
The authentication flow is a standard challenge-response protocol between two agents:
- Verifier issues a challenge targeting the prover’s DID and binding itself as the audience.
- Prover signs the challenge payload with its private key.
- Verifier verifies the signature against the prover’s public key and ensures the audience matches the verifier’s DID.
- Optional reputation checks can be performed after successful signature verification.

```mermaid
sequenceDiagram
participant V as "Verifier Agent"
participant P as "Prover Agent"
participant C as "Challenge Module"
V->>C : generateChallenge(proverDid, verifierDid, ttlSeconds)
C-->>V : Challenge {payload, nonce, timestamp, expiresAt}
V->>P : Send payload + nonce
P->>C : signChallenge(payload, privateKey)
C-->>P : base58-encoded signature
P->>V : Return signature
V->>C : verifyChallenge(payload, signature, publicKey)
C-->>V : boolean result
Note over V,P : Audience binding prevents relay attacks
```

**Diagram sources**
- [agent.ts:70-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L70-L124)
- [challenge.ts:49-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L96)
- [quickstart.md:139-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L139-L171)

## Detailed Component Analysis

### Challenge Generation and Dual-Binding Security
The challenge module constructs v2 payloads that bind both the prover’s DID and the audience (the verifier). This dual-binding prevents relay attacks where a valid response intended for one verifier could be reused against another.

- Parameters:
  - proverDid: The DID of the agent being authenticated.
  - audience: The DID or stable identifier of the verifier; required and validated.
  - ttlSeconds: Time-to-live for the challenge; defaults to a safe value if not provided.
  - mintNonce: Optional, from 1.0.0-alpha.16. A function given the timestamp that makes the nonce, for a gate that wants to recognise its own challenges later. It may not return a newline.

- Output:
  - payload: Newline-delimited fields including header, did, aud, nonce, ts.
  - nonce: Unique random hex string per challenge, unless `mintNonce` makes it.
  - timestamp: Current Unix seconds.
  - expiresAt: Computed expiration based on timestamp plus ttlSeconds.

Security properties:
- Audience binding ensures a signature created for one verifier cannot authenticate to another, provided the signer checks the audience before it signs. The agent's `signChallenge` signed whatever it was handed, so a verifier could give an agent a payload naming a different verifier, collect the signature, and present it there as the agent. It is removed in 1.0.0-alpha.12. `signChallengeFor` makes the check (alpha.9 has only `signChallenge`, so check the payload's audience yourself).
- Nonce uniqueness prevents replay within the same session context.
- Strict field validation rejects newline injection and empty audiences.

```mermaid
flowchart TD
Start(["generateChallenge"]) --> ValidateAudience["Validate audience is present and newline-free"]
ValidateAudience --> ValidateProver["Validate prover DID is newline-free"]
ValidateProver --> CreateTimestamp["Create current timestamp"]
CreateTimestamp --> CreateNonce["Generate unique nonce, or call mintNonce(timestamp)"]
CreateNonce --> BuildPayload["Build v2 payload with did, aud, nonce, ts"]
BuildPayload --> ComputeExpiry["Compute expiresAt = timestamp + ttlSeconds"]
ComputeExpiry --> ReturnChallenge["Return Challenge object"]
```

**Diagram sources**
- [challenge.ts:49-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L77)

**Section sources**
- [challenge.ts:49-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L77)
- [challenge.test.ts:16-37](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts#L16-L37)

### Signing Challenges
Agents sign challenge payloads using their Ed25519 private keys. The resulting signature is base58-encoded for transport.

- Input:
  - payload: The exact bytes to be signed (UTF-8 encoded).
  - secretKey: The agent’s private key bytes.

- Output:
  - base58-encoded signature suitable for transmission back to the verifier.

Verification requires the corresponding public key and the original payload.

The agent's `signChallenge`, removed in 1.0.0-alpha.12, did not look at what it signed. `SigvaraAgent.signChallengeFor(payload, audience)` parses the payload first and signs only a v2 challenge that names this agent as the prover and names exactly the audience the caller passes (the origin it connected to, or the peer's DID). Any other payload makes it throw and sign nothing.

```mermaid
flowchart TD
Start(["signChallenge"]) --> EncodePayload["Encode payload to UTF-8 bytes"]
EncodePayload --> SignBytes["Sign bytes with Ed25519 private key"]
SignBytes --> Base58Encode["Base58 encode signature"]
Base58Encode --> ReturnSignature["Return base58-encoded signature"]
```

**Diagram sources**
- [challenge.ts:79-84](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L79-L84)

**Section sources**
- [challenge.ts:79-84](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L79-L84)
- [challenge.test.ts:53-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts#L53-L82)

### Signature Verification and Payload Parsing
Verification decodes the base58 signature, validates length, and checks it against the payload and public key. Payload parsing supports both legacy v1 and current v2 formats, ensuring backward compatibility while enforcing strict structure for v2. `verifySignature` itself refuses a v1 payload, because it names no audience to check.

- Verification:
  - Decodes base58 signature to raw bytes.
  - Validates signature length.
  - Verifies Ed25519 signature over the payload bytes.

- Parsing:
  - Detects v2 vs v1 headers.
  - For v2, parses newline-delimited fields and validates presence and types.
  - For v1, extracts DID, nonce, and timestamp from colon-delimited segments.

```mermaid
flowchart TD
Start(["verifyChallenge / parseChallengePayload"]) --> DecodeSig["Decode base58 signature"]
DecodeSig --> CheckLength{"Signature length == 64?"}
CheckLength --> |No| Reject["Reject invalid signature"]
CheckLength --> |Yes| VerifyEd25519["Verify Ed25519 signature"]
VerifyEd25519 --> Result{"Valid?"}
Result --> |No| Reject
Result --> |Yes| Accept["Accept signature"]
ParseHeader["Parse header to detect v1/v2"] --> V2Check{"Starts with v2 header?"}
V2Check --> |Yes| ParseV2["Parse newline-delimited fields"]
V2Check --> |No| ParseV1["Parse colon-delimited legacy fields"]
ParseV2 --> ValidateFields["Validate required fields"]
ParseV1 --> ValidateLegacy["Validate legacy fields"]
```

**Diagram sources**
- [challenge.ts:86-145](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L86-L145)

**Section sources**
- [challenge.ts:86-145](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L86-L145)
- [challenge.test.ts:39-51](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts#L39-L51)

### Expiration and Replay Prevention
Challenges include a timestamp and TTL. Expired or malformed payloads are treated conservatively as expired to avoid false positives.

- Expiration check:
  - Parses payload to extract timestamp.
  - Compares current time minus timestamp against maxAgeSeconds.
  - Treats a payload dated more than 60 seconds (`MAX_FUTURE_SKEW_SECONDS`) ahead of the verifier's clock as expired. Before 1.0.0-alpha.10 a payload dated ahead counted as fresh for as long as its date stayed ahead, so a signature over one dated ten years out worked for ten years.
  - Treats unparseable payloads as expired.

- Replay prevention:
  - Unique nonce per challenge reduces replay risk.
  - Audience binding prevents reuse across verifiers.
  - TTL limits the window for replay.
  - `verifySignature` has no memory, so without a gate the nonce is yours to track. `SigvaraGate` records a spent nonce for one agent and one audience, as a hash of agent, audience and nonce read from the signed bytes ([gate.ts:403-409](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L403-L409)).
  - A gate accepts any fresh challenge for its audience that the agent signed, including one the agent wrote itself. With `challengeSecret` it accepts only the ones it issued, and refuses any other with `bad_proof` before any read ([gate.ts:201-208](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L201-L208)).

```mermaid
flowchart TD
Start(["isChallengeExpired"]) --> TryParse["Try parse payload"]
TryParse --> ParseOk{"Parsed successfully?"}
ParseOk --> |No| MarkExpired["Mark as expired"]
ParseOk --> |Yes| ExtractTs["Extract timestamp"]
ExtractTs --> Compare["Expired if now - ts > maxAgeSeconds, or if ts is more than 60 s ahead of now"]
Compare --> Expired{"Expired?"}
Expired --> |Yes| ReturnTrue["Return true"]
Expired --> |No| ReturnFalse["Return false"]
```

**Diagram sources**
- [challenge.ts:156-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L156-L168)

**Section sources**
- [challenge.ts:156-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L156-L168)
- [challenge.test.ts:84-107](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts#L84-L107)

### Agent API: issueChallenge() and signChallengeFor()
The agent class wraps challenge functionality:
- issueChallenge(peerDid, ttlSeconds?): Generates a challenge targeting the peer’s DID and binding this agent’s DID as the audience. Uses default TTL if not specified.
- signChallengeFor(payload, audience): Signs the payload only if it is a v2 challenge naming this agent as the prover and exactly `audience` as the verifier, and otherwise throws and signs nothing. It is the only signing method on the agent from 1.0.0-alpha.12, when `signChallenge(payload)`, which signed whatever it was handed, was removed. Code that built the payload itself can use the exported function `signChallenge(payload, secretKey)`.

These methods provide a simple interface for real-time authentication scenarios. The agent holds its secret key in a true private field, so `JSON.stringify(agent)` and a logged agent do not carry it (on alpha.9 the key is an ordinary property and they do).

```mermaid
classDiagram
class SigvaraAgent {
-keyPair
-_agentAddress
-_chainId
-_challengeTtl
+issueChallenge(peerDid, ttlSeconds) Challenge
+signChallengeFor(payload, audience) string
}
class ChallengeModule {
+generateChallenge(proverDid, audience, ttlSeconds, mintNonce) Challenge
+signChallenge(payload, secretKey) string
+verifyChallenge(payload, signature, publicKey) boolean
+parseChallengePayload(payload) ParsedChallenge
+isChallengeExpired(payload, maxAgeSeconds) boolean
}
SigvaraAgent --> ChallengeModule : "uses"
```

**Diagram sources**
- [agent.ts:7-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L125)
- [challenge.ts:49-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L168)

**Section sources**
- [agent.ts:70-124](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L70-L124)
- [challenge.ts:49-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L49-L96)

### Bidirectional Authentication Flows
Two agents can authenticate each other by exchanging challenges and signatures:
- Agent A issues a challenge to Agent B, binding A as the audience.
- Agent B signs the challenge and returns the signature to A. B should sign with `signChallengeFor(payload, A.did)`, which refuses a payload not addressed to A.
- A verifies B’s signature, passing its own DID as the expected audience, and optionally checks reputation thresholds.
- Then Agent B issues a challenge to Agent A, binding B as the audience.
- Agent A signs and returns the signature to B.
- B verifies A’s signature and optionally checks reputation thresholds.

This mutual exchange establishes trust in both directions without a central authority.

```mermaid
sequenceDiagram
participant A as "Agent A"
participant B as "Agent B"
A->>B : Issue challenge to B (audience=A.did)
B-->>A : Signed challenge response
A->>A : Verify B's signature + optional reputation check
B->>A : Issue challenge to A (audience=B.did)
A-->>B : Signed challenge response
B->>B : Verify A's signature + optional reputation check
```

**Diagram sources**
- [quickstart.md:139-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L139-L171)

**Section sources**
- [quickstart.md:139-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L139-L171)

## Dependency Analysis
The challenge-response system has clear dependencies:
- SigvaraAgent depends on the challenge module for generating and signing challenges.
- The challenge module depends on cryptographic primitives (tweetnacl) and utility functions for base58 encoding/decoding.
- Tests validate core behaviors and edge cases, including audience binding and expiration.

```mermaid
graph LR
Agent["agent.ts"] --> Challenge["challenge.ts"]
Challenge --> NaCl["tweetnacl"]
Challenge --> Keys["keys.ts"]
Tests["challenge.test.ts"] --> Challenge
Docs["quickstart.md"] --> Agent
Docs --> Challenge
```

**Diagram sources**
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [challenge.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts)
- [quickstart.md:139-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L139-L171)

**Section sources**
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [challenge.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts)
- [quickstart.md:139-171](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L139-L171)

## Performance Considerations
- Challenge generation is lightweight: random nonce creation, timestamp capture, and string assembly.
- Signing and verification use Ed25519 operations which are efficient for real-time authentication.
- TTL checks involve simple arithmetic and timestamp comparisons.
- Avoid unnecessary re-parsing of payloads; cache parsed results when processing multiple related messages.
- Use appropriate TTL values balancing security and latency; shorter TTLs reduce replay windows but require tighter clock synchronization.
## Troubleshooting Guide
Common issues and resolutions:
- Expired challenges: Ensure clients synchronize clocks and respect TTL. If payloads are malformed, they are treated as expired.
- Invalid signatures: Verify that the correct public key is used and that the payload was not altered during transit.
- Relay attack failures: Confirm that the audience in the challenge matches the verifier’s DID; mismatched audiences will cause verification to fail.
- `signChallengeFor` throws: the payload is not a v2 Sigvara challenge, names a different prover, or is addressed to a different audience than the one you passed. Nothing was signed.
- A challenge is refused as expired although it is fresh: check the clocks. A payload dated more than 60 seconds ahead of the verifier's clock is refused.
- Nonce collisions: Each challenge should have a unique nonce; ensure proper randomness sources are available.

Error handling patterns:
- Throwing errors for invalid inputs (e.g., missing audience, newline injection).
- Returning false for failed signature verification.
- Treating unparseable payloads as expired to err on the side of caution.

**Section sources**
- [challenge.ts:56-64](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L56-L64)
- [challenge.ts:86-96](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L86-L96)
- [challenge.ts:156-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L156-L168)
- [challenge.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/test/challenge.test.ts)

## Conclusion
Sigvara’s challenge-response authentication provides a robust, decentralized method for peer-to-peer agent identity verification. By combining time-bound challenges, Ed25519 signatures, and dual-binding of prover and audience identities, it mitigates replay and relay attacks while enabling efficient real-time authentication flows. Proper implementation of TTL, nonce management, and audience validation ensures strong security guarantees. Integration patterns demonstrated in the quickstart guide show how agents can mutually authenticate without relying on a central authority.
