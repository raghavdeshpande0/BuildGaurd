# BuildGuard — High-Level System Design

> **Epistemic Classification Legend**
> - **[VERIFIED FACT]**: Confirmed directly against public official documentation (`https://codemagic.io/api/v3/schema/openapi.json`, Codemagic Docs, GitHub Webhook/REST Docs).
> - **[REQUIRES INTEGRATION VERIFICATION]**: Runtime edge case requiring controlled sandbox validation (designed with safe conservative fallbacks).
> - **[ASSUMPTION]**: Operational configuration maintained by the repository/account owner.
> - **[PROPOSED FEATURE]**: Capability designed and implemented within BuildGuard.

Cross-references:
- Concise requirements & guarantee boundaries: [`requirements.md`](./requirements.md)
- Minimal stack & SQLite locking architecture: [`tech-stack.md`](./tech-stack.md) and [`adr/002-sqlite-single-instance-persistence.md`](./adr/002-sqlite-single-instance-persistence.md)
- Verified external wire contracts: [`api-contracts.md`](./api-contracts.md)

---

## 1. End-to-End System Architecture (Go Modular Monolith)

BuildGuard runs as a **single statically compiled Go modular monolith** (`CGO_ENABLED=0`) backed by **embedded SQLite 3 in WAL mode**, supporting both zero-cost local mock simulation (default) and real GitHub/Codemagic REST API v3 integration behind clean interfaces.

### 1.1 System Context Diagram (MVP Scope)

```mermaid
flowchart LR
    Src["GitHub Repository\n(or Local Signed Webhook Simulator)"] -- "1. Push Webhook\nPOST /webhooks/github/{slug}\nHMAC-SHA256 + X-GitHub-Delivery" --> BG["BuildGuard\n(Go Modular Monolith :8080)"]
    BG <--> DB[("Embedded SQLite 3 (WAL)\nSingle-Writer BEGIN IMMEDIATE")]
    BG -- "2. BuildProvider Interface\n(Mock Default | Codemagic v3 Opt-In)" --> Prov["MockBuildProvider (Local)\nor Codemagic REST API v3"]
    BG -- "3. StatusReporter Interface\n(Monotonic status_seq)" --> Stat["Local Status Recorder\nor GitHub Statuses API"]
    Op["Operator / Reviewer"] -- "Internal Admin API (:9090)\nHashed RBAC Bearer Token" --> BG
    Metrics["Optional Scraper / CLI"] -- "GET /metrics, /healthz, /readyz (:9090)" --> BG
```

### 1.2 Internal Modular Architecture

```mermaid
flowchart TD
    subgraph PublicPlane["Public Ingress Listener (:8080)"]
        WH["GitHub Push Webhook Handler\n(Dual-Secret HMAC + Repo Binding)"]
    end

    subgraph InternalPlane["Internal Admin & Telemetry Listener (:9090)"]
        ADM["Admin Control API\n(Viewer / Operator RBAC)"]
        OBS["Health & Stdlib Metrics\n(/healthz, /readyz, /metrics)"]
    end

    subgraph Domain["Core Domain Modules (Pure Go Interfaces)"]
        NORM["Push Normalizer &\nStale-Commit Filter"]
        SF["Single-Flight Coordinator &\nPending-Event Coalescer"]
        ADMIT["Admission Policy Engine\n(Enforcing | Shadow | Observe)"]
        CB["Persistent Circuit Breaker"]
        USAGE["Usage & Reservation Ledger\n(Compute vs Est. Billable)"]
        FP["Ephemeral Failure Fingerprinter\n& Secret Scrubber"]
    end

    subgraph Workers["Background Workers (In-Process Goroutines)"]
        OUTBOX["Leased Dispatch Worker\n(Zero Blind Trigger Retry)"]
        MON["Adaptive Build Monitor &\nCommit-Drift Reconciler"]
        RET["Excerpt TTL & Retention Sweeper"]
    end

    subgraph Ports["Pluggable External Adapters"]
        BP["BuildProvider\n(MockBuildProvider | CodemagicHTTPProvider)"]
        SR["StatusReporter\n(LocalStatusRecorder | GitHubStatusClient)"]
    end

    STORE["internal/store.Repository\n(SQLite WAL Adapter; Postgres-Ready Seam)"]

    WH --> NORM --> SF --> ADMIT
    ADMIT --> CB
    ADMIT --> USAGE
    ADMIT --> STORE
    ADM --> SF
    ADM --> CB
    ADM --> USAGE
    ADM --> STORE

    OUTBOX --> STORE
    OUTBOX --> BP
    OUTBOX --> SR

    MON --> STORE
    MON --> BP
    MON --> FP
    FP --> CB
    MON --> USAGE
    MON --> SF
    RET --> STORE
```

