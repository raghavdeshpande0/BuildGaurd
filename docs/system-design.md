# BuildGuard — High-Level System Design

> **Epistemic Tagging Convention**
> - **[VERIFIED FACT]**: Directly verified from official Codemagic/GitHub documentation or Codemagic OpenAPI v3.0.
> - **[ASSUMPTION]**: Operational premise required by the deployment environment.
> - **[PROPOSED FEATURE]**: BuildGuard architectural mechanism.

---

## 1. Requirements Specification

### 1.1 Functional Requirements
- **FR-01 (Authenticated Webhook Ingestion)**: Ingest GitHub `push` and `pull_request` (`opened`, `synchronize`, `reopened`) webhooks, verify `X-Hub-Signature-256` (HMAC-SHA256), deduplicate via `X-GitHub-Delivery`, and filter non-buildable events (branch deletions, `[skip ci]` commits, untrusted fork PRs).
- **FR-02 (Workflow Routing)**: Match normalized Git events against configurable `(repository, event_type, branch_or_tag_glob)` routes targeting Codemagic `(app_id, workflow_id)` pairs.
- **FR-03 (Persistent Circuit Breaker Admission)**: Gate each `(workflow_route_id, ref_key)` using a persistent circuit breaker (`CLOSED`, `OPEN`, `HALF_OPEN`) with dual trip thresholds: *identical normalized error fingerprint count ($N$)* and *consecutive failure count ($M$)*.
- **FR-04 (Controlled `HALF_OPEN` Recovery)**: Transition `OPEN` → `HALF_OPEN` only when `now >= cooldown_until` (exponential backoff) **and** a new commit SHA arrives (or an operator explicitly probes), admitting strictly **one** probe build via a database lock.
- **FR-05 (Pessimistic Usage & Budget Admission)**: Enforce daily (`YYYY-MM-DD`) and monthly (`YYYY-MM`, resetting on the 1st UTC **[VERIFIED FACT]**) build-minute and estimated-USD policies—including soft alert thresholds and branch-tier cutoffs (e.g., 85% cap for feature branches, 100% for `main`/tags)—using pessimistic reservations for active builds.
- **FR-06 (Crash-Safe Build Dispatch & Superseding)**: Trigger admitted builds asynchronously via `POST /api/v3/apps/{app_id}/builds` with correlation labels (`managed-by:buildguard`, `bg-intent:<uuid>`) and `BUILDGUARD_EXPECTED_SHA`; optionally cancel superseded builds on the same branch via `POST /api/v3/builds/{build_id}/cancel`.
- **FR-07 (Adaptive Build Monitoring & Commit Reconciliation)**: Poll `GET /api/v3/builds/{build_id}` until terminal status (`finished`, `failed`, `canceled`, `timeout`, `skipped`), tolerating post-`202` transient `404`s **[VERIFIED FACT]** and reconciling `data.commit.hash`.
- **FR-08 (Automated Failure Fingerprinting)**: For `failed` builds, query `GET /api/v3/builds/{id}/actions?status=failed` and `GET /api/v3/builds/{id}/actions/{action_id}/log?max_bytes=65536`, normalize volatile tokens, compute a SHA-256 fingerprint, and update breaker state.
- **FR-09 (Usage Reconciliation)**: Finalize build usage from `finished_at - started_at` (`0` billable minutes when `started_at == null` or `status == "timeout"` **[VERIFIED FACT]**) and release the pessimistic reservation.
- **FR-10 (GitHub Status & Alert Publishing)**: Report `pending`, `success`, `failure`, or `error` statuses to GitHub Commit Statuses API and emit Slack/webhook notifications on breaker transitions, budget warnings, and drift alerts.
- **FR-11 (Bypass & Manual Build Drift Detection)**: Periodically reconcile `GET /api/v3/teams/{team_id}/builds` (or `GET /api/v3/user/apps` `last_build_id`) to account for manual UI builds and flag unlabeled automatic bypass builds.
- **FR-12 (Operator Control Plane)**: Provide authenticated Admin REST endpoints for policy CRUD, circuit inspection, manual `probe`/`reset`/`open` overrides, project freeze, and audit log queries.

