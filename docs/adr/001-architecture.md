# ADR 001: Foundational Architecture — Go Modular Monolith, Transactional Admission & CI-Aware Circuit Breaking

- **Status**: Proposed (Phase 1 High-Level Design Baseline)
- **Date**: 2026-12-19
- **Deciders**: BuildGuard Architecture Team

---

## 1. Context and Problem Statement

BuildGuard acts as an external stateful CI/CD admission controller between GitHub and Codemagic to prevent repeated failed builds and runaway pay-as-you-go resource consumption (as exemplified by [Codemagic Discussion #3541](https://github.com/orgs/codemagic-ci-cd/discussions/3541)).

Our architecture must satisfy four strict forces simultaneously:
1. **Coupled Transactional Safety Invariants**: Every incoming Git event must atomically check delivery idempotency, evaluate/lock circuit breaker state (including `HALF_OPEN` single-probe exclusivity), reserve pessimistic build-minute quota, and schedule external dispatch. A race condition or crash-recovery bug directly triggers duplicate paid macOS VMs (\$0.095–\$0.114/min).
2. **External API Constraints (Verified against Codemagic OpenAPI v3.0)**:
   - `POST /api/v3/apps/{app_id}/builds` accepts only `branch` or `tag` (no `commit` SHA).
   - Codemagic has no platform-level outgoing completion webhooks and caps API tokens at **5,000 requests/hour**.
   - `GET /api/v3/builds/{build_id}` can transiently return `404` immediately after `202 Accepted`, and step logs are capped at a 64 KiB tail.
3. **Fail-Closed Cost Mandate**: System faults must never trigger unauthorized or unrecorded billable builds.
4. **Target Operator Simplicity**: Primary adopters (indie developers and small-to-midsize mobile teams) need a low-overhead self-hosted deployment that does not cost more to run than the CI spend it saves.

---

## 2. Key Architectural Decisions

### Decision 1: Modular Monolith in Go Backed by a Single PostgreSQL Store
We will build BuildGuard as a **single statically compiled Go modular monolith** using **PostgreSQL** as the sole persistence, locking, and background work-queue engine (via `SELECT ... FOR UPDATE` and `FOR UPDATE SKIP LOCKED`), with strict internal package boundaries (`webhook`, `routing`, `admission`, `circuit`, `usage`, `outbox`, `monitor`, `fingerprint`, `admin`).

### Decision 2: Fail-Closed Admission + Transactional Outbox with Claim-Tag-Reconcile Dispatch
- Webhook handlers execute only HMAC verification, normalization, and a single fast PostgreSQL transaction (< 50 ms), enqueueing external Codemagic/GitHub HTTP calls into `outbox_jobs`. If PostgreSQL is unreachable, BuildGuard returns `503` and **fails closed** (zero builds triggered).
- To eliminate the dual-write crash hazard around `POST /api/v3/apps/{app_id}/builds`, the outbox worker marks `build_records.lifecycle_state = 'DISPATCH_IN_FLIGHT'` *before* calling Codemagic and attaches `"labels": ["managed-by:buildguard", "bg-intent:<build_record_uuid>"]`. Post-crash recovery reconciles in-flight dispatches by querying `GET /api/v3/teams/{team_id}/builds?label=bg-intent:<uuid>` (or marking personal-account records `DISPATCH_UNCERTAIN` for operator check) rather than blindly retrying `POST`.

### Decision 3: Persistent, Commit-Aware, Dual-Threshold CI Circuit Breaker
Instead of an in-memory timer-only RPC circuit breaker, BuildGuard persists per-`(workflow_route_id, scope_ref_key)` breakers in PostgreSQL with:
- **Dual Trip Conditions**: Trips on either $N$ consecutive identical normalized error fingerprints (fast detection of deterministic bugs) or $M$ consecutive failures of any kind (guaranteed fallback when logs vary or exceed 64 KiB).
- **Dual-Gate `HALF_OPEN` Entry**: Requires **both** exponential cooldown expiry (`now >= cooldown_until`) **and** a new commit SHA (`head_sha != last_failed_commit_sha`), unless explicitly overridden via Admin API.
- **Single-Flight Probe Lock**: `active_probe_build_id` ensures at most one build runs in `HALF_OPEN` while concurrent pushes on that branch are blocked.

### Decision 4: Two-Phase Pessimistic Build-Minute Reservation
Admission checks reserve estimated build minutes (`reserved_minutes`) atomically at admission time and reconcile them against actual runtime (`ceil((finished_at - started_at) / 60s)`, with `0` billable minutes for `timeout` or unstarted builds per verified Codemagic billing rules) upon build completion.

### Decision 5: Authoritative Adaptive Polling with Optional Zero-Trust Callback Hints
An adaptive background poller (`15s → 30s → 60s`, dynamically paced by Codemagic's `ratelimit-remaining` header and tolerant of post-`202` transient `404`s) serves as the authoritative lifecycle driver—ensuring `canceled` and `timeout` builds always resolve even when `publishing.scripts` do not execute. Optional `POST /webhooks/codemagic` callbacks act purely as zero-trust hints that schedule an immediate verification poll.

---

## 3. Alternatives Considered and Rejected

| Alternative | Why It Was Rejected |
| :--- | :--- |
| **Microservices + Kafka/RabbitMQ + Redis** | Splitting Circuit Breaker, Quota Ledger, and Dispatcher across network boundaries breaks single-transaction ACID admission, requiring distributed locks/sagas to prevent TOCTOU double-builds, while imposing prohibitive DevOps overhead for a ~1–50 RPM control plane. |
| **Stateless Serverless Functions (AWS Lambda / Cloud Run + DynamoDB)** | Adaptive polling of 15–60 minute mobile builds fits poorly with ephemeral request-scoped functions (requiring Step Functions/EventBridge cron choreography), and multi-entity atomic lock ordering (breaker + daily counter + monthly counter + outbox) is cleaner and more portable in relational PostgreSQL. |
| **SQLite Instead of PostgreSQL** | SQLite simplifies single-container demos, but coarse writer locking and local-disk affinity prevent safe multi-replica high-availability (`FOR UPDATE SKIP LOCKED`) in production Kubernetes/cloud deployments. |
| **In-Memory Circuit Breakers (`sony/gobreaker`)** | CI failure loops span hours or days (8 days in Discussion `#3541`). Any container deploy or restart would wipe in-memory state and reset budgets/breakers to `CLOSED`, resuming billable failure loops. |
| **Relying Solely on Codemagic `publishing.scripts` Callbacks** | Requires modifying every user's `codemagic.yaml` and **leaves `canceled` and `timeout` builds permanently leaked** (holding quota reservations and `HALF_OPEN` locks forever) because Codemagic does not execute `post-publish` scripts on cancellation or timeout. |

---

## 4. Consequences

### Positive
- **Strong Billing Safety**: Single-DB row-locked admission + Claim-Tag-Reconcile dispatch prevents concurrent push storms or process crashes from overrunning budgets or double-starting builds.
- **Zero Repo Intrusion Required**: Target repositories only omit `triggering:` in `codemagic.yaml` and point GitHub webhooks to BuildGuard—no custom build scripts are required for admission, fingerprinting, or completion tracking.
- **Simple Operations & Easy HA Path**: Deploys as one Go binary + Postgres via Docker Compose, yet scales horizontally to multiple active replicas using PostgreSQL `SKIP LOCKED` leases.

### Negative / Trade-Offs
- **PostgreSQL Availability Coupling**: Because BuildGuard fails closed when PostgreSQL is down, webhook deliveries during DB downtime return `503` and defer builds until DB recovery + webhook redelivery (accepted intentionally over risking unguarded billable builds).
- **Branch-HEAD Race Window**: Because Codemagic's v3 API triggers by `branch`/`tag` rather than commit SHA, rapid pushes without opt-in YAML SHA checkout rely on `cancel_superseded` and post-fetch `data.commit.hash` reconciliation.

---

## 5. Technical Interview Defense Guide

- **"Why a modular monolith instead of microservices?"**  
  Because admission control has **high transactional coupling and modest request volume**. Checking idempotency, locking a `HALF_OPEN` single-probe lease, reserving remaining monthly minutes, and enqueueing an outbox job in one 2 ms PostgreSQL transaction eliminates distributed TOCTOU races that would otherwise spin up duplicate paid macOS VMs.
- **"How do you prevent double-triggering a paid build if your server crashes right after calling Codemagic's POST API?"**  
  We use a **Claim-Tag-Reconcile** pattern: commit `DISPATCH_IN_FLIGHT` before the HTTP call, tag the Codemagic build with a deterministic `bg-intent:<uuid>` label, and reconcile in-flight records against `GET /api/v3/teams/{team_id}/builds?label=...` on startup (failing closed to `DISPATCH_UNCERTAIN` if unresolvable).
- **"Why can't you just use a standard 30-second Hystrix circuit breaker?"**  
  In CI/CD, a single probe costs 15–45 minutes of paid machine time, and compiler errors are deterministic across time. Probing on a timer without checking that a **new commit SHA** arrived (or an operator explicitly forced a probe) just burns money re-compiling broken code.
