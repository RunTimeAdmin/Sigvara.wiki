# Agent Registration Workflow

<cite>
**Referenced Files in This Document**
- [did.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts)
- [agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts)
- [verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts)
- [SigvaraIdentity.sol](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol)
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
This document explains the complete agent registration workflow in Sigvara, from agent initialization to successful on-chain registration. It covers:
- DID generation using `formatDid()` and `computeDidHash()`.
- Signature generation required for registration.
- Smart contract integration through `registerAgent()`.
- Step-by-step examples showing agent creation, DID computation, signature generation, and transaction submission.
- Common failures, gas optimization strategies, and error handling patterns.
- The relationship between agent addresses, DIDs, and on-chain identity records.

The workflow is implemented across TypeScript SDK utilities and a Solidity identity registry. Clients create an agent with an Ed25519 keypair, compute a deterministic DID and its hash, sign a registration digest with the agent’s Ethereum address, and submit a transaction that registers the agent as PendingBond.

## Project Structure
The relevant implementation spans two layers:
- TypeScript SDK layer: DID formatting, agent abstraction, and registration helper.
- On-chain Solidity layer: identity registry, DID derivation, signature verification, and state management.

```mermaid
graph TB
subgraph "TypeScript SDK"
did["did.ts<br/>formatDid(), computeDidHash()"]
agent["agent.ts<br/>SigvaraAgent"]
verifier["verifier.ts<br/>registerAgent()"]
end
subgraph "On-chain Identity Registry"
identity["SigvaraIdentity.sol<br/>registerAgent(), computeDidHash()<br/>registrationDigest(), verifyRegistration()"]
end
did --> agent
agent --> verifier
verifier --> identity
```

**Diagram sources**
- [did.ts:14-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L14-L28)
- [agent.ts:7-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L7-L66)
- [verifier.ts:224-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L224-L264)
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L229-L309)

**Section sources**
- [did.ts:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L1-L29)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L1-L83)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L1-L265)
- [SigvaraIdentity.sol:1-618](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L1-L618)

## Core Components
- DID utilities:
  - `formatDid(agentAddress, chainId)` produces the canonical DID string.
  - `computeDidHash(agentAddress, chainId)` computes the keccak256 hash used as the primary index.
- Agent abstraction:
  - `SigvaraAgent` encapsulates an Ed25519 keypair, agent address, chain ID, and exposes `did`, `didHash`, and `publicKeyBytes32`.
- Registration helper:
  - `registerAgent(signer, agentAddress, ed25519PubKeyBytes32, identityAddress, proof)` submits the on-chain registration transaction and returns `didHash` and `txHash`.
- Identity registry:
  - `registerAgent(agentAddress, ed25519PubKey, signature)` validates the signature, computes `didHash`, stores the identity, and emits `AgentRegistered`.
  - `computeDidHash(agentAddress)` reproduces the same hash on-chain.
  - `registrationDigest(agentAddress, operator, ed25519PubKey)` defines the signed message structure.
  - `verifyRegistration(...)` checks the signature against the agent address.

**Section sources**
- [did.ts:14-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L14-L28)
- [agent.ts:41-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L41-L66)
- [verifier.ts:224-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L224-L264)
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L229-L309)
- [SigvaraIdentity.sol:543-545](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L543-L545)

## Architecture Overview
The registration flow binds three identities together:
- Agent Ethereum address: proves control via EOA or ERC-1271 contract signature.
- Ed25519 public key: stored on-chain for off-chain challenge-response authentication.
- Operator: the caller who controls stake and operational actions.

