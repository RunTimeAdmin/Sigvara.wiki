# TypeScript SDK

<cite>
**Referenced Files in This Document**
- [index.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [challenge.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts)
- [did.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts)
- [keys.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts)
- [stake.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts)
- [abis.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts)
- [types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md)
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
This document explains Sigvara’s TypeScript SDK for agent identity, cryptographic authentication, reputation checks, stake management, and gate-based access control. It covers:
- Agent creation with Ed25519 keys and DID derivation
- Challenge-response authentication and signature verification
- Verifier functions for reputation and threshold validation
- Gate-based admission with nonce management and detailed refusal reasons
- Stake deposit automation
- Integration patterns for web apps, backend services, and smart contract interactions
- Troubleshooting guidance for cryptography and network issues

The SDK is modular: agent operations, verification utilities, and access control are separated into focused modules with a clean public API surface.

## Project Structure
The SDK lives under `packages/sdk/src` and exposes a cohesive API through its index. The main modules are:
- Public entry point that re-exports the stable API
- Agent operations for key generation, DID helpers, and challenge signing
- Verifier for on-chain reads and signature verification
- Gate for admission decisions with replay protection
- Cryptographic primitives and encoding utilities
- DID formatting and hashing
- Challenge payload generation, parsing, and expiry checks
- Stake deposit helper
- Contract ABIs and shared types

```mermaid
graph TB
Index["index.ts<br/>Public API"] --> Agent["agent.ts<br/>SigvaraAgent"]
Index --> Verifier["verifier.ts<br/>SigvaraVerifier + registerAgent"]
Index --> Gate["gate.ts<br/>SigvaraGate"]
Index --> Challenge["challenge.ts<br/>generate/sign/verify/parse"]
Index --> Did["did.ts<br/>format/parse/hash"]
Index --> Keys["keys.ts<br/>base58/hex/Ed25519 helpers"]
Index --> Stake["stake.ts<br/>depositStake"]
Verifier --> Abis["abis.ts<br/>Identity/Reputation/Staking ERC20"]
Verifier --> Types["types.ts<br/>shared types"]
Gate --> Verifier
Agent --> Challenge
Agent --> Did
Agent --> Keys
```

**Diagram sources**
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L83)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L168)
- [did.ts:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L1-L29)
- [keys.ts:1-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L1-L126)
- [stake.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L1-L40)
- [abis.ts:1-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L38)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)

**Section sources**
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)
- [README.md:1-158](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L1-L158)

## Core Components
- SigvaraAgent: Creates Ed25519 keypairs, derives DIDs and hashes, issues challenges, and signs payloads.
- SigvaraVerifier: Reads on-chain identity, reputation, and stake; verifies signatures against chain-published keys; builds DID Documents.
- SigvaraGate: Issues challenges, enforces replay protection via nonces, checks agent activity and reputation thresholds, and returns structured admission results.
- Challenge utilities: Generate v2 payloads with audience binding, sign/verify Ed25519 signatures, parse payloads, and check expiry.
- DID utilities: Format, parse, and hash DIDs consistently with on-chain logic.
- Key utilities: Base58 encode/decode, hex conversion, seed-to-keypair, bytes32 conversions, and multibase encoding for DID Documents.
- Stake helper: Approve token allowance and deposit stake in one flow.

Key responsibilities:
- Agent operations: key generation, DID derivation, challenge issuance and signing
- Verification: on-chain reads, signature verification, DID Document construction
- Access control: admission decision with clear refusal reasons and nonce management
- Utilities: cryptography, encoding, and ABI/type definitions

**Section sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L82)
- [verifier.ts:15-209](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L15-L209)
- [gate.ts:126-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L126-L241)
- [challenge.ts:43-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L149)
- [did.ts:8-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L8-L28)
- [keys.ts:7-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L7-L125)
- [stake.ts:15-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L15-L39)