---

## 2. Single-Flight Admission, Coalescing & Pre-Dispatch Re-evaluation

### 2.1 Why Single-Flight Serialization Is Mandatory
Because Codemagic's `POST /api/v3/apps/{app_id}/builds` builds the mutable `HEAD` of `branch` (with no `commit` SHA parameter **[VERIFIED FACT]**), allowing concurrent builds on the same `(workflow_key, ref_key)` would cause duplicate VMs to build identical code while letting a burst of $K$ pushes pass admission while `CLOSED` before the first failure is observed.

Enforcing **default single-flight execution per `(workflow_key, ref_key)`** guarantees sequential evaluation of `max_identical_failures` ($N$) and `max_consecutive_failures` ($M$) on each branch.

### 2.2 Pending-Event Coalescing & Pre-Dispatch Re-evaluation Lifecycle
1. **No Active Build**: An eligible push executes a single `BEGIN IMMEDIATE` transaction checking freeze state, circuit breaker state, and remaining budget against a conservative `max_reservation_minutes` hold. If admitted, it enters `DISPATCH_PENDING` and enqueues `TRIGGER_BUILD` + `GITHUB_STATUS(pending, seq)`.
2. **Active Build Present (`DISPATCH_PENDING`, `DISPATCH_IN_FLIGHT`, `RUNNING`, or `DISPATCH_UNCERTAIN`)**:
   - Arriving pushes on that `(workflow_key, ref_key)` **reserve zero additional budget and enqueue zero `TRIGGER_BUILD` jobs**.
   - Instead, BuildGuard updates the single **`COALESCED_PENDING`** slot for `(workflow_key, ref_key)` to hold only the newest commit (marking any displaced pending commit `SUPERSEDED`).
