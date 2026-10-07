# Oracle Production Deployment

<cite>
**Referenced Files in This Document**
- [docker-compose.oracle.yml](https://github.com/RunTimeAdmin/Sigvara/blob/main/docker-compose.oracle.yml)
- [Dockerfile](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Dockerfile)
- [Caddyfile.oracle.example](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Caddyfile.oracle.example)
- [nginx-checker.conf.example](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/nginx-checker.conf.example)
- [package.json](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json)
- [index.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js)
- [store.js](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js)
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
This document provides production-grade deployment guidance for the Sigvara Oracle service. It covers container orchestration with Docker Compose, reverse proxy configuration using Caddy or Nginx, environment configuration for blockchain RPCs and external integrations, scaling patterns, health checks, monitoring, security hardening, backup and disaster recovery procedures, and performance tuning recommendations. The guidance is grounded in the repository’s Oracle implementation and deployment artifacts.

## Project Structure
The Oracle service is a Node.js application packaged as a container image and orchestrated via Docker Compose. Key deployment-related files include:
- Container build definition
- Compose file defining service, networking, and volumes
- Reverse proxy examples for public exposure (Caddy and Nginx)
- Application entrypoint and HTTP API
- Persistent state storage module

```mermaid
graph TB
subgraph "Host"
Caddy["Caddy"]
Nginx["Nginx"]
end
subgraph "Docker Network sigvara-mesh"
Oracle["Oracle Service<br/>port 3030"]
StateVol["Volume oracle_state<br/>(/data/oracle-state.json)"]
end
Chain["Blockchain RPC"]
ExternalRPC["External RPC / ERC-8004"]
Caddy --> Oracle
Nginx -.-> Oracle
Oracle --> Chain
Oracle --> ExternalRPC
Oracle --> StateVol
```

**Diagram sources**
- [docker-compose.oracle.yml:1-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/docker-compose.oracle.yml#L1-L25)
- [Caddyfile.oracle.example:37-143](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Caddyfile.oracle.example#L37-L143)
- [nginx-checker.conf.example:23-82](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/nginx-checker.conf.example#L23-L82)
- [index.js:40-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L40-L72)

**Section sources**
- [docker-compose.oracle.yml:1-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/docker-compose.oracle.yml#L1-L25)
- [Dockerfile:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Dockerfile#L1-L44)
- [package.json:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L1-L20)

## Core Components
- Oracle service process: Node.js HTTP server exposing read endpoints (/health, /metrics, /score, /evidence, /badge), write endpoints (/attest, /flag, /link, /epoch), and checker-specific endpoints (/divergence).
- Persistent state store: JSON-backed durable store for attestations, flags, links, payment events, cooldowns, divergence records, and scan checkpoints.
- Blockchain integration: Reads/writes to the primary chain and optional external registry feeds.
- Reverse proxies: Caddy example for public read surface; Nginx example for checker operator.

Key responsibilities:
- Orchestrate epoch scoring, payment scanning, and on-chain proposals/finalizations.
- Provide auditable evidence and scores over HTTP.
- Persist non-reproducible state to a mounted volume.
- Expose metrics for Prometheus scraping.

**Section sources**
- [index.js:40-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L40-L72)
- [index.js:1036-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1036-L1118)
- [store.js:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1-L20)
- [store.js:271-299](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L271-L299)

## Architecture Overview
The Oracle runs inside a container bound to host loopback. A reverse proxy exposes only the necessary public paths while keeping administrative endpoints private. State persists to a named volume. The service communicates with one or more blockchain RPCs and optionally an external RPC for ERC-8004 data.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Caddy as "Caddy"
participant Oracle as "Oracle Service"
participant Store as "State Store"
participant Chain as "Blockchain RPC"
participant Ext as "External RPC"
Client->>Caddy : GET /score/ : didHash
Caddy->>Oracle : reverse_proxy : 3030
Oracle->>Chain : getAgentInfo(), getTotalScore()
Oracle->>Ext : externalScoreFor() (optional)
Oracle-->>Caddy : JSON score
Caddy-->>Client : 200 OK
Note over Oracle,Store : Attestations, flags, payments, divergences persisted to /data
```

**Diagram sources**
- [Caddyfile.oracle.example:81-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Caddyfile.oracle.example#L81-L120)
- [index.js:1564-1600](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1564-L1600)
- [store.js:271-299](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L271-L299)

## Detailed Component Analysis

### Docker Compose Orchestration
- Service name and container name are defined for stable DNS resolution within Docker networks.
- The service binds to host loopback only, minimizing exposure.
- Environment variables are loaded from an .env file.
- A named volume persists attestation/flag/payment state across restarts and rebuilds.
- The service joins a shared external network used by other components (for example, CounterAudit).

Operational notes:
- Ensure the external network exists before starting the stack.
- Mount a persistent volume at /data to avoid losing state.
- Keep admin endpoints off the public internet; use loopback access or a secure management plane.

**Section sources**
- [docker-compose.oracle.yml:1-25](https://github.com/RunTimeAdmin/Sigvara/blob/main/docker-compose.oracle.yml#L1-L25)

### Container Image Build
- Base image: Node 20 Alpine.
- Deterministic dependency installation using package-lock.json.
- Source copied wholesale; .dockerignore excludes secrets and local state.
- Build-time static check validates that all local requires resolve, preventing runtime MODULE_NOT_FOUND errors.
- Entrypoint runs index.js.

Best practices:
- Pin base image versions and lockfiles.
- Run the image with minimal privileges and read-only root filesystem where possible.
- Use multi-stage builds if you need to separate build tools from runtime.

**Section sources**
- [Dockerfile:1-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Dockerfile#L1-L44)

### Reverse Proxy Configuration: Caddy
Public read surface:
- Only explicitly listed paths are proxied: /health, /score/*, /evidence/*, /badge/*.
- POST /attest is proxied with CORS headers and no-store cache policy.
- Read endpoints set short Cache-Control to absorb bursts without serving stale data.
- X-Forwarded-For is preserved so per-client rate limiting works behind the proxy.
- Security headers include HSTS, nosniff, referrer policy, and Server header removal.

Important behaviors:
- The oracle listens on 127.0.0.1:3030; Caddy reaches it via Docker service name, not host loopback.
- Administrative endpoints (/flag, /flag/resolve, /link, /epoch) remain loopback-only.
- /metrics is intentionally excluded from the public proxy.

**Section sources**
- [Caddyfile.oracle.example:1-143](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Caddyfile.oracle.example#L1-L143)

### Reverse Proxy Configuration: Nginx (Checker Operator)
Use this when the host already runs Nginx and you need to expose checker endpoints without running another web server.

Exposed endpoints:
- /health: liveness and watcher polling
- /divergence and /divergence/:didHash: disagreement collection
- /evidence/: DID-scoped evidence

Security:
- Write endpoints (/attest, /flag, /link, /epoch) are not exposed publicly.
- Security headers and server_tokens off are applied.

Deployment steps:
- Place the config under sites-available, symlink into sites-enabled, test with nginx -t, reload, and obtain TLS via certbot.

**Section sources**
- [nginx-checker.conf.example:1-91](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/nginx-checker.conf.example#L1-L91)

### Environment Variables and Configuration
Required variables:
- RPC_URL: Primary blockchain RPC endpoint
- ORACLE_PRIVATE_KEY: Oracle wallet private key
- IDENTITY_ADDRESS: Identity contract address
- REPUTATION_ADDRESS: Reputation contract address

Optional variables:
- EPOCH_HOURS: Epoch interval in hours
- HOST/PORT: Bind address and port (default 127.0.0.1:3030)
- FROM_BLOCK: Starting block for scans
- LOG_CHUNK_SIZE: Batch size for log processing
- ORACLE_ADMIN_TOKEN: Admin token for protected endpoints
- ORACLE_TOKEN_<NAME>: Additional named tokens
- FEE_REGISTRY_ADDRESS: Optional fee gating registry
- EXTERNAL_RPC, EXTERNAL_IDENTITY_ADDRESS, EXTERNAL_REPUTATION_ADDRESS: ERC-8004 feed configuration
- ORACLE_MODE=checker: Enable checker mode
- DIVERGENCE_TOLERANCE: Allowed divergence threshold
- PRIMARY_EVIDENCE_URL: URL to primary oracle’s evidence endpoint
- JOBS_MAX_SPAN: Maximum block span for jobs queries
- ATTEST_COOLDOWN_MS: Cooldown between attestations
- FLAG_HALF_LIFE_DAYS: Decay half-life for flags
- ORACLE_STATE_PATH: Path to state file (default /data/oracle-state.json)

Startup validation:
- Missing required variables cause immediate failure.
- Invalid epoch intervals or tolerance values abort startup.
- Checker mode rejects fee gating configuration to prevent double-charging.

**Section sources**
- [index.js:40-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L40-L72)
- [index.js:74-107](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L74-L107)
- [store.js:20-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L20-L44)

### Health Check and Metrics
Health endpoint:
- Returns 200 when the state path is writable, last persistence succeeded, and the last successful epoch is within two epochs’ duration.
- Reports uptime, epoch timing, store writability, last persist status, attest cooldown, current epoch status, commit info, external feed status and chain id, payment scan status, and jobs feed status.

Metrics endpoint:
- Exposes Prometheus-compatible text metrics including request counts, epoch counters, rate-limit hits, and cache statistics.

Operational guidance:
- Monitor timeSinceLastEpochMs against EPOCH_HOURS to detect stalled epochs.
- Alert on storeWritable=false or statePersisted=false.
- Track externalFeed status and externalChainId to detect misconfiguration.

**Section sources**
- [index.js:1053-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L1118)

### Persistent State and Backup Strategy
State contents:
- Attestations, flags, links, attestation cooldowns, payment events, used payment transactions, divergence records, scan checkpoints, and timestamps.

Persistence model:
- Atomic writes via temp file + rename + fsync to avoid partial corruption.
- Periodic pruning of expired flags, payment events, and divergences to bound growth.
- Writability probe integrated into /health.

Backup recommendations:
- Snapshot the named volume or the underlying directory containing oracle-state.json regularly.
- Include both the state file and any related logs in your backup strategy.
- Test restore procedures periodically to ensure recoverability.

Disaster recovery:
- Restore the state file to the same path and restart the service.
- Verify /health indicates statePersisted=true and storeWritable=true.
- Re-run a manual epoch if needed to catch up after recovery.

**Section sources**
- [store.js:1-20](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L1-L20)
- [store.js:271-299](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L271-L299)
- [store.js:436-447](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L436-L447)
- [store.js:490-499](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L490-L499)

### Scaling Considerations and Load Balancing
Horizontal scaling:
- Each Oracle instance maintains its own state and proposes independently. For redundancy, run multiple instances behind a load balancer that routes read traffic and uses a single writer or coordinated writers.
- If multiple writers exist, ensure nonce coordination and avoid duplicate charges; the code guards against double-charging in checker mode but operators must design their deployment carefully.

Load balancing strategies:
- Route reads through Caddy/Nginx with rate limiting and caching headers.
- Use connection pooling and keep-alive to RPC providers.
- Prefer batched RPC calls; the client library batches concurrent calls automatically.

Network considerations:
- Keep admin endpoints loopback-only.
- Use a shared Docker network for inter-service communication rather than host loopback.

**Section sources**
- [Caddyfile.oracle.example:81-120](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Caddyfile.oracle.example#L81-L120)
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L511-L547)

### Security Hardening
- Restrict public paths to read-only endpoints; keep write endpoints behind authentication and loopback.
- Enforce CORS only for trusted origins.
- Set security headers (HSTS, nosniff, referrer policy) and remove server identification.
- Validate and fail fast on missing or malformed configuration at startup.
- Rate limit high-cost endpoints (/score, /evidence, /attest).
- Use least-privilege containers and restrict filesystem writes to the state volume.

**Section sources**
- [Caddyfile.oracle.example:132-143](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/Caddyfile.oracle.example#L132-L143)
- [index.js:1138-1291](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1138-L1291)

### Monitoring and Observability
- Scrape /metrics with Prometheus.
- Alert on:
  - epochsFailed > 0
  - proposeErrors, finalizeErrors
  - rateLimitHits spikes
  - paymentScanCanaryFailures
  - timeSinceLastEpochMs exceeding EPOCH_HOURS * 2
  - storeWritable=false or statePersisted=false
- Integrate with log aggregation for structured logs from Caddy and the Oracle service.

**Section sources**
- [index.js:1114-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1114-L1118)
- [index.js:1053-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L1118)

## Dependency Analysis
The Oracle service depends on:
- Node.js runtime and standard libraries
- dotenv for environment loading
- ethers for blockchain interactions
- Internal modules for chain access, external registries, scoring, merkle proofs, response caching, badge generation, job registry scanning, and metrics

```mermaid
graph LR
Index["index.js"] --> Chain["chain.js"]
Index --> External["external.js"]
Index --> Scoring["scoring.js"]
Index --> Merkle["merkle.js"]
Index --> Payments["payments.js"]
Index --> Store["store.js"]
Index --> Jobs["jobs.js"]
Index --> Metrics["metrics.js"]
Index --> Badge["badge.js"]
Index --> ResponseCache["response-cache.js"]
```

**Diagram sources**
- [index.js:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L21)

**Section sources**
- [index.js:1-21](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1-L21)
- [package.json:10-13](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/package.json#L10-L13)

## Performance Considerations
- Epoch batching: Phase-one reads are chunked to avoid RPC bursts; phase-two writes are sequential due to nonce constraints.
- RPC batching: Concurrent calls issued in the same tick are batched by the client library.
- Evidence caching: Large responses are cached to reduce recomputation cost.
- Payment event pruning: Old events are pruned based on decay curves to bound state size.
- Flag decay: Flags decay faster than payment evidence to reflect their nature.

Tuning guidelines:
- Adjust PHASE_ONE_CHUNK and GUARD_CHUNK based on RPC provider limits and agent count.
- Tune EPOCH_HOURS to balance freshness and RPC costs.
- Configure JOBS_MAX_SPAN to cap job registry scans.
- Monitor RPC throttling and adjust pacing or provider tier accordingly.

**Section sources**
- [index.js:511-547](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L511-L547)
- [index.js:936-943](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L936-L943)
- [store.js:436-447](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L436-L447)
- [store.js:150-162](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L150-L162)

## Troubleshooting Guide
Common issues and resolutions:
- Missing required environment variables: The process exits immediately with an error message.
- Stalled epochs: Check /health timeSinceLastEpochMs and metrics epochsFailed; verify RPC connectivity and fee gating configuration.
- State persistence failures: Inspect storeWritable and statePersistError in /health; ensure the volume is mounted and has sufficient space.
- Rate limiting: High rateLimitHits indicate excessive requests; adjust client behavior or increase limits cautiously.
- Checker divergence: Review /divergence endpoints and compare evidence roots to identify discrepancies.

Recovery steps:
- Restart the service after fixing configuration or permissions.
- Trigger a manual epoch via /epoch if appropriate.
- Restore state from backups if corruption is detected.

**Section sources**
- [index.js:74-107](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L74-L107)
- [index.js:1053-1118](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L1053-L1118)
- [store.js:271-299](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L271-L299)

## Conclusion
Deploying the Oracle service in production requires careful attention to container orchestration, reverse proxy exposure, environment configuration, state persistence, and observability. By following the guidance above—binding to loopback, exposing only safe public paths, enabling robust health checks and metrics, and implementing disciplined backup and recovery—you can operate a resilient, auditable, and scalable Oracle service.

## Appendices

### Example Environment File Keys
- RPC_URL
- ORACLE_PRIVATE_KEY
- IDENTITY_ADDRESS
- REPUTATION_ADDRESS
- EPOCH_HOURS
- HOST
- PORT
- FROM_BLOCK
- LOG_CHUNK_SIZE
- ORACLE_ADMIN_TOKEN
- ORACLE_TOKEN_<NAME>
- FEE_REGISTRY_ADDRESS
- EXTERNAL_RPC
- EXTERNAL_IDENTITY_ADDRESS
- EXTERNAL_REPUTATION_ADDRESS
- ORACLE_MODE
- DIVERGENCE_TOLERANCE
- PRIMARY_EVIDENCE_URL
- JOBS_MAX_SPAN
- ATTEST_COOLDOWN_MS
- FLAG_HALF_LIFE_DAYS
- ORACLE_STATE_PATH

**Section sources**
- [index.js:40-72](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/index.js#L40-L72)
- [store.js:20-44](https://github.com/RunTimeAdmin/Sigvara/blob/main/oracle/store.js#L20-L44)