```mermaid
sequenceDiagram
participant Client as "Client App"
participant AgentObj as "SigvaraAgent"
participant Verifier as "registerAgent()"
participant Contract as "SigvaraIdentity.registerAgent()"
participant Chain as "Blockchain State"
Client->>AgentObj : Create agent (Ed25519 keypair + agentAddress + chainId)
AgentObj-->>Client : did, didHash, publicKeyBytes32
Client->>Verifier : Prepare registration parameters
Verifier->>Contract : registrationDigest(agentAddress, operator, ed25519PubKey)
Verifier->>Verifier : Sign digest with agentSigner
Verifier->>Contract : registerAgent(agentAddress, ed25519PubKey, signature)
Contract->>Contract : verifyRegistration(...)
Contract->>Contract : computeDidHash(agentAddress)
Contract->>Chain : Store AgentIdentity(status=PendingBond)
Contract-->>Verifier : Emit AgentRegistered(didHash)
Verifier-->>Client : { didHash, txHash }
```

**Diagram sources**
- [agent.ts:41-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L41-L66)
- [verifier.ts:224-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L224-L264)
- [SigvaraIdentity.sol:229-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L229-L309)

## Detailed Component Analysis

### DID Generation: formatDid() and computeDidHash()
- `formatDid(agentAddress, chainId)` constructs the DID string `did:sigvara:<chainId>:<agentAddress>`.
- `computeDidHash(agentAddress, chainId)` hashes the same components using keccak256, mirroring the on-chain function.
- On-chain, `computeDidHash(agentAddress)` uses `block.chainid` and the agent address to produce the same hash deterministically.

```mermaid
flowchart TD
Start(["Start"]) --> Input["Inputs: agentAddress, chainId"]
Input --> Format["formatDid(): build 'did:sigvara:<chainId>:<address>'"]
Input --> Hash["computeDidHash(): keccak256('did:sigvara:', chainId, ':', agentAddress)"]
Format --> OutputDid["Output: DID string"]
Hash --> OutputHash["Output: bytes32 didHash"]
OutputDid --> End(["End"])
OutputHash --> End
```

**Diagram sources**
- [did.ts:14-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L14-L28)
- [SigvaraIdentity.sol:543-545](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L543-L545)

**Section sources**
- [did.ts:14-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L14-L28)
- [SigvaraIdentity.sol:543-545](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L543-L545)

### Agent Initialization: SigvaraAgent
- `SigvaraAgent.generate(options)` creates a random Ed25519 seed and wraps it into an agent instance.
- Exposes:
  - `agentAddress`: the Ethereum address controlling the agent.
  - `did`: formatted DID string.
  - `didHash`: deterministic hash of the DID.
  - `publicKeyBytes32`: raw 32-byte Ed25519 public key for on-chain storage.

```mermaid
classDiagram
class SigvaraAgent {
-keyPair
-_agentAddress
-_chainId
-_challengeTtl
+generate(options)
+agentAddress
+did
+didHash
+publicKeyBytes32
+issueChallenge(peerDid, ttlSeconds)
+signChallenge(payload)
}
```

**Diagram sources**
- [agent.ts:7-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L7-L83)

**Section sources**
- [agent.ts:7-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L7-L83)

### Signature Generation for Registration
- The contract exposes `registrationDigest(agentAddress, operator, ed25519PubKey)`, which encodes:
  - Domain separator including the struct name.
  - `block.chainid`.
  - Registry address.
  - `agentAddress`.
  - `operator`.
  - `ed25519PubKey`.
