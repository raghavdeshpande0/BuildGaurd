# BuildGuard — Functional & Non-Functional Requirements

This document defines the concise, testable requirements for the BuildGuard MVP and explicitly separates **strict engineering guarantees** from **best-effort operational behaviors**.

Cross-references:
- Measurable pass/fail verification tests: [`acceptance-criteria.md`](./acceptance-criteria.md)
- Verified external API contracts: [`api-contracts.md`](./api-contracts.md)

---

## 1. Functional Requirements (MVP)

| ID | Area | Requirement Specification |
| :--- | :--- | :--- |
| **FR-01** | **Authenticated Webhook Ingestion** | Accept `POST /webhooks/github/{project_slug}` requests (`Content-Type: application/json`, body `<= 2 MiB`), validate `X-Hub-Signature-256` against raw request bytes using constant-time HMAC-SHA256 (supporting current + retiring secrets for rotation), and verify that payload `repository.full_name` matches the configured project. Reject invalid/unsigned requests with `401`/`403` before domain processing. |
| **FR-02** | **Duplicate-Delivery & Stale-Event Prevention** | Persist `X-GitHub-Delivery` as a unique key so duplicate webhook deliveries return `200 OK` idempotently without creating duplicate build intents. Ignore non-`push` events, branch deletions (`deleted == true` or all-zero `after` SHA), `[skip ci]` / `[ci skip]` commit messages, and out-of-order stale non-forced pushes older than the latest recorded commit on that branch. |
| **FR-03** | **Workflow Eligibility & Branch Isolation** | Match eligible branch pushes against configured workflow routes (`project_key`, `workflow_key`, branch glob, enabled/unfrozen status). Isolate admission, single-flight queues, and circuit-breaker states per `(workflow_key, ref_key)` so failures on one feature branch do not block unrelated branches. |
| **FR-04** | **Single-Flight Build Admission** | Permit at most **one active build** (`DISPATCH_PENDING`, `DISPATCH_IN_FLIGHT`, `RUNNING`, or `DISPATCH_UNCERTAIN`) per `(workflow_key, ref_key)` at any time, enforced both in application transactions and by a SQLite partial `UNIQUE` index. |
| **FR-05** | **Pending-Event Coalescing & Pre-Dispatch Re-evaluation** | When a build is already active for `(workflow_key, ref_key)`, coalesce arriving pushes into a **single `COALESCED_PENDING` slot** holding only the newest commit (marking superseded pending commits `SUPERSEDED` without reserving additional budget). When the active build reaches `TERMINAL`, re-evaluate all policies (freeze, circuit breaker, budget reservation, dry-run) in a fresh ACID transaction immediately before promoting the coalesced candidate to dispatch. |
| **FR-06** | **Persistent Circuit-Breaker State Machine** | Persist per-`(workflow_key, ref_key)` circuit breakers (`CLOSED`, `OPEN`, `HALF_OPEN`) in SQLite across restarts, explicitly handling 6 terminal outcomes: `finished` (resets counters → `CLOSED`), `canceled` (neutral), `skipped` (neutral; never closes `OPEN`/`HALF_OPEN`), `timed_out` (0 billable minutes; increments failure counters when `count_timeout_as_failure = true`), `infrastructure-failed` (separate short-cooldown counter; defaults ambiguous failures to `application-failed`), and `application-failed`. |
| **FR-07** | **Deterministic Error Fingerprinting** | For `application-failed` builds, inspect failed build actions and up to 64 KiB of the earliest failed action's trailing log ephemerally in memory: strip ANSI codes, extract toolchain error anchors (or trailing lines), normalize volatile tokens (timestamps, temp paths, UUIDs/SHAs/PIDs), scrub secret patterns, and compute a deterministic SHA-256 `error_fingerprint` (falling back to structural `(action.type, action.name, failure_message)` hashing when logs are unavailable). Never persist raw 64 KiB logs. |
| **FR-08** | **Configurable Failure Thresholds** | Open a `CLOSED` circuit breaker when either `identical_failures >= max_identical_failures` ($N$) or `consecutive_failures >= max_consecutive_failures` ($M$), or when `infra_failures >= max_infra_failures` ($K_{\text{infra}}$), blocking subsequent automated builds on that `(workflow_key, ref_key)`. |
| **FR-09** | **Estimated Build-Minute Tracking & Reservations** | Track UTC daily (`YYYY-MM-DD`) and monthly (`YYYY-MM`) usage counters anchored to the reservation date. Hold a conservative `max_reservation_minutes` ($\ge$ workflow `max_build_duration`) reservation while a build is active/uncertain, block admission when `est_billable_minutes + reserved_minutes + max_reservation_minutes > cap`, and record **raw compute seconds** (`finished_at - started_at`) separately from **estimated billable minutes** (`0` for unstarted/`timeout`; `ceil(compute_seconds / 60)` otherwise). |
| **FR-10** | **Controlled Recovery (`HALF_OPEN` Single Probe)** | Transition `OPEN` → `HALF_OPEN` automatically only when `now >= cooldown_until` (exponential backoff $\min(\text{base} \times 2^{\text{level}}, \text{max})$) **and** `commit_sha != last_failed_commit_sha`, admitting strictly one probe build. Close the circuit on `finished`; re-open with incremented backoff on `application-failed`. Support explicit operator `probe` and `reset` overrides. |
| **FR-11** | **Dry-Run Modes** | Support configurable `observe_only` (evaluates and logs decisions without dispatching builds or posting GitHub statuses) and `shadow_dispatch` (logs/counts `would_have_blocked` decisions and admits builds anyway while still enforcing single-flight, coalescing, and operator freeze) modes alongside `enforcing`. |
| **FR-12** | **Pluggable Safe Build-Provider Integration** | Integrate external build execution through a minimal `BuildProvider` interface supporting a default zero-credential `MockBuildProvider` and an explicitly authorized `CodemagicHTTPProvider` (respecting `ratelimit-*` headers, post-`202` transient-`404` grace windows, and `Build.commit.hash` drift reconciliation). |
| **FR-13** | **Uncertain Build-Dispatch Handling** | Commit `DISPATCH_IN_FLIGHT` before invoking `StartBuild`. On HTTP read timeouts, `5xx` errors, or crashed/expired worker leases during `DISPATCH_IN_FLIGHT`, transition the build to `DISPATCH_UNCERTAIN` (`AMBIGUOUS_HALTED`), **perform zero blind automatic retries**, and retain both the single-flight lock and `max_reservation_minutes` reservation until reconciled (via Team `?label=` lookup if configured) or resolved by an operator. |
| **FR-14** | **Ordered Commit Statuses & Operator Controls** | Publish monotonically sequenced (`status_seq`) GitHub Commit Statuses (via `GitHubStatusClient` or a local zero-credential status recorder), and expose an isolated internal Admin HTTP API (`viewer` and `operator` hashed bearer tokens) to inspect state/audit history, `reset`/`probe`/`open` breakers, toggle freeze/dry-run, trigger manual recovery builds, and resolve `DISPATCH_UNCERTAIN` states. |
| **FR-15** | **Restart Recovery, Structured Logs & Audit History** | Recover all open circuits, active builds (resuming adaptive polling), coalesced candidates, reservations, `DISPATCH_UNCERTAIN` holds, and pending `dispatch_jobs` cleanly after process restart. Record every admission decision, state transition, and operator action in structured `log/slog` output and persistent `audit_events`. |

