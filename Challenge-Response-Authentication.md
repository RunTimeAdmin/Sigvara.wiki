# Challenge-Response Authentication

<cite>
**Referenced Files in This Document**
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts)
- [challenge.test.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts)
- [quickstart.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md)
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
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L1-L83)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L1-L168)
- [challenge.test.ts:1-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L1-L175)
- [quickstart.md:140-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md#L140-L169)

**Section sources**
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L1-L83)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L1-L168)
- [challenge.test.ts:1-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L1-L175)
- [quickstart.md:140-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md#L140-L169)

## Core Components
- SigvaraAgent: Provides a high-level interface for agents to issue challenges and sign challenge payloads. It encapsulates key management, DID derivation, and default TTL configuration.
- Challenge Module: Implements challenge payload construction (v2), Ed25519 signing and verification, payload parsing, and TTL-based expiration checks. It also enforces audience binding to prevent relay attacks.

Key responsibilities:
- Generate time-bound challenges with unique nonces and explicit audience binding.
- Sign challenge payloads using the agent’s private key.
- Verify signatures and parse payloads safely.
- Enforce expiration and reject malformed or unparseable payloads.

**Section sources**
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L1-L83)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L1-L168)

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
- [agent.ts:68-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L68-L81)
- [challenge.ts:43-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L43-L87)
- [quickstart.md:140-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md#L140-L169)

## Detailed Component Analysis

### Challenge Generation and Dual-Binding Security
The challenge module constructs v2 payloads that bind both the prover’s DID and the audience (the verifier). This dual-binding prevents relay attacks where a valid response intended for one verifier could be reused against another.

- Parameters:
  - proverDid: The DID of the agent being authenticated.
  - audience: The DID or stable identifier of the verifier; required and validated.
  - ttlSeconds: Time-to-live for the challenge; defaults to a safe value if not provided.

- Output:
  - payload: Newline-delimited fields including header, did, aud, nonce, ts.
  - nonce: Unique random hex string per challenge.
  - timestamp: Current Unix seconds.
  - expiresAt: Computed expiration based on timestamp plus ttlSeconds.

Security properties:
- Audience binding ensures a signature created for one verifier cannot authenticate to another.
- Nonce uniqueness prevents replay within the same session context.
- Strict field validation rejects newline injection and empty audiences.

```mermaid
flowchart TD
Start(["generateChallenge"]) --> ValidateAudience["Validate audience is present and newline-free"]
ValidateAudience --> ValidateProver["Validate prover DID is newline-free"]
ValidateProver --> CreateNonce["Generate unique nonce"]
CreateNonce --> CreateTimestamp["Create current timestamp"]
CreateTimestamp --> BuildPayload["Build v2 payload with did, aud, nonce, ts"]
BuildPayload --> ComputeExpiry["Compute expiresAt = timestamp + ttlSeconds"]
ComputeExpiry --> ReturnChallenge["Return Challenge object"]
```

**Diagram sources**
- [challenge.ts:43-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L43-L68)

**Section sources**
- [challenge.ts:43-68](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L43-L68)
- [challenge.test.ts:15-36](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L15-L36)

### Signing Challenges
Agents sign challenge payloads using their Ed25519 private keys. The resulting signature is base58-encoded for transport.

- Input:
  - payload: The exact bytes to be signed (UTF-8 encoded).
  - secretKey: The agent’s private key bytes.

- Output:
  - base58-encoded signature suitable for transmission back to the verifier.

Verification requires the corresponding public key and the original payload.

```mermaid
flowchart TD
Start(["signChallenge"]) --> EncodePayload["Encode payload to UTF-8 bytes"]
EncodePayload --> SignBytes["Sign bytes with Ed25519 private key"]
SignBytes --> Base58Encode["Base58 encode signature"]
Base58Encode --> ReturnSignature["Return base58-encoded signature"]
```

**Diagram sources**
- [challenge.ts:70-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L70-L75)

**Section sources**
- [challenge.ts:70-75](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L70-L75)
- [challenge.test.ts:52-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L52-L81)

### Signature Verification and Payload Parsing
Verification decodes the base58 signature, validates length, and checks it against the payload and public key. Payload parsing supports both legacy v1 and current v2 formats, ensuring backward compatibility while enforcing strict structure for v2.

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
- [challenge.ts:77-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L77-L136)

**Section sources**
- [challenge.ts:77-136](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L77-L136)
- [challenge.test.ts:38-50](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L38-L50)

### Expiration and Replay Prevention
Challenges include a timestamp and TTL. Expired or malformed payloads are treated conservatively as expired to avoid false positives.

- Expiration check:
  - Parses payload to extract timestamp.
  - Compares current time minus timestamp against maxAgeSeconds.
  - Treats unparseable payloads as expired.

- Replay prevention:
  - Unique nonce per challenge reduces replay risk.
  - Audience binding prevents reuse across verifiers.
  - TTL limits the window for replay.

```mermaid
flowchart TD
Start(["isChallengeExpired"]) --> TryParse["Try parse payload"]
TryParse --> ParseOk{"Parsed successfully?"}
ParseOk --> |No| MarkExpired["Mark as expired"]
ParseOk --> |Yes| ExtractTs["Extract timestamp"]
ExtractTs --> Compare["Compare now - ts > maxAgeSeconds"]
Compare --> Expired{"Expired?"}
Expired --> |Yes| ReturnTrue["Return true"]
Expired --> |No| ReturnFalse["Return false"]
```

**Diagram sources**
- [challenge.ts:138-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L138-L149)

**Section sources**
- [challenge.ts:138-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L138-L149)
- [challenge.test.ts:83-98](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L83-L98)

### Agent API: issueChallenge() and signChallenge()
The agent class wraps challenge functionality:
- issueChallenge(peerDid, ttlSeconds?): Generates a challenge targeting the peer’s DID and binding this agent’s DID as the audience. Uses default TTL if not specified.
- signChallenge(payload): Signs the received challenge payload with the agent’s private key.

These methods provide a simple interface for real-time authentication scenarios.

```mermaid
classDiagram
class SigvaraAgent {
-keyPair
-_agentAddress
-_chainId
-_challengeTtl
+issueChallenge(peerDid, ttlSeconds) Challenge
+signChallenge(payload) string
}
class ChallengeModule {
+generateChallenge(proverDid, audience, ttlSeconds) Challenge
+signChallenge(payload, secretKey) string
+verifyChallenge(payload, signature, publicKey) boolean
+parseChallengePayload(payload) ParsedChallenge
+isChallengeExpired(payload, maxAgeSeconds) boolean
}
SigvaraAgent --> ChallengeModule : "uses"
```

**Diagram sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L7-L82)
- [challenge.ts:43-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L43-L149)