### 1.2 Non-Functional Requirements
- **NFR-01 (Webhook Response Latency)**: `< 200 ms` p99 webhook acknowledgment (well inside GitHub's 10s timeout) by persisting work to a transactional outbox rather than blocking on Codemagic HTTP calls.
- **NFR-02 (Fail-Closed Cost Safety)**: Never dispatch an unrecorded or potentially duplicate Codemagic build during PostgreSQL outages or uncertain post-crash recovery states.
- **NFR-03 (ACID Durability)**: Zero in-memory-only circuit, quota, or poller state; full recovery across restarts.
- **NFR-04 (Rate-Limit Compliance)**: Operate well within Codemagic's **5,000 requests/hour** rate limit **[VERIFIED FACT]** using adaptive backoff and `ratelimit-remaining` header inspection.
- **NFR-05 (Lightweight Self-Hosting)**: Single static Go binary + PostgreSQL deployable via Docker Compose with `< 128 MiB` steady-state RAM.
- **NFR-06 (Security & Untrusted Log Hygiene)**: Constant-time HMAC verification, least-privilege tokens, isolated Admin listener, and strict sanitization/redaction of untrusted build logs.

---

## 2. End-to-End Architecture (Modular Monolith)

### 2.1 System Context Diagram

```mermaid
flowchart LR
    Dev["Developer (git push / PR)"] --> GH["GitHub Repository"]
    GH -- "1. Webhook (push / pull_request)\nHMAC-SHA256 + X-GitHub-Delivery" --> BG["BuildGuard\n(Go Modular Monolith)"]
    BG -- "2. Commit Statuses API\n(pending / failure / success)" --> GH
    BG -- "3. POST /api/v3/apps/{id}/builds\n& POST /api/v3/builds/{id}/cancel" --> CM["Codemagic REST API v3"]
    BG -- "4. Adaptive Poll:\nGET /builds/{id}, /actions, /log" --> CM
    CM -. "5. Optional Fast-Path Hint:\npublishing.scripts callback" .-> BG
    BG <--> PG[("PostgreSQL\n(State, Ledger, Outbox, Audit)")]
    BG -- "6. Alerts (Breaker / Budget / Drift)" --> Notify["Slack / Webhook Receivers"]
    Op["Operator"] -- "Admin REST API" --> BG
    Prom["Prometheus"] -- "Scrape /metrics" --> BG
```

### 2.2 Internal Modular Architecture

```mermaid
flowchart TD
    subgraph Transport["HTTP Transport Layer"]
        WH["Public Webhook Ingress\nPOST /webhooks/github\nPOST /webhooks/codemagic"]
        ADM["Internal Admin & Metrics Server\n/api/v1/*, /healthz, /readyz, /metrics"]
    end

    subgraph Domain["Domain Modules (In-Process Ports)"]
        ROUTE["Event Normalizer &\nWorkflow Router"]
        ADMIT["Admission Controller\n(Ordered Policy Pipeline)"]
        CB["Circuit Breaker Engine"]
        USAGE["Usage & Budget Ledger"]
        FP["Failure Analyzer &\nLog Fingerprinter"]
    end

    subgraph Workers["DB-Leased Background Workers"]
        OUTBOX["Transactional Outbox Worker\n(FOR UPDATE SKIP LOCKED)"]
        MON["Adaptive Build Monitor &\nTeam Drift Reconciler"]
    end

    subgraph Clients["External Infrastructure Adapters"]
        CMC["Codemagic v3 Client\n(Rate-Limit Aware)"]
        GHC["GitHub Status Client"]
        NTF["Slack / Webhook Notifier"]
    end

    PG[("PostgreSQL")]

    WH --> ROUTE --> ADMIT
    ADMIT --> CB
    ADMIT --> USAGE
    ADMIT --> PG
    ADM --> CB
    ADM --> USAGE
    ADM --> PG

    WH -. "Wakeup Hint" .-> MON
    OUTBOX --> PG
    OUTBOX --> CMC
    OUTBOX --> GHC
    OUTBOX --> NTF

    MON --> PG
    MON --> CMC
    MON --> FP
    FP --> CB
    MON --> USAGE
    MON --> OUTBOX
```

---

## 3. Component Responsibilities

| Module | Primary Responsibility | Owned State / Tables |
| :--- | :--- | :--- |
| **Webhook Ingress** | Raw-body HMAC-SHA256 verification, payload size bounding, delivery GUID extraction, zero-trust callback hint intake. | `webhook_deliveries` |
| **Normalizer & Router** | Canonicalizes `push` and `pull_request` payloads; drops branch deletions, `[skip ci]`, and fork PRs; matches `(repo, event, ref)` to target workflow routes. | `projects`, `workflow_routes` (read) |
| **Admission Controller** | Executes atomic PostgreSQL admission transaction across freeze state, superseding builds, circuit breaker, and budget reservation; emits audit & outbox records. | `build_records`, `audit_events`, `outbox_jobs` |
| **Circuit Breaker Engine** | Evaluates `CLOSED`/`OPEN`/`HALF_OPEN` rules, enforces single-flight probe locks, computes exponential cooldowns, handles manual operator overrides. | `circuit_breakers` |
| **Usage & Budget Ledger** | Enforces tiered daily/monthly caps, writes pessimistic minute reservations, reconciles actual post-build duration & cost, triggers threshold alerts. | `usage_policies`, `usage_period_counters`, `usage_ledger_entries` |
| **Transactional Outbox Worker** | Executes external side effects (`TRIGGER_BUILD`, `CANCEL_BUILD`, `GITHUB_STATUS`, `ALERT`) reliably with retries and Claim-Tag-Reconcile safety. | `outbox_jobs`, `build_records` |
| **Build Monitor & Reconciler** | Adaptively polls active builds, tolerates initial `404`s, reconciles `commit.hash`, orchestrates terminal failure/usage updates, checks for bypass drift. | `build_records` |
| **Failure Fingerprinter** | Fetches failed step metadata + 64 KiB log tail, strips volatile tokens & secrets, produces deterministic SHA-256 `error_fingerprint` + diagnostic snippet. | Pure analyzer + `build_records` fields |
| **Admin & Observability API** | Authenticated operator controls (policy CRUD, breaker overrides, freeze), `/healthz`, `/readyz`, Prometheus `/metrics`. | `projects`, `workflow_routes`, `usage_policies`, `audit_events` |

---

## 4. End-to-End Build Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant GH as GitHub
    participant BG as BuildGuard
    participant DB as PostgreSQL
    participant CM as Codemagic API v3

    Dev->>GH: git push origin feat/pay (SHA: a1b2c3d)
    GH->>BG: POST /webhooks/github (X-GitHub-Delivery, HMAC-SHA256)
    BG->>BG: Validate HMAC & normalize push event
    BG->>DB: BEGIN TX: Insert delivery_id\nLock circuit_breaker & usage_period_counters FOR UPDATE

    alt Blocked (Circuit OPEN or Budget Cap Reached)
        BG->>DB: Insert build_record(BLOCKED) + audit_event\nInsert outbox_job(GITHUB_STATUS=failure)
        BG->>DB: COMMIT TX
        BG-->>GH: 202 Accepted
        BG->>GH: POST /repos/{o}/{r}/statuses/a1b2c3d (failure: reason & cooldown)
    else Admitted (CLOSED or HALF_OPEN Single Probe)
        BG->>DB: Reserve estimated minutes (e.g. 15m)\nAcquire active_probe_build_id if HALF_OPEN\nInsert build_record(ADMITTED) + audit_event\nInsert outbox_jobs(TRIGGER_BUILD, GITHUB_STATUS=pending)
        BG->>DB: COMMIT TX
        BG-->>GH: 202 Accepted

        BG->>GH: POST /repos/{o}/{r}/statuses/a1b2c3d (state=pending)
        BG->>DB: Mark build_record DISPATCH_IN_FLIGHT
        BG->>CM: POST /api/v3/apps/{app_id}/builds\n{workflow_id, branch: "feat/pay", labels: ["managed-by:buildguard", "bg-intent:uuid"]}
        CM-->>BG: 202 Accepted {"data": {"id": "cm_987"}}
        BG->>DB: Update build_record(RUNNING, codemagic_build_id="cm_987")

        loop Adaptive Poll (15s -> 30s -> 60s; 90s initial 404 grace)
            BG->>CM: GET /api/v3/builds/cm_987
            CM-->>BG: 200 {"data": {"status": "building", "commit": {"hash": "a1b2c3d"}}}
        end

        BG->>CM: GET /api/v3/builds/cm_987
        CM-->>BG: 200 {"data": {"status": "failed", "started_at": "...", "finished_at": "..."}}
        BG->>CM: GET /api/v3/builds/cm_987/actions?status=failed
        CM-->>BG: 200 {"data": [{"id": "act_1", "type": "building_android", "name": "Gradle Assemble"}]}
        BG->>CM: GET /api/v3/builds/cm_987/actions/act_1/log?max_bytes=65536
        CM-->>BG: 200 {"data": {"state": "available", "text": "FAILURE: Build failed..."}}

        BG->>DB: BEGIN TX: Fingerprint failure -> update/open breaker\nRelease 15m reservation -> commit actual 4m\nEnqueue outbox_jobs(GITHUB_STATUS=failure, ALERT)
        BG->>DB: COMMIT TX
        BG->>GH: POST /repos/{o}/{r}/statuses/a1b2c3d (state=failure, target_url)
    end
```

---

## 5. Persistent Circuit Breaker & Recovery Design

```mermaid
stateDiagram-v2
    [*] --> CLOSED

    CLOSED --> CLOSED: Build finished (reset counters)
    CLOSED --> OPEN: identical_fingerprint_failures >= N\nOR consecutive_failures >= M

    OPEN --> OPEN: cooldown active OR same failed commit SHA -> BLOCK
    OPEN --> HALF_OPEN: now >= cooldown_until AND new commit SHA\n(or Admin Force-Probe) -> Lock single probe

    HALF_OPEN --> HALF_OPEN: Concurrent push while probe running -> BLOCK
    HALF_OPEN --> CLOSED: Probe finished\n(reset counters & backoff_level = 0)
    HALF_OPEN --> OPEN: Probe failed\n(backoff_level++, extend cooldown_until)
    HALF_OPEN --> OPEN: Probe canceled / skipped\n(clear probe lock, preserve backoff_level)
```

- **Isolation Scope**: Scoped per `(workflow_route_id, scope_ref_key)` (e.g., `branch:feat/pay`), preventing a broken feature branch from blocking `main` or unrelated PRs.
- **Dual Trip Thresholds**:
  - `max_identical_failures` ($N$, default `3`): Trips fast when normalized error fingerprints match consecutively.
  - `max_consecutive_failures` ($M$, default `5`): Guaranteed upper bound even when error logs vary or are unavailable.
- **Commit-Aware Exponential Cooldown**:
  - $\text{cooldown} = \min(\text{base\_cooldown} \times 2^{\text{backoff\_level}}, \text{max\_cooldown})$ (e.g., `15m → 30m → 1h → 2h → 4h`).
  - Automatic probe entry requires **both** elapsed cooldown **and** `incoming_sha != last_failed_commit_sha`, eliminating wasteful re-builds of known-broken commits.
  - Operators can force an immediate single probe (`POST /api/v1/breakers/{id}/probe`) when fixing external dependencies/secrets without a new Git commit.

---

## 6. Error Fingerprinting & Build-Minute Policies

### 6.1 Three-Stage Deterministic Error Fingerprinting
1. **Fetch**: Query failed `BuildAction`s (`?status=failed`), pick the earliest failed step, and request `/actions/{action_id}/log?max_bytes=65536` (retrying briefly if `state == "pending"`).
2. **Extract & Normalize**: Strip ANSI escapes; extract toolchain error anchor lines (Gradle, Xcode/clang, Swift, Flutter/Dart, CocoaPods, Fastlane) or trailing 15 lines; replace timestamps/durations (`<TIME>`), workspace/temp paths (`<PATH>`), hex IDs/UUIDs/SHAs/PIDs (`<ID>`), and secret patterns (`<REDACTED>`).
3. **Hash**: Compute $\text{SHA-256}(\text{action.type} \parallel \text{"|"} \parallel \text{action.name} \parallel \text{"|"} \parallel \text{normalized\_excerpt})$, falling back to `(action.type, action.name, normalized(failure_message))` if log state is `unavailable`/`missing`/`too_large`.

### 6.2 Two-Phase Usage Accounting & Budget Policies
- **Admission Formula**: $\text{FinalizedMinutes} + \text{ActiveReservedMinutes} + \text{CandidateReservation} \le \text{ApplicableTierCap}$.
- **Reservation Sizing**: Uses workflow rolling p75 duration (or `default_reservation_minutes`, e.g., `15m`), locked and incremented inside the admission transaction.
- **Terminal Finalization**:
  - `started_at == null` or `status == "timeout"` → `0` billable minutes (**[VERIFIED FACT]**).
  - Otherwise → `ceil((finished_at - started_at) / 60s)` billable minutes and `billable_minutes * rate_per_minute[instance_type]` estimated USD; atomically releases reservation.
- **Priority Tiers**: Configurable branch-class cutoffs (e.g., feature branches blocked above 85% monthly budget so `main` and release tags retain a 15% protected reserve).

---

## 7. High-Level PostgreSQL Database Schema

```mermaid
erDiagram
    PROJECTS ||--o{ WORKFLOW_ROUTES : "defines"
    USAGE_POLICIES ||--o{ WORKFLOW_ROUTES : "governs"
    PROJECTS ||--o{ USAGE_PERIOD_COUNTERS : "aggregates"
    WORKFLOW_ROUTES ||--o{ CIRCUIT_BREAKERS : "isolates per ref"
    WORKFLOW_ROUTES ||--o{ BUILD_RECORDS : "tracks"
    WEBHOOK_DELIVERIES ||--o{ BUILD_RECORDS : "initiates"
    BUILD_RECORDS ||--o{ USAGE_LEDGER_ENTRIES : "records"
    BUILD_RECORDS ||--o{ OUTBOX_JOBS : "dispatches"
    PROJECTS ||--o{ AUDIT_EVENTS : "audits"

    PROJECTS {
        uuid id PK
        string github_repo_full_name UK
        string codemagic_app_id
        string codemagic_team_id
        boolean frozen
        timestamptz created_at
    }

    USAGE_POLICIES {
        uuid id PK
        string name
        int max_identical_failures
        int max_consecutive_failures
        int base_cooldown_seconds
        int max_cooldown_seconds
        int daily_minute_cap
        int monthly_minute_cap
        numeric monthly_usd_cap
        int feature_branch_cutoff_pct
        boolean cancel_superseded
    }

    WORKFLOW_ROUTES {
        uuid id PK
        uuid project_id FK
        uuid policy_id FK
        string codemagic_workflow_id
        string default_instance_type
        jsonb trigger_rules
        int default_reservation_minutes
        boolean enabled
    }

    WEBHOOK_DELIVERIES {
        string delivery_id PK
        string event_type
        string payload_sha256
        string processing_status
        timestamptz received_at
    }

    CIRCUIT_BREAKERS {
        uuid id PK
        uuid workflow_route_id FK
        string scope_ref_key
        string state
        int consecutive_failures
        int identical_fingerprint_failures
        string last_error_fingerprint
        string last_failed_commit_sha
        uuid active_probe_build_id
        int backoff_level
        timestamptz cooldown_until
    }

    BUILD_RECORDS {
        uuid id PK
        uuid workflow_route_id FK
        string delivery_id FK
        string ref_type
        string ref_name
        string expected_commit_sha
        string actual_commit_sha
        string admission_decision
        string block_reason
        string lifecycle_state
        string codemagic_build_id
        string codemagic_status
        string instance_type
        int reserved_minutes
        int billable_minutes
        string error_fingerprint
        text redacted_error_excerpt
        timestamptz started_at
        timestamptz finished_at
        timestamptz next_poll_at
    }

    USAGE_PERIOD_COUNTERS {
        uuid id PK
        uuid project_id FK
        string period_type
        string period_key
        int reserved_minutes
        int finalized_minutes
        numeric finalized_cost_usd
        jsonb emitted_alert_thresholds
    }

    USAGE_LEDGER_ENTRIES {
        uuid id PK
        uuid project_id FK
        uuid build_record_id FK
        string entry_type
        int delta_reserved_minutes
        int delta_finalized_minutes
        numeric delta_cost_usd
        timestamptz created_at
    }

    OUTBOX_JOBS {
        uuid id PK
        uuid build_record_id FK
        string job_type
        jsonb payload
        string status
        int attempts
        timestamptz run_after
    }

    AUDIT_EVENTS {
        uuid id PK
        uuid project_id FK
        string event_category
        string actor
        jsonb details
        timestamptz created_at
    }
```

---

## 8. Concurrency, Crash Recovery, Security & Operations

### 8.1 Concurrency & Crash Recovery Invariants
- **Idempotent Ingress**: `webhook_deliveries.delivery_id` primary key guarantees duplicate GitHub deliveries short-circuit safely.
- **Deadlock-Free Locking**: Admission transactions always lock rows in deterministic hierarchy (`circuit_breakers` → `usage_period_counters` ordered by key).
- **Claim-Tag-Reconcile External Dispatch**:
  1. Mark `build_records.lifecycle_state = 'DISPATCH_IN_FLIGHT'` *before* calling `POST /api/v3/apps/{app_id}/builds`.
  2. Tag the Codemagic request with `"labels": ["managed-by:buildguard", "bg-intent:<build_record.id>"]`.
  3. On post-crash startup, reconcile any `DISPATCH_IN_FLIGHT` record via `GET /api/v3/teams/{team_id}/builds?label=bg-intent:<uuid>` (or transition personal accounts without team-list support to `DISPATCH_UNCERTAIN` + operator alert)—**never blindly re-POSTing a potentially live billable build**.

### 8.2 Security Architecture
- **Ingress Verification**: Raw-body HMAC-SHA256 (`crypto/hmac.Equal`) on `/webhooks/github`; zero-trust verification poll on `/webhooks/codemagic`.
- **Least-Privilege Credentials**: Fine-Grained GitHub PAT restricted to `Commit statuses: Read/Write` (zero repo code access); dedicated CI-role Codemagic user token; environment/secret-file injection only.
- **Plane Separation & Log Sanitization**: Separate bind addresses/ports for public webhooks vs. internal Admin/Metrics endpoints; strict truncation, secret redaction, and output escaping for untrusted Codemagic build logs.

### 8.3 Scalability & Observability
- **Multi-Replica Ready**: Stateless HTTP handlers + PostgreSQL `FOR UPDATE SKIP LOCKED` allow running multiple BuildGuard replicas behind a load balancer without Redis or external message brokers.
- **Rate-Limit Pacing**: Adaptive polling (`15s → 30s → 60s`) consumes ~90–120 req/hr per active build, easily supporting 20–30 concurrent builds under Codemagic's 5,000 req/hr budget, with automatic dilation when `ratelimit-remaining < 500`.
- **Telemetry**: Prometheus metrics (`/metrics`) for admissions, breaker states, reserved/finalized minutes, outbox lag, and Codemagic rate-limit headroom; `log/slog` structured JSON logs; `/healthz` and `/readyz` probes.

---

## 9. MVP Scope vs. Future Roadmap

- **MVP (Phases 2–5)**:
  - GitHub `push` (branch/tag) & `pull_request` (non-fork) webhooks, `[skip ci]` filter, route matching.
  - Persistent per-`(workflow, ref)` circuit breaker (dual thresholds, commit-aware exponential cooldown, single-probe lock).
  - Codemagic v3 `/actions` + 64 KiB `/log` error fingerprinter + structural fallback.
  - Daily/monthly minute & USD budgets with pessimistic reservations, branch-tier cutoffs, and `cancel_superseded`.
  - Adaptive Build Monitor + optional zero-trust callback hint + team drift reconciler.
  - GitHub Commit Statuses API reporter, Slack/webhook alerts, Admin REST API, Prometheus `/metrics`, Docker Compose setup.
- **Post-MVP Enhancements**:
  - Full GitHub App + Checks API (`/check-runs`) with rich Markdown diagnostics and one-click PR **"Probe Now"** action.
  - Cross-branch workflow-wide systemic failure correlation (e.g., tripping all branches on shared code-signing failures).
  - GitLab and Bitbucket webhook adapters.
  - Web UI dashboard and `buildguardctl` CLI.