---

## 2. Non-Functional Requirements

| ID | Quality Attribute | Requirement Specification |
| :--- | :--- | :--- |
| **NFR-01** | **Webhook Latency** | Acknowledge valid GitHub webhooks in **< 200 ms p99** locally by decoupling external HTTP calls through SQLite `dispatch_jobs`. |
| **NFR-02** | **Fail-Closed Safety** | Return HTTP `503` without calling `BuildProvider.StartBuild` whenever SQLite persistence fails, and halt branch dispatch on `DISPATCH_UNCERTAIN` so internal errors never multiply billable builds. |
| **NFR-03** | **Crash Durability** | Configure SQLite with `WAL` + `synchronous = FULL` + `foreign_keys = ON` and idempotent `finalized = 0 -> 1` guards so committed state survives `SIGKILL` without double-counting counters. |
| **NFR-04** | **Concurrency Safety** | Pass `go test -race ./...` under concurrent webhook bursts, background polling, outbox leasing, and admin API reads with zero data races or `SQLITE_BUSY` failures. |
| **NFR-05** | **Zero-Cost Reproducibility** | Build, test, and run the complete demonstration locally in `< 5 minutes` using only `Go 1.26+` and `Git` (`CGO_ENABLED=0`), with zero cloud accounts, tunnels, or payment cards. |
| **NFR-06** | **Security & Log Privacy** | Enforce constant-time HMAC/token comparisons, separate public/admin bind addresses, no-redirect outbound HTTP clients, zero raw log storage, secret regex scrubbing on `<= 1 KiB` error excerpts (14-day TTL or disabled), and zero credential leaks in logs. |
| **NFR-07** | **Minimal Footprint** | Require at most **1** direct external Go module (`modernc.org/sqlite`) and operate within `< 64 MiB` steady-state RSS during local workloads. |