**Section sources**
- [agent.ts:68-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L68-L81)
- [challenge.ts:43-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L43-L87)

### Bidirectional Authentication Flows
Two agents can authenticate each other by exchanging challenges and signatures:
- Agent A issues a challenge to Agent B, binding A as the audience.
- Agent B signs the challenge and returns the signature to A.
- A verifies B’s signature and optionally checks reputation thresholds.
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
- [quickstart.md:140-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md#L140-L169)

**Section sources**
- [quickstart.md:140-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md#L140-L169)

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
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L1-L83)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L1-L168)
- [challenge.test.ts:1-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L1-L175)
- [quickstart.md:140-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md#L140-L169)

**Section sources**
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L1-L83)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L1-L168)
- [challenge.test.ts:1-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L1-L175)
- [quickstart.md:140-169](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/docs/quickstart.md#L140-L169)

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
- Nonce collisions: Each challenge should have a unique nonce; ensure proper randomness sources are available.

Error handling patterns:
- Throwing errors for invalid inputs (e.g., missing audience, newline injection).
- Returning false for failed signature verification.
- Treating unparseable payloads as expired to err on the side of caution.

**Section sources**
- [challenge.ts:48-56](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L48-L56)
- [challenge.ts:77-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L77-L87)
- [challenge.ts:138-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/challenge.ts#L138-L149)
- [challenge.test.ts:100-175](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/test/challenge.test.ts#L100-L175)

## Conclusion
Sigvara’s challenge-response authentication provides a robust, decentralized method for peer-to-peer agent identity verification. By combining time-bound challenges, Ed25519 signatures, and dual-binding of prover and audience identities, it mitigates replay and relay attacks while enabling efficient real-time authentication flows. Proper implementation of TTL, nonce management, and audience validation ensures strong security guarantees. Integration patterns demonstrated in the quickstart guide show how agents can mutually authenticate without relying on a central authority.