- The client must sign this digest with the agent’s Ethereum private key (EOA or ERC-1271).
- The SDK helper `registerAgent()` retrieves the digest from the contract and signs it using the provided `agentSigner`. If the caller already has a precomputed signature, they can pass it directly.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Verifier as "registerAgent()"
participant Contract as "SigvaraIdentity"
participant Signer as "Agent Signer"
Client->>Verifier : Call registerAgent(signer, agentAddress, ed25519PubKey, identityAddress, proof)
Verifier->>Contract : registrationDigest(agentAddress, operator, ed25519PubKey)
Contract-->>Verifier : Return UNPREFIXED digest
Verifier->>Signer : signMessage(raw digest bytes)
Signer-->>Verifier : Return signature
Verifier->>Contract : registerAgent(agentAddress, ed25519PubKey, signature)
```

**Diagram sources**
- [SigvaraIdentity.sol:229-242](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L229-L242)
- [verifier.ts:224-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L224-L246)

**Section sources**
- [SigvaraIdentity.sol:229-242](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L229-L242)
- [verifier.ts:224-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L224-L246)

### On-chain Registration: registerAgent()
- Validates inputs: non-zero agent address and non-zero public key.
- Verifies the signature using `verifyRegistration()`, which applies EIP-191 prefixing and supports EOA and ERC-1271 contracts.
- Computes `didHash` via `computeDidHash(agentAddress)`.
- Ensures the DID has not been registered before.
- Stores `AgentIdentity` with status `PendingBond`, sets the caller as `operator`, and emits `AgentRegistered`.

```mermaid
flowchart TD
Start(["registerAgent(agentAddress, ed25519PubKey, signature)"]) --> Validate["Validate inputs<br/>non-zero agentAddress and pubKey"]
Validate --> Verify["verifyRegistration(agentAddress, operator, ed25519PubKey, signature)"]
Verify --> Valid{"Signature valid?"}
Valid --> |No| RevertSig["Revert BadRegistrationSignature"]
Valid --> |Yes| Compute["computeDidHash(agentAddress)"]
Compute --> CheckDup{"Already registered?"}
CheckDup --> |Yes| RevertDup["Revert AlreadyRegistered"]
CheckDup --> |No| Store["Store AgentIdentity(status=PendingBond)<br/>set operator=msg.sender"]
Store --> Emit["Emit AgentRegistered(didHash, operator, agentAddress, ed25519PubKey)"]
Emit --> End(["Return didHash"])
```

**Diagram sources**
- [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L284-L309)
- [SigvaraIdentity.sol:247-260](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L247-L260)
- [SigvaraIdentity.sol:543-545](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L543-L545)

**Section sources**
- [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L284-L309)
- [SigvaraIdentity.sol:247-260](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L247-L260)
- [SigvaraIdentity.sol:543-545](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L543-L545)

### Step-by-step Registration Examples
Below are step-by-step flows without embedding code content. Use the referenced files for exact implementations.

1. Agent Creation
   - Generate an Ed25519 keypair and wrap it in `SigvaraAgent`.
   - Provide `agentAddress` and `chainId`.
   - Retrieve `publicKeyBytes32`, `did`, and `didHash`.

   References:
   - [agent.ts:41-66](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L41-L66)
   - [did.ts:14-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L14-L28)

2. DID Computation
   - Compute `did` via `formatDid(agentAddress, chainId)`.
   - Compute `didHash` via `computeDidHash(agentAddress, chainId)`.

   References:
   - [did.ts:14-28](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L14-L28)

3. Signature Generation
   - Obtain `registrationDigest(agentAddress, operator, ed25519PubKey)` from the contract.
   - Sign the returned digest with the agent’s Ethereum private key.
   - Alternatively, provide a precomputed signature if signing externally.

   References:
   - [SigvaraIdentity.sol:229-242](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L229-L242)
   - [verifier.ts:224-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L224-L246)

4. Transaction Submission
   - Call `registerAgent(agentAddress, ed25519PubKey, signature)` from the operator wallet.
   - Wait for the transaction receipt and parse the `AgentRegistered` event to obtain `didHash`.

   References:
   - [verifier.ts:248-264](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L248-L264)
   - [SigvaraIdentity.sol:284-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L284-L309)

### Relationship Between Agent Addresses, DIDs, and On-chain Identity Records
- Agent address forms part of the DID and determines the `didHash`.
- `didHash` is the primary key for storing `AgentIdentity` on-chain.
- `AgentIdentity` includes:
  - `operator`: the controller of stake and operations.
  - `agentAddress`: the claimed agent address.
  - `ed25519PubKey`: the cryptographic key used for off-chain authentication.
  - `status`: starts as `PendingBond`; becomes `Active` after sufficient stake.
  - `registeredAt`: timestamp of registration.

```mermaid
erDiagram
AGENT_ADDRESS {
address value PK
}
DID_HASH {
bytes32 value PK
}
AGENT_IDENTITY {
bytes32 didHash PK
address operator
address agentAddress
bytes32 ed25519PubKey
enum status
uint256 registeredAt
}
AGENT_ADDRESS ||--o{ DID_HASH : "forms"
DID_HASH ||--o{ AGENT_IDENTITY : "indexes"
```

**Diagram sources**
- [SigvaraIdentity.sol:56-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L56-L62)
- [SigvaraIdentity.sol:68-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L68-L77)
- [SigvaraIdentity.sol:298-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L298-L304)

**Section sources**
- [SigvaraIdentity.sol:56-62](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L56-L62)
- [SigvaraIdentity.sol:68-77](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L68-L77)
- [SigvaraIdentity.sol:298-304](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L298-L304)

## Dependency Analysis
The registration process depends on:
- DID utilities for deterministic identity representation.
- Agent abstraction for key management and metadata.
- Verifier helper for digest retrieval, signing, and transaction submission.
- Identity registry for validation, hashing, and state persistence.

```mermaid
graph LR
did["did.ts"] --> agent["agent.ts"]
agent --> verifier["verifier.ts"]
verifier --> identity["SigvaraIdentity.sol"]
```

**Diagram sources**
- [did.ts:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L1-L29)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L1-L83)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L1-L265)
- [SigvaraIdentity.sol:1-618](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L1-L618)

**Section sources**
- [did.ts:1-29](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/did.ts#L1-L29)
- [agent.ts:1-83](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/agent.ts#L1-L83)
- [verifier.ts:1-265](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L1-L265)
- [SigvaraIdentity.sol:1-618](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L1-L618)

## Performance Considerations
- Gas optimization strategies:
  - Precompute signatures off-chain when possible; pass them directly to `registerAgent()` to avoid extra calls.
  - Batch operations where feasible (e.g., multiple registrations in separate transactions but prepared offline).
  - Avoid unnecessary reads by caching `registrationDigest` only when needed; prefer direct signature passing for HSM or Safe scenarios.
- View functions like `computeDidHash` and `registrationDigest` are cheap and help clients validate data before submitting transactions.
- Event parsing occurs post-transaction; ensure efficient log filtering to minimize overhead.
## Troubleshooting Guide
Common registration failures and resolutions:
- Invalid signature:
  - Cause: Wrong digest, wrong signer, or double-prefixing issues.
  - Resolution: Ensure the digest is retrieved from the contract and signed with the agent’s Ethereum private key. Do not pass hex strings to `signMessage`; use raw bytes.
  - References:
    - [SigvaraIdentity.sol:229-242](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L229-L242)
    - [verifier.ts:241-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L241-L246)
- Duplicate registration:
  - Cause: Attempting to register an existing `didHash`.
  - Resolution: Check `getIdentity(didHash)` before registering; reuse existing DID if present.
  - References:
    - [SigvaraIdentity.sol:296](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L296)
- Zero inputs:
  - Cause: Passing zero address or zero public key.
  - Resolution: Validate inputs before calling `registerAgent()`.
  - References:
    - [SigvaraIdentity.sol:288-289](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L288-L289)
- Stake requirements:
  - Cause: Agent remains `PendingBond` until sufficient stake is deposited.
  - Resolution: Deposit stake above `minimumStake` to transition to `Active`.
  - References:
    - [SigvaraIdentity.sol:302](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L302)
    - [SigvaraIdentity.sol:370-373](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L370-L373)

**Section sources**
- [SigvaraIdentity.sol:288-309](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/src/SigvaraIdentity.sol#L288-L309)
- [verifier.ts:241-246](https://github.com/RunTimeAdmin/Sigvara/blob/main/Sigvara-main/packages/sdk/src/verifier.ts#L241-L246)

## Conclusion
The Sigvara agent registration workflow ensures trustless, deterministic identity anchoring by binding an Ethereum address, an Ed25519 public key, and a controlled operator. Clients generate a DID and its hash, sign a contract-defined registration digest with the agent’s Ethereum key, and submit a transaction that stores the identity as `PendingBond`. Subsequent staking transitions the agent to `Active`. Proper signature handling, input validation, and stake management are essential for successful registration and long-term operation.