---

## 3. Engineering Guarantees vs. Best-Effort Boundaries

To maintain strict engineering honesty, BuildGuard distinguishes **provable system invariants** from **best-effort operational estimations**:

| Dimension | Provable Engineering Guarantee (Single-Instance Scope) | Best-Effort Behavior / Explicit Non-Guarantee |
| :--- | :--- | :--- |
| **Event & Finalization Idempotency** | Duplicate `X-GitHub-Delivery` IDs never create duplicate builds; terminal build finalization updates usage counters and circuit breakers **at most once** per build ID. | Re-pushed distinct commits or manual operator triggers are treated as distinct build requests. |
| **Single-Flight & Sequential Breakers** | At most 1 active build and 1 coalesced pending build exist per `(workflow_key, ref_key)`. Sequential builds on that branch strictly honor failure thresholds $N$ and $M$ via pre-dispatch re-evaluation. | Builds running concurrently on *different* branches or workflows are isolated in MVP and do not share failure counters. |
| **External Build Execution** | BuildGuard never automatically re-sends an ambiguous `StartBuild` request (`DISPATCH_UNCERTAIN`), guaranteeing **at-most-one dispatch attempt per build intent**. | **Not "exactly-once" remote execution**: because Codemagic's `POST /builds` lacks a client idempotency key, a network drop mid-request leaves actual remote creation uncertain until reconciled. |
| **Resource & Cost Protection** | Admitted active builds hold conservative `max_reservation_minutes` reservations so concurrent builds across branches cannot exceed configured *estimated* minute/cost caps. | **Not exact invoice/spend capping**: Codemagic exposes no per-build billing API, sub-minute rounding spec, taxes, credits, or concurrency fees, and direct Codemagic UI/webhook builds bypass BuildGuard. |
| **Error Fingerprinting** | Deterministic toolchain error anchors inside the trailing 64 KiB step log map consistently to the same SHA-256 fingerprint across noisy runs. | Root errors truncated >64 KiB before the step log tail or non-deterministic error messages rely on structural fallback + consecutive-failure threshold $M$. |
| **Scalability** | Single-node SQLite WAL cleanly handles single-team / multi-repo CI webhook loads (hundreds of write tx/s) on one local disk. | **Not horizontally scalable across multiple nodes** in SQLite mode (requires implementing the `store.Repository` PostgreSQL adapter for multi-replica HA). |
