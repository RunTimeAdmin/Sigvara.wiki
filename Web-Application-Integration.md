# Web Application Integration

<cite>
**Referenced Files in This Document**   
- [packages/sdk/src/standing.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/standing.ts)
- [packages/sdk/src/x402.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/x402.ts)
- [README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/README.md)
- [packages/sdk/README.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md)
- [docs/quickstart.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md)
- [docs/reputation-model.md](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md)
- [packages/sdk/src/index.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts)
- [packages/sdk/src/agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [packages/sdk/src/verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [packages/sdk/src/gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [packages/sdk/src/types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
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
This document explains how to integrate Sigvara into web applications using the TypeScript SDK. It covers frontend setup, configuration, initialization patterns, real-time reputation update strategies, user experience design for reputation displays and error handling, building reputation-gated interfaces, mobile and responsive considerations, cross-browser compatibility, security best practices, performance optimization, and caching strategies.

The Sigvara protocol provides computed reputation and staked accountability on top of ERC-8004 identity. The TypeScript SDK exposes agent identity, challenge-response authentication, on-chain reads, stake helpers, and a gate that turns reputation checks into actionable decisions.

**Section sources**
- [overview.md:1-18](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L1-L18)
- [packages/sdk/README.md:1-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L1-L11)

## Project Structure
At a high level, the repository contains:
- Protocol documentation and quickstarts
- On-chain contracts and oracle logic
- The TypeScript SDK package with modules for agents, verifiers, gates, DID utilities, and types

For web integration, you primarily consume the SDK package and interact with the on-chain reputation system through RPC calls.

```mermaid
graph TB
subgraph "Web App"
FE["Frontend"]
BE["Backend Service"]
end
subgraph "Sigvara SDK"
IDX["SDK Index"]
AG["Agent"]
VR["Verifier"]
GT["Gate"]
TP["Types"]
end
subgraph "On-Chain"
ID["Identity Contract"]
RP["Reputation Contract"]
ST["Staking Contract"]
end
FE --> BE
BE --> IDX
IDX --> AG
IDX --> VR
IDX --> GT
IDX --> TP
VR --> ID
VR --> RP
VR --> ST
```

**Diagram sources**
- [packages/sdk/src/index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)
- [packages/sdk/src/agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [packages/sdk/src/verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [packages/sdk/src/gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [packages/sdk/src/types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

**Section sources**
- [packages/sdk/src/index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)

## Core Components
- SigvaraAgent: Generates Ed25519 keys, derives DIDs, signs challenges, and issues challenges for peer verification.
- SigvaraVerifier: Reads identity, status, reputation, stake, verifies signatures, and builds DID documents from chain state.
- SigvaraGate: Issues challenges, enforces replay protection via nonces, validates proofs, checks active status, and compares matured scores against thresholds.
- SigvaraTrustCheck: Asks the gate's question about a bare address, with no proof, for deciding whether to pay or hire it (from 1.0.0-alpha.16).
- Types: Shared interfaces for contract addresses, statuses, reputation data, challenges, and DID documents.

These components are exported from the SDK index and designed to be used by both backend services and frontends (with appropriate key management).

**Section sources**
- [packages/sdk/src/agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [packages/sdk/src/verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [packages/sdk/src/gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [packages/sdk/src/types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)
- [packages/sdk/src/index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)

## Architecture Overview
The typical flow for a web application is:
- Frontend requests access or performs an action requiring reputation gating.
- Backend uses SigvaraGate to issue a challenge bound to your service origin.
- Agent signs the challenge payload off-chain.
- Backend verifies the signature, ensures nonce uniqueness, checks agent activity, and compares the matured score to the threshold.
- UI renders gated content based on the decision.

```mermaid
sequenceDiagram
participant FE as "Frontend"
participant BE as "Backend"
participant Gate as "SigvaraGate"
participant Ver as "SigvaraVerifier"
participant Chain as "On-Chain Contracts"
FE->>BE : Request gated resource
BE->>Gate : challenge(agentDid)
Gate-->>BE : Challenge object
BE->>FE : Send challenge.payload
FE->>FE : Agent signs challenge.payload
FE->>BE : Return signature
BE->>Gate : admit(did, challenge, signature)
Gate->>Ver : verifySignature(...)
Ver->>Chain : Read identity + reputation
Chain-->>Ver : Identity, score
Ver-->>Gate : Verification result
Gate-->>BE : AdmitResult {ok, reason, score}
BE-->>FE : Allow or deny with reason
```

**Diagram sources**
- [packages/sdk/src/gate.ts:328-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L328-L444)
- [packages/sdk/src/verifier.ts:338-427](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L338-L427)

## Detailed Component Analysis

### Frontend Setup and Initialization
- Install the SDK and ethers runtime dependency.
- Configure environment variables for RPC URL and chain ID.
- Initialize SigvaraVerifier with RPC URL, contract addresses, and chain ID.
- For agent-side flows, initialize SigvaraAgent with a securely stored private key and agent address.

Recommended steps:
- Use HTTPS-only endpoints.
- Store secrets in secure backends; never expose private keys to the browser.
- Use environment variables or secret managers for RPC URLs and contract addresses.

**Section sources**
- [packages/sdk/README.md:7-11](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L7-L11)
- [docs/quickstart.md:11-32](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L11-L32)
- [packages/sdk/src/verifier.ts:100-112](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L100-L112)
- [packages/sdk/src/agent.ts:15-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts#L15-L25)

### Real-Time Reputation Updates
Reputation updates are proposed by the oracle network and finalized after a challenge window. Consumers read the matured total score from the reputation contract.

Strategies:
- WebSocket or Server-Sent Events: Subscribe to events such as ScoreProposed, ScoreRejected, ReputationUpdated, then invalidate caches and re-render UI.
- Polling: Periodically call getTotalScore or meetsThreshold for active sessions.
- Event-driven cache invalidation: When a new score finalizes, refresh only affected agent profiles.
- The matured score also moves with time alone, so no event announces some changes. Poll for the current number and use events (including `AgentStatusUpdated` for a change of status) to learn when to look again.

Implementation notes:
- Prefer reading the matured total score for threshold decisions.
- Cache results per agent DID with short TTLs during volatile periods (e.g., epoch boundaries).
- Debounce frequent UI updates to avoid layout thrashing.

**Section sources**
- [overview.md:386-425](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/overview.md#L386-L425)
- [docs/reputation-model.md:424-445](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L424-L445)
- [packages/sdk/src/verifier.ts:163-210](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L163-L210)

### User Experience Design Patterns
Displaying reputation:
- Show a badge or meter reflecting the current total score.
- For readers who want the detail behind a number, link to the public explorer: sigvara.xyz/agents lists every agent on Arc testnet with its score and stake and rechecks the evidence behind a score in the browser, and sigvara.xyz/epochs shows each proposal for one agent and what became of it. Agents run by Sigvara's testnet simulation are labelled "Simulated" there and counted apart; their activity is not outside demand. If the page cannot read the simulation's list of addresses, for any reason but a 404 (none published), it says so and labels each agent it cannot place "Outside or simulated" rather than "Outside", and the Slashes page warns that the simulation's agents are not marked ([site/assets/explorer.js:219-223](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L235-L239), [site/assets/agents.js:95-97](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/agents.js#L95-L97), [site/assets/slashes.js:87](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/slashes.js#L89-L89)). sigvara.xyz/status shows whether the oracle operators and the event index are running, and sigvara.xyz/integrate has the one-call check from a service or a contract, and a card on what to do before you pay or hire an agent.
- Indicate maturity: newly bonded agents may have earned points but not yet fully matured. Gate on the spendable score and show the earned score beside it if you want people to see that an agent is rising.
- Provide context: explain why a feature is gated (e.g., “Requires minimum reputation X”).
- Show the facts and the date they were read, and avoid wording that claims more than the data does, such as “Trusted by Sigvara”, “Verified safe”, “Audited”, “Insured” or “Guaranteed”. A score is not an audit, insurance or a guarantee.

Loading states:
- While fetching identity and reputation, show skeleton loaders.
- If RPC fails, display a retryable error with a brief explanation.

Error conditions:
- bad_proof: Ask the user to retry the authentication flow.
- replayed: Prompt for a fresh challenge.
- not_active: Explain that the agent is unbonded (or bonded below the current minimum stake), suspended, or slashed.
- below_bond: Only if you set `minBond`. Explain that the agent holds the protocol's minimum but less than this feature asks for, and that a higher score would not change that.
- stale_score: Only if you set `maxScoreAgeSeconds`. Say the score has not been refreshed recently, and tell your operators, because the oracle may have stopped writing. Set the limit above two of your oracle's proposals apart, or healthy agents will be refused: a day on Arc testnet, three days on a daily epoch.
- below_threshold: Show the current score and required threshold; optionally link to guidance on improving reputation.

**Section sources**
- [packages/sdk/src/gate.ts:35-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L35-L58)
- [packages/sdk/src/gate.ts:362-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L362-L444)

### Building Reputation-Gated Interfaces
Use SigvaraGate to make consistent admission decisions:
- Issue a challenge bound to your service origin.
- Validate the returned signature.
- Enforce nonce uniqueness to prevent replays.
- Check agent activity and the bond held now (alpha.9 checks the stored status only), a larger bond if you set `minBond`, and the score's age if you set `maxScoreAgeSeconds`, and compare the matured score to your threshold.

UI rendering:
- Conditionally render features based on AdmitResult.ok.
- Surface the specific reason when denied to guide users.
- Avoid exposing internal implementation details; translate reasons into user-friendly messages.

```mermaid
flowchart TD
Start(["Start Admission"]) --> Issue["Issue Challenge"]
Issue --> Sign["Agent Signs Payload"]
Sign --> Verify["Verify Signature"]
Verify --> Valid{"Valid?"}
Valid --> |No| BadProof["Return 'bad_proof'"]
Valid --> |Yes| Nonce["Check Nonce Uniqueness"]
Nonce --> Replay{"Replayed?"}
Replay --> |Yes| Replayed["Return 'replayed'"]
Replay --> |No| Active["Check Agent Active and Bonded"]
Active --> IsActive{"Active and bonded?"}
IsActive --> |No| NotActive["Return 'not_active'"]
IsActive --> |Yes| Score["Read Matured Total Score"]
Score --> Bond{"Holds less than minBond? Only if minBond is set"}
Bond --> |Yes| BelowBond["Return 'below_bond' with score"]
Bond --> |No| Fresh{"Too old? Only if maxScoreAgeSeconds is set"}
Fresh --> |Yes| Stale["Return 'stale_score' with score"]
Fresh --> |No| Threshold{"Meets Threshold?"}
Threshold --> |No| Below["Return 'below_threshold' with score"]
Threshold --> |Yes| Allow["Allow Access"]
```

**Diagram sources**
- [packages/sdk/src/gate.ts:328-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L328-L444)

**Section sources**
- [packages/sdk/src/gate.ts:164-300](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L164-L300)
- [packages/sdk/src/gate.ts:328-444](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L328-L444)

### Before Paying or Hiring an Agent
A gate asks a caller to prove who it is. When your backend is about to pay or hire an address, what matters is who the money goes to, so `SigvaraTrustCheck` (from 1.0.0-alpha.16) asks the same question with no proof, by the same rule, and `sigvaraX402Fetch` puts it under an x402 client. If a seller has no standing, the request rejects with `X402SellerRefused`, and nothing is signed. A failed read throws, since it is neither a yes nor a no, so show it as a retryable error and do not pay. See [TypeScript SDK](TypeScript-SDK#before-paying-or-hiring-sigvaratrustcheck).

**Section sources**
- [packages/sdk/README.md:295-364](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L295-L364)
- [packages/sdk/src/standing.ts:107-168](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/standing.ts#L107-L168)
- [packages/sdk/src/x402.ts:113-155](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/x402.ts#L113-L155)

### Mobile Applications and Responsive Design
- Use responsive layouts to adapt badges and meters across screen sizes.
- Minimize heavy computations on-device; delegate cryptographic operations to secure backends where possible.
- Handle intermittent connectivity gracefully: queue actions, retry with exponential backoff, and preserve user intent.
- For mobile wallets or embedded browsers, ensure proper CORS and HTTPS policies.
### Cross-Browser Compatibility
- Ensure Ed25519 libraries and base58 encoding work consistently across browsers.
- Test challenge signing flows in Safari, Chrome, Firefox, and mobile browsers.
- Validate nonce and timestamp handling under different time zones and daylight saving transitions.
### Security Best Practices
- Never store private keys in the browser; use secure backends or hardware-backed signers.
- Require HTTPS for all endpoints and RPC connections.
- Bind challenges to a stable audience (your origin) to prevent relay attacks.
- Have the agent sign with `signChallengeFor(payload, audience)`, passing the origin it connected to. It signs only a challenge addressed to that audience, so the binding protects the agent as well as the server. The agent's `signChallenge`, which signed whatever it was handed, is removed in 1.0.0-alpha.12 (1.0.0-alpha.9 has only `signChallenge`).
- Implement robust nonce storage with atomic consume semantics for distributed deployments, such as `atomicNonceStore` over a Redis `SET NX`, and set `instances: 'multiple'` so the gate refuses to start without it. In production, `profile: 'production'` makes the gate refuse to start until `instances` and `maxScoreAgeSeconds` are set.
- To accept only challenges your gate issued, with no state shared between instances, set `challengeSecret`, at least 32 characters and not one a caller could learn.
- Sanitize inputs and validate signature lengths before decoding to avoid DoS.
- Rate-limit the endpoint that calls `gate.admit`: anyone who can form a well-sized signature for a registered agent makes the gate read that agent's key from chain.
- Limit exposure of contract addresses and RPC endpoints to necessary scopes.
- Check the wallet's chain and account before every send, not only at connect. The site's testnet app (sigvara.xyz/app) reads `eth_chainId` and `eth_accounts` before each transaction and signature, and sends nothing when the wallet is off Arc testnet or on another account. On `chainChanged` or `accountsChanged` it shows where the wallet is now and looks the agent up again. At connect it asks the wallet to add Arc testnet only when the switch fails as an unknown chain (4902), not after a refusal, and then reads the chain again ([site/assets/app.js:208-224](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L215-L231), [site/assets/app.js:286-400](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L293-L407)).
- Act only on the agent on screen. On that page only the newest lookup paints the card, and the agent the buttons send for changes with the card, so a slower, older answer is dropped. Each write button is disabled while its flow runs, so a second click does not start a second approve and deposit ([site/assets/app.js:411-418](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L418-L425), [site/assets/app.js:469-475](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L476-L482), [site/assets/app.js:933-955](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L940-L962)).
- Say what a status lets the bond holder do. On that page a Suspended agent with no slash lock reads as suspended by its operator or left suspended after a slash proposal was dropped, which the chain does not tell apart, and below the minimum stake it says to bond back to the minimum and then reactivate ([site/assets/app.js:618-629](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L625-L636), [site/assets/app.js:646-647](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L653-L654)).
- Check what the wallet sends back. Since 16 November 2026 that page refuses an answer to `eth_sendTransaction` that is not a 32-byte transaction hash, before it logs it or polls for its receipt, as the explorer pages already check hashes ([site/assets/app.js:103-105](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L108-L110), [site/assets/app.js:239-241](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/app.js#L246-L248)).

**Section sources**
- [packages/sdk/README.md:42-59](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/README.md#L42-L59)
- [packages/sdk/src/gate.ts:16-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L16-L58)
- [packages/sdk/src/verifier.ts:338-427](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L338-L427)

### Performance Optimization and Caching
- Cache reputation data per DID with short TTLs; invalidate on events or periodic refresh.
- Prefer getTotalScore over getReputation when only threshold checks are needed to reduce contract reads.
- Batch UI updates and debounce frequent changes.
- Use optimistic UI for non-critical paths while waiting for on-chain confirmation.
- Monitor RPC rate limits and implement retries with jitter.
- Put many contract reads in one request. The site reads through Multicall3 (`0xcA11bde05977b3631167028862bE2a173976CA11` on Arc), at most 500 reads in a call, and asks each read directly if that call fails or a read in it reverts ([site/assets/explorer.js:295-305](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L311-L321), [site/assets/explorer.js:356-366](https://github.com/RunTimeAdmin/Sigvara/blob/main/site/assets/explorer.js#L372-L382)).
- The verifier and the gate abandon a chain read after 30 seconds by default; `timeoutMs` changes that (alpha.9 waits the five minutes ethers allows).

**Section sources**
- [packages/sdk/src/verifier.ts:181-210](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L181-L210)
- [packages/sdk/src/gate.ts:90-125](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L90-L125)

## Dependency Analysis
The SDK exports a cohesive set of modules:
- Agent handles key generation and challenge signing.
- Verifier performs on-chain reads and signature verification.
- Gate orchestrates admission logic with nonce management.
- Types define shared structures.

```mermaid
classDiagram
class SigvaraAgent {
+generate(options)
+issueChallenge(peerDid, ttlSeconds)
+signChallengeFor(payload, audience)
+did
+didHash
+publicKeyBytes32
}
class SigvaraVerifier {
+getIdentity(did)
+isActive(did)
+getReputation(did)
+getTotalScore(did)
+getScoreUpdatedAt(did)
+meetsThreshold(did, threshold)
+verifySignature(did, payload, signature, maxAgeSeconds, expectedAudience)
+buildDidDocument(did)
}
class SigvaraGate {
+challenge(did)
+admit(did, challenge, signature)
-consumeNonce(nonce, expiresAt, nowSeconds)
}
class Types {
<<interface>>
ContractAddresses
AgentStatus
ReputationData
Challenge
ParsedChallenge
VerifierConfig
DidDocument
VerificationMethod
}
SigvaraGate --> SigvaraVerifier : "uses"
SigvaraAgent --> Types : "exports types"
SigvaraVerifier --> Types : "exports types"
```

**Diagram sources**
- [packages/sdk/src/agent.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/agent.ts)
- [packages/sdk/src/verifier.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts)
- [packages/sdk/src/gate.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts)
- [packages/sdk/src/types.ts](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/types.ts)

**Section sources**
- [packages/sdk/src/index.ts:1-74](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/index.ts#L1-L74)

## Performance Considerations
- Prefer matured score checks for consistency with on-chain behavior.
- Reduce redundant reads by caching identity and reputation per session.
- Use event-driven updates to minimize polling overhead.
- Profile RPC latency and adjust TTLs accordingly.
- Avoid heavy client-side cryptography; delegate to secure backends when feasible.
## Troubleshooting Guide
Common issues and resolutions:
- bad_proof: Verify the challenge payload, signature format, and audience binding.
- replayed: Ensure unique nonces and implement atomic consume semantics.
- not_active: Confirm the agent is bonded and active; check staking and slashing status, and that its bond still meets the current minimum stake (alpha.9 does not check the bond).
- below_bond: Compare the agent's stake to the `minBond` you set; an amount queued for withdrawal does not count (only with `minBond`).
- stale_score: Check that the oracle is running and proposing scores, and that the limit is more than two of its proposals apart (only with `maxScoreAgeSeconds`).
- below_threshold: Compare the matured total score to the configured threshold; consider adjusting UI messaging.

Operational tips:
- Log AdmitResult.reason to diagnose failures without exposing sensitive data.
- Monitor nonce store health and prune expired entries regularly.
- Validate signature length and alphabet before decoding to prevent crashes.

**Section sources**
- [packages/sdk/src/gate.ts:35-58](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L35-L58)
- [packages/sdk/src/gate.ts:310-326](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/gate.ts#L310-L326)
- [packages/sdk/src/verifier.ts:391-427](https://github.com/RunTimeAdmin/Sigvara/blob/main/packages/sdk/src/verifier.ts#L391-L427)

## Conclusion
Integrating Sigvara into web applications involves setting up the SDK, initializing verifier and agent instances, issuing and verifying challenges, and gating UI elements based on matured reputation scores. By following the recommended UX patterns, security practices, and performance optimizations, you can build robust, reputation-aware interfaces that scale across devices and browsers while maintaining strong security guarantees.
## Appendices

### Quickstart Reference
- Install the SDK and ethers.
- Set environment variables for operator key, RPC URL, and testnet addresses.
- Generate an Ed25519 keypair, register the agent, deposit stake, and verify registration.
- Use SigvaraVerifier to read identity and reputation.

**Section sources**
- [docs/quickstart.md:11-132](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/quickstart.md#L11-L131)

### Reputation Model Summary
- Six factors contribute to the total score, including fee activity, success rate, tenure, external trust, community flags, and propagation.
- Only bonded agents are scored; maturity controls spendability.
- Slashing resets reputation and terminates the agent’s lifecycle.

**Section sources**
- [docs/reputation-model.md:7-17](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L7-L17)
- [docs/reputation-model.md:287-329](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L287-L329)
- [docs/reputation-model.md:378-389](https://github.com/RunTimeAdmin/Sigvara/blob/main/docs/reputation-model.md#L378-L389)