## Architecture Overview
The SDK separates concerns across modules and integrates with Ethereum contracts via ethers. Agents generate keys and DIDs, verifiers read state and verify signatures, and gates enforce policy using verified proofs and on-chain reputation.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Agent as "SigvaraAgent"
participant Verifier as "SigvaraVerifier"
participant Gate as "SigvaraGate"
participant Chain as "On-chain Contracts"
Client->>Agent : generate({ agentAddress, chainId })
Agent-->>Client : { agent, privateKey }
Client->>Verifier : registerAgent(operatorSigner, agentAddress, pubKeyBytes32, identityAddr, proof)
Verifier->>Chain : registerAgent(...)
Chain-->>Verifier : event AgentRegistered(didHash)
Verifier-->>Client : { didHash, txHash }
Client->>Gate : challenge(agentDid)
Gate-->>Client : Challenge(payload, nonce, timestamp, expiresAt)
Client->>Agent : signChallenge(challenge.payload)
Agent-->>Client : signatureBase58
Client->>Gate : admit(agentDid, challenge, signatureBase58)
Gate->>Verifier : verifySignature(did, payload, sig, ttl, audience)
Verifier->>Chain : getIdentity(didHash), isActive(didHash), getTotalScore(didHash)
Chain-->>Verifier : identity, status, score
Verifier-->>Gate : verified
Gate-->>Client : AdmitResult(ok, reason, score, threshold, did)
```

**Diagram sources**
- [agent.ts:41-81](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L41-L81)
- [verifier.ts:224-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L224-L264)
- [verifier.ts:55-116](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L55-L116)
- [verifier.ts:124-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L124-L183)
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L177-L241)
- [challenge.ts:43-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L87)

## Detailed Component Analysis

### Agent Operations (SigvaraAgent)
Responsibilities:
- Generate secure Ed25519 keypairs from random seeds
- Derive DID and DID hash consistent with on-chain logic
- Issue challenges bound to a peer DID and an audience
- Sign challenge payloads with the agent’s private key

Key behaviors:
- Static factory generates a new agent and returns the raw private key for secure storage
- DID and hash are derived deterministically from agent address and chain ID
- Challenges include prover DID, audience, nonce, and timestamp
- Signing uses Ed25519 over UTF-8 payload and returns base58-encoded signatures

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
```

**Diagram sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L82)

**Section sources**
- [agent.ts:7-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L7-L82)
- [did.ts:8-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L8-L28)
- [keys.ts:89-106](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L89-L106)
- [challenge.ts:43-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L87)

### Verifier Functions (SigvaraVerifier)
Responsibilities:
- Read agent identity, status, reputation factors and total score
- Check minimum stake and threshold compliance
- Verify challenge-response signatures against on-chain public keys
- Build W3C-compliant DID Documents

Security considerations:
- Audience binding prevents relay attacks when expectedAudience is provided
- Nonce freshness is enforced by TTL; integrators must track nonces if not using the gate
- Signature length and alphabet validation prevent malformed inputs from causing errors or crashes

```mermaid
flowchart TD
Start([verifySignature]) --> Parse["Parse challenge payload"]
Parse --> MatchDid{"Payload DID matches?"}
MatchDid --> |No| ReturnFalse["Return false"]
MatchDid --> |Yes| AudienceCheck{"Expected audience provided?"}
AudienceCheck --> |Yes| VersionAudience["Check version=2 and audience match"]
AudienceCheck --> |No| ExpiryCheck["Check expiry"]
VersionAudience --> ExpiryCheck
ExpiryCheck --> LengthCheck["Validate base58 signature length"]
LengthCheck --> FetchIdentity["Read identity from chain"]
FetchIdentity --> ValidIdentity{"Registered and has pubkey?"}
ValidIdentity --> |No| ReturnFalse
ValidIdentity --> |Yes| CryptoVerify["Verify Ed25519 signature"]
CryptoVerify --> Result{"Verified?"}
Result --> |Yes| True(["Return true"])
Result --> |No| False(["Return false"])
```

**Diagram sources**
- [verifier.ts:124-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L124-L183)
- [challenge.ts:89-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L89-L149)
- [keys.ts:108-112](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L108-L112)

**Section sources**
- [verifier.ts:15-209](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L15-L209)
- [abis.ts:1-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L38)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)