3. **Mandatory Pre-Dispatch Policy Re-evaluation**:
   - When the active build transitions to `TERMINAL` (after updating circuit-breaker state and finalizing usage!), BuildGuard inspects any waiting `COALESCED_PENDING` candidate.
   - Inside a fresh `BEGIN IMMEDIATE` transaction (and after verifying the just-completed build's `actual_commit_sha` did not already build that SHA), BuildGuard **re-evaluates all admission policies from scratch**. If the preceding build just tripped the circuit breaker to `OPEN` or exhausted the budget, the coalesced candidate transitions directly to `BLOCKED` with **zero `StartBuild` calls**.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer / Simulator
    participant BG as BuildGuard
    participant DB as SQLite (WAL)
    participant Prov as BuildProvider (Mock / Codemagic)
    participant Stat as StatusReporter

    Dev->>BG: POST /webhooks/github/demo (SHA_1, Delivery_1)
    BG->>DB: BEGIN IMMEDIATE: Deduplicate & check stale ref\nBreaker=CLOSED -> Reserve 60m (max_duration)\nInsert Build_1(DISPATCH_PENDING) + Jobs(TRIGGER, STATUS seq=1)
    BG-->>Dev: 202 Accepted

    BG->>Stat: ReportCommitStatus(SHA_1, pending, seq=1)
    BG->>DB: Lease TRIGGER job -> Commit Build_1 DISPATCH_IN_FLIGHT
    BG->>Prov: StartBuild(workflow_id, branch, labels=["managed-by:buildguard","bg:id1"])
    Prov-->>BG: 202 Accepted (provider_build_id="cm_101")
    BG->>DB: Commit Build_1 RUNNING (provider_build_id="cm_101")

    Dev->>BG: Rapid pushes SHA_2 then SHA_3 while Build_1 RUNNING
    BG->>DB: Upsert COALESCED_PENDING -> SHA_2 marked SUPERSEDED, SHA_3 retained

    BG->>Prov: Adaptive Poll GetBuild("cm_101") -> status="failed", commit="SHA_1"
    BG->>Prov: GetFailedActions & GetActionLog(max_bytes=65536)
    BG->>DB: BEGIN IMMEDIATE (Idempotent Finalize Build_1):\n3rd identical fingerprint -> Breaker=OPEN\nRelease 60m hold; record 5m est_billable & 280s compute\nRe-evaluate coalesced SHA_3 -> Breaker OPEN -> Mark SHA_3 BLOCKED!\nEnqueue STATUS(SHA_1=failure, seq=2) & STATUS(SHA_3=failure, seq=1)
    BG->>Stat: ReportCommitStatus(SHA_1, failure)
    BG->>Stat: ReportCommitStatus(SHA_3, failure: Blocked by OPEN circuit breaker)
```

---

## 3. Branch-HEAD Semantics, Stale Webhooks & Ordered Statuses

1. **Stale & Out-of-Order Push Rejection**: Each `(workflow_key, ref_key)` tracks `latest_seen_commit_sha` and `latest_seen_commit_at` (stored on `circuit_breakers`). Non-forced pushes (`forced == false`) referencing an already-processed SHA or an out-of-order older commit timestamp are recorded as `IGNORED_STALE`. Force-pushes (`forced == true`) update the tracked head unconditionally. *(Optional live `GET /repos/{owner}/{repo}/commits/heads/{branch}` verification is supported when a PAT with `Contents: Read-only` is provided.)*
2. **Expected-vs-Actual Commit SHA Reconciliation**:
   - If `Build.commit.hash` (`actual_commit_sha`) is `null` on early pre-fetch termination, BuildGuard attributes status to `expected_commit_sha`.
   - If `actual_commit_sha != expected_commit_sha` (branch `HEAD` moved before `fetching`), BuildGuard sets `commit_drift = 1`, attributes terminal outcomes and `last_failed_commit_sha` to `actual_commit_sha`, clears `expected_commit_sha` out of `pending` (configurable `error` or `success`, given GitHub Commit Statuses API's 4-state enum **[VERIFIED FACT]**), and marks any matching `COALESCED_PENDING` candidate `ABSORBED_BY_DRIFT`.
3. **Monotonic Status Ordering (`status_seq`)**: Every `GITHUB_STATUS` job for `target_key = repo:sha:context` receives an incrementing integer `status_seq` (`MAX(status_seq) + 1`). Before sending a status update, the worker verifies no higher `status_seq` exists for that `target_key`, preventing delayed `pending` retries from overwriting final states.

---

## 4. Persistent Circuit Breaker & 6-Way Outcome Classification

```mermaid
stateDiagram-v2
    [*] --> CLOSED

    CLOSED --> CLOSED: finished (reset all counters)\nOR canceled / skipped (neutral)
    CLOSED --> OPEN: application-failed / timed_out:\nidentical_failures >= N OR consecutive_failures >= M
    CLOSED --> OPEN: infrastructure-failed:\ninfra_failures >= K_infra (short infra cooldown)

    OPEN --> OPEN: Push while now < cooldown_until\nOR commit_sha == last_failed_commit_sha -> BLOCK
    OPEN --> HALF_OPEN: now >= cooldown_until AND new commit SHA\n(or Operator Force-Probe) -> Single-Flight Probe

    HALF_OPEN --> CLOSED: Probe finished\n(reset counters & backoff_level = 0)
    HALF_OPEN --> OPEN: Probe application-failed / timed_out\n(backoff_level++, exponential cooldown)
    HALF_OPEN --> OPEN: Probe canceled / skipped / infra-failed\n(return to OPEN without escalating app backoff)
```

| Outcome Class | Detection Criteria | Circuit Breaker Effect | `HALF_OPEN` Probe Rule | Compute Seconds | Est. Billable Minutes | Commit Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`finished`** | `status == "finished"` | Reset all failure counters & `backoff_level = 0` → `CLOSED`. | Succeeds → `CLOSED`. | `finished_at - started_at` | `ceil(compute_sec / 60)` | `success` |
| **`canceled`** | `status == "canceled"` | **Neutral**: counters & state unchanged. | Returns to `OPEN`, `backoff_level` unchanged, `cooldown_until = now`. | `max(0, finished_at - started_at)` | `0` if `started_at == null`; else `ceil(compute_sec / 60)` | `error` |
| **`skipped`** | `status == "skipped"` | **Neutral**: never resets counters (broken steps did not run). | Returns to `OPEN` without escalating `backoff_level` (cannot prove fix). | `max(0, finished_at - started_at)` | `0` if `started_at == null`; else `ceil(compute_sec / 60)` | `success` *(configurable)* |
| **`timed_out`** | `status == "timeout"` | Increments failure counters when `count_timeout_as_failure = true` (default) to protect concurrency slots. | Fails probe (`backoff_level++`) when `count_timeout_as_failure = true`. | `max(0, finished_at - started_at)` | **`0`** (**[VERIFIED FACT]**: timeouts unbilled) | `failure` |
| **`infrastructure-failed`** | `status == "failed"` in platform `preparing` step before user code or verified service error *(defaults to `application-failed` if ambiguous)*. | Increments separate `infra_failures` (trips short pause at $K_{\text{infra}}$, default `3`); leaves app fingerprint & `last_failed_commit_sha` untouched. | Returns to `OPEN` with short retry cooldown; does not escalate app `backoff_level`. | `max(0, finished_at - started_at)` | `0` *only* on verified service error; else `ceil(compute_sec / 60)` | `error` |
| **`application-failed`** | `status == "failed"` in any build/test/signing/fetch/script step (safe default). | Ephemeral 64 KiB log fingerprint computed; increments `consecutive_failures` & `identical_failures`; trips `OPEN` at $\ge N$ or $\ge M$. | Fails probe → `OPEN`, `backoff_level++`, $\text{cooldown} = \min(\text{base} \cdot 2^{\text{level}}, \text{max})$. | `max(0, finished_at - started_at)` | `ceil(compute_sec / 60)` | `failure` |

---

## 5. Conservative Usage Reservations, Lease-Safe Outbox & Crash Recovery

### 5.1 Conservative Reservations vs. Compute & Estimated Billable Usage
- **No Invoice Guarantee**: Usage policies act as operational guardrails based on conservative estimates, not Stripe invoice caps.
- **Reservation Gate**: Active/uncertain builds hold `max_reservation_minutes` ($\ge$ workflow `max_build_duration`, default 60m) on UTC `DAILY` (`YYYY-MM-DD`) and `MONTHLY` (`YYYY-MM`) rows. Admission requires `est_billable_minutes + reserved_minutes + max_reservation_minutes <= cap`.
- **Anchor-Period Rollover Safety**: Each `builds` row snapshots `daily_period_key` and `monthly_period_key` at reservation time; finalization always releases `reserved_minutes` from those anchored period keys so cross-midnight/month completions never drive new periods negative.
- **Integer Cost Precision**: Estimated costs store hundredths of a US cent (`est_cost_cents_x100`, e.g., \$0.095/min = `950`) to prevent floating-point rounding drift.

### 5.2 Leased Outbox, `DISPATCH_UNCERTAIN` & Idempotent Finalization
- **Leased Dispatch**: `dispatch_jobs` rows use `status = 'LEASED'` and `leased_until`. Idempotent `GITHUB_STATUS` jobs safely re-lease on expiry.
- **Zero Blind Retries on `TRIGGER_BUILD`**: Before calling `BuildProvider.StartBuild`, the worker commits `builds.lifecycle_state = 'DISPATCH_IN_FLIGHT'`. If `StartBuild` times out, returns `5xx`, or its lease expires across a process crash, the build transitions to **`DISPATCH_UNCERTAIN`** (`dispatch_jobs.status = 'AMBIGUOUS_HALTED'`), **retaining both the single-flight lock and the `max_reservation_minutes` budget hold** until reconciled (via Team `?label=bg:<id>` lookup if `team_id` is configured) or resolved by an operator (`POST /api/v1/builds/{id}/resolve`).
- **Idempotent Terminal Finalization**: Finalization updates `builds`, `circuit_breakers`, and `usage_counters` inside one `BEGIN IMMEDIATE` transaction guarded by `UPDATE builds SET lifecycle_state = 'TERMINAL', finalized = 1 WHERE id = ? AND finalized = 0` (`RowsAffected == 1`), making duplicate counter mutations impossible.

---

## 6. Minimal 6-Table SQLite Schema & Invariants

Static project, workflow, and policy definitions load from declarative JSON config, keeping persistent SQLite state limited to **6 operational tables** (+ `schema_migrations`):

```mermaid
erDiagram
    WEBHOOK_DELIVERIES ||--o{ BUILDS : "initiates"
    CIRCUIT_BREAKERS ||--o{ BUILDS : "gates (workflow_key, ref_key)"
    USAGE_COUNTERS ||--o{ BUILDS : "reserves & finalizes UTC periods"
    BUILDS ||--o{ DISPATCH_JOBS : "schedules side effects"
    BUILDS ||--o{ AUDIT_EVENTS : "audits"

    WEBHOOK_DELIVERIES {
        text delivery_id PK
        text project_key
        text ref_key
        text commit_sha
        text outcome
        text received_at
    }

    CIRCUIT_BREAKERS {
        text workflow_key PK
        text ref_key PK
        text state
        integer consecutive_failures
        integer identical_failures
        integer infra_failures
        text last_error_fingerprint
        text last_failed_commit_sha
        text latest_seen_commit_sha
        text latest_seen_commit_at
        integer backoff_level
        text cooldown_until
        integer frozen
    }

    BUILDS {
        text id PK
        text project_key
        text workflow_key
        text ref_key
        text delivery_id FK
        text expected_commit_sha
        text actual_commit_sha
        integer commit_drift
        text enforcement_mode
        text admission_decision
        text lifecycle_state
        text provider_build_id
        text outcome_class
        text daily_period_key
        text monthly_period_key
        integer reserved_minutes
        integer compute_seconds
        integer est_billable_minutes
        integer est_cost_cents_x100
        integer finalized
        text error_fingerprint
        text redacted_excerpt
        text excerpt_expires_at
        text started_at
        text finished_at
        text next_poll_at
    }

    USAGE_COUNTERS {
        text project_key PK
        text period_type PK
        text period_key PK
        integer reserved_minutes
        integer compute_seconds
        integer est_billable_minutes
        integer est_cost_cents_x100
    }

    DISPATCH_JOBS {
        text id PK
        text idempotency_key UK
        text build_id FK
        text job_type
        text target_key
        integer status_seq
        text payload_json
        text status
        text lease_owner
        text leased_until
        integer attempts
        text run_after
    }

    AUDIT_EVENTS {
        integer id PK
        text project_key
        text workflow_key
        text ref_key
        text build_id
        text category
        text actor
        text reason
        text details_json
        text created_at
    }
```

### Schema Uniqueness & Retention Invariants
- **Single-Flight Partial Unique Index**: `CREATE UNIQUE INDEX idx_builds_single_flight ON builds(workflow_key, ref_key) WHERE lifecycle_state IN ('DISPATCH_PENDING','DISPATCH_IN_FLIGHT','RUNNING','DISPATCH_UNCERTAIN');`
- **Coalesced Slot Partial Unique Index**: `CREATE UNIQUE INDEX idx_builds_coalesced ON builds(workflow_key, ref_key) WHERE lifecycle_state = 'COALESCED_PENDING';`
- **Provider Build Unique Index**: `CREATE UNIQUE INDEX idx_builds_provider_id ON builds(provider_build_id) WHERE provider_build_id IS NOT NULL;`
- **Locking**: Single-writer `*sql.DB` (`MaxOpenConns=1`) + `BEGIN IMMEDIATE` eliminates multi-row lock-ordering deadlocks completely ([`tech-stack.md`](./tech-stack.md)).
- **Retention**: `redacted_excerpt` scrubbed to `NULL` after **14 days** (or disabled via `store_error_excerpts = false`); `webhook_deliveries` and completed `dispatch_jobs` pruned after **30 days**; `builds` retained **180 days**; `audit_events` retained **365 days**.

---

## 7. Dry-Run Modes, Outage Recovery, Security & Observability

1. **Dry-Run Modes**:
   - `observe_only`: Pre-cutover passive evaluation; writes local audit logs and metrics with **zero** `StartBuild` or GitHub status calls.
   - `shadow_dispatch`: Post-cutover policy tuning; records `would_have_blocked = true` on circuit/budget violations and dispatches anyway while **still enforcing single-flight, coalescing, `DISPATCH_UNCERTAIN` halts, and operator freeze**.
2. **Webhook Failure Recovery**: If BuildGuard returns `503` (fail-closed) during maintenance, operators recover via idempotent GitHub webhook redelivery (`X-GitHub-Delivery` + stale-commit guard) or Admin `POST /api/v1/workflows/{workflow_key}/trigger`.
3. **Security Hardening**: Separate `:8080` public ingress and `127.0.0.1:9090` internal Admin/Metrics servers; constant-time SHA-256-hashed RBAC tokens (`viewer` vs. `operator` requiring audited `reason`); dual-secret webhook rotation; route-to-`repository.full_name` verification; no-redirect outbound clients; ephemeral in-memory 64 KiB log normalization with credential regex scrubbing.
4. **Observability**: `log/slog` structured logs, queryable `audit_events`, `/healthz`, `/readyz` (SQLite ping), and zero-dependency plain-text `/metrics` exposition (`admissions_total`, `circuit_state`, `dispatch_uncertain_builds`, `reserved_minutes`, `estimated_billable_minutes_total`, `compute_utilization_seconds_total`).