### Gate-Based Access Control (SigvaraGate)
Responsibilities:
- Issue signed challenges with audience binding
- Enforce replay protection via nonce store
- Validate signatures, agent activity, and reputation thresholds
- Return structured admission results with explicit refusal reasons

Nonce management:
- Default in-memory store suitable for single-process deployments
- Optional atomic consume interface for distributed fleets
- Pruning strategy bounded by issue rate and TTL

Refusal reasons:
- bad_proof: invalid signature or mismatched fields
- replayed: valid signature already spent
- not_active: agent exists but is unbonded, suspended, or slashed
- below_threshold: active and proven but score insufficient

```mermaid
flowchart TD
A([admit]) --> ParseSigned["Parse signed payload for nonce/timestamp"]
ParseSigned --> Verify["Verifier.verifySignature"]
Verify --> Proved{"Proof valid?"}
Proved --> |No| BadProof["Return bad_proof"]
Proved --> |Yes| ComputeExpiry["Compute expiresAt from signed timestamp + TTL"]
ComputeExpiry --> ConsumeNonce["consumeNonce(nonce, expiresAt)"]
ConsumeNonce --> Spent{"Nonce already spent?"}
Spent --> |Yes| Replayed["Return replayed"]
Spent --> |No| IsActive["Verifier.isActive"]
IsActive --> Active{"Active?"}
Active --> |No| NotActive["Return not_active"]
Active --> |Yes| GetScore["Verifier.getTotalScore"]
GetScore --> Threshold{"score >= threshold?"}
Threshold --> |No| Below["Return below_threshold with score"]
Threshold --> |Yes| Admit["Return ok=true with score"]
```

**Diagram sources**
- [gate.ts:177-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L177-L241)
- [verifier.ts:124-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L124-L183)

**Section sources**
- [gate.ts:5-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L5-L108)
- [gate.ts:110-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L110-L241)

### Cryptographic Functions and Encoding
- Base58 encode/decode with strict alphabet validation
- Hex conversion with robust error reporting for invalid characters
- Seed-to-keypair derivation for Ed25519
- Bytes32 <-> public key conversions for on-chain compatibility
- Multibase encoding for DID Documents (Ed25519VerificationKey2020)

Complexity notes:
- Base58 encode/decode operate linearly in input size
- Hex conversion validates and processes each byte once
- All cryptographic operations delegate to tweetnacl

**Section sources**
- [keys.ts:7-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L7-L125)

### DID Utilities
- Parse and format DIDs following the did:sigvara scheme
- Compute DID hash matching on-chain keccak256 packing

**Section sources**
- [did.ts:8-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L8-L28)

### Challenge Protocol
- v2 payloads bind prover DID, audience, nonce, and timestamp
- v1 payloads remain supported for legacy signatures
- Newline-delimited format avoids ambiguity with colon-bearing fields
- Expiry checks treat unparseable payloads as expired

**Section sources**
- [challenge.ts:8-42](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L8-L42)
- [challenge.ts:43-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L87)
- [challenge.ts:89-149](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L89-L149)

### Stake Management
- depositStake automates ERC-20 approval shortfall and deposits stake
- Returns transaction hashes for both approval and deposit when applicable

**Section sources**
- [stake.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L1-L39)
- [abis.ts:19-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L19-L38)

## Dependency Analysis
The SDK exhibits clear separation of concerns:
- index.ts re-exports only the public API
- agent.ts depends on keys, did, and challenge
- verifier.ts depends on abis, did, challenge, keys, and types
- gate.ts depends on verifier and challenge
- stake.ts depends on abis
- challenge.ts depends on keys and types
- did.ts depends on ethers
- keys.ts depends on tweetnacl

```mermaid
graph LR
Index["index.ts"] --> Agent["agent.ts"]
Index --> Verifier["verifier.ts"]
Index --> Gate["gate.ts"]
Index --> Challenge["challenge.ts"]
Index --> Did["did.ts"]
Index --> Keys["keys.ts"]
Index --> Stake["stake.ts"]
Agent --> Keys
Agent --> Did
Agent --> Challenge
Verifier --> Abis["abis.ts"]
Verifier --> Did
Verifier --> Challenge
Verifier --> Keys
Verifier --> Types["types.ts"]
Gate --> Verifier
Gate --> Challenge
Stake --> Abis
```

**Diagram sources**
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L83)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L168)
- [did.ts:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L1-L29)
- [keys.ts:1-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L1-L126)
- [stake.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L1-L40)
- [abis.ts:1-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L38)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)

**Section sources**
- [index.ts:1-39](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L39)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L1-L83)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L1-L265)
- [gate.ts:1-243](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L1-L243)
- [challenge.ts:1-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L1-L168)
- [did.ts:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/did.ts#L1-L29)
- [keys.ts:1-126](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L1-L126)
- [stake.ts:1-40](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/stake.ts#L1-L40)
- [abis.ts:1-38](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/abis.ts#L1-L38)
- [types.ts:1-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts#L1-L77)

## Performance Considerations
- Lazy contract instantiation in SigvaraVerifier reduces repeated ABI parsing overhead
- getTotalScore is used instead of full reputation tuple when only the matured score is needed, avoiding extra contract reads
- MemoryNonceStore prunes entries proportionally to expired items, keeping memory bounded by issue rate and TTL
- Signature length checks before chain reads reduce unnecessary RPC calls
- Challenge parsing treats malformed payloads as expired to fail fast
## Troubleshooting Guide
Common issues and resolutions:
- Invalid base58 signature: ensure signatures are produced by signChallenge and transmitted unchanged; verify character set and length
- Mismatched audience: pass the same audience string to both generateChallenge and verifySignature; omitting it accepts legacy payloads without relay protection
- Expired challenges: ensure clients sign promptly; adjust TTL appropriately for your environment
- Replay attempts: use SigvaraGate or implement a shared nonce store with atomic consume semantics
- Unregistered or inactive agents: confirm registration and stake deposit; check status and minimum stake
- Network connectivity: verify rpcUrl and chainId; handle provider errors gracefully
- Hex seed errors: validate hex strings and length; use SigvaraAgent.generate to avoid manual mistakes

Operational tips:
- For multi-instance deployments, provide a NonceStore backed by Redis or database with atomic insert-if-absent
- Log AdmitReason to distinguish cryptographic failures from policy denials
- Use buildDidDocument to publish verification methods for standard resolvers

**Section sources**
- [verifier.ts:124-183](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L124-L183)
- [gate.ts:5-108](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L5-L108)
- [challenge.ts:43-87](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/challenge.ts#L43-L87)
- [keys.ts:62-80](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/keys.ts#L62-L80)

## Conclusion
Sigvara’s TypeScript SDK provides a secure, modular toolkit for agent identity, cryptographic authentication, reputation evaluation, stake management, and policy-driven access control. By separating agent operations, verification, and access control, it enables clear integration patterns for web applications, backend services, and smart contract interactions while enforcing strong security properties such as audience binding, nonce replay protection, and on-chain consistency.
## Appendices

### Practical Examples and Integration Patterns
- Agent registration and bonding:
  - Generate agent keys and derive DID
  - Register agent with operator signer and agent proof
  - Deposit stake to activate the agent
- Challenge-response authentication:
  - Issuer creates a challenge with audience
  - Agent signs the payload
  - Verifier checks signature, activity, and threshold
- Gate-based admission:
  - Use SigvaraGate to issue challenges and decide admission
  - Handle all four refusal reasons distinctly
- Web application integration:
  - Frontend collects challenge and signature
  - Backend verifies via SigvaraGate or SigvaraVerifier
  - Store nonces securely if bypassing the gate
- Backend service integration:
  - Run SigvaraGate behind load balancers with a shared NonceStore
  - Cache verifier instances per process
- Smart contract interactions:
  - Use registerAgent and depositStake for lifecycle management
  - Reference ABIs and addresses from deployment artifacts

For step-by-step examples, see the SDK README quick start and gate usage sections.

**Section sources**
- [README.md:52-135](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L52-L135)
