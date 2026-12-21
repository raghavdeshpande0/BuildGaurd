# ADR 001: Foundational Architecture — Single-Flight Modular Monolith, Lease-Safe Outbox & Conservative CI Admission Control

- **Status**: Accepted *(Decision 1 persistence engine amended for MVP by [ADR 002](./002-sqlite-single-instance-persistence.md))*
- **Date**: 2026-12-19
- **Deciders**: BuildGuard Architecture Team

---

## 1. Context and Problem Forces

BuildGuard is an external stateful CI/CD admission controller positioned between GitHub and Codemagic to prevent repeated build-failure loops and runaway resource consumption (motivated by [Codemagic Discussion #3541](https://github.com/orgs/codemagic-ci-cd/discussions/3541)).

Our design must satisfy five interacting constraints verified against official documentation and architectural review:

1. **Branch-Only, Non-Idempotent Build Creation (`[VERIFIED FACT]`)**: Codemagic's `POST /api/v3/apps/{app_id}/builds` accepts `branch` (or `tag`), **not** a commit SHA, and exposes no client idempotency-key parameter. Concurrent dispatches on the same branch both build `HEAD` and defeat failure-count thresholds, while blind retries after network timeouts risk double-starting paid macOS VMs.
2. **Absence of Invoice APIs or Trigger-Source Fields (`[VERIFIED FACT]`)**: Codemagic's OpenAPI v3 exposes build timestamps (`started_at`, `finished_at`), `status`, and `instance_type`, but **no** per-build billed dollars, **no** `trigger_source` field (unlike in-VM `CM_TRIGGER_SOURCE`), and **no** personal-account `/builds` list endpoint.
3. **Polling Under Rate Limits (`[VERIFIED FACT]`)**: Codemagic has no platform-level outgoing completion webhooks, caps tokens at **5,000 requests/hour**, can return transient `404`s right after `202 Accepted`, and caps step log reads at the trailing **64 KiB**.
4. **Fail-Closed Cost Mandate**: Internal database faults, stale webhooks, or worker crashes must never trigger unauthorized or duplicate billable builds.
5. **Zero-Cost Operator & Reviewer Simplicity**: Must be developable, testable, and demonstrable locally at zero cost with minimal moving parts.

---

## 2. Architectural Decisions

### Decision 1: Go Modular Monolith with ACID Relational Storage *(Amended by [ADR 002](./002-sqlite-single-instance-persistence.md))*
BuildGuard is structured as a **single statically compiled Go modular monolith** separated into public webhook ingress (`:8080`) and internal RBAC-authenticated admin/metrics (`:9090`) listeners, backed by a single ACID relational database behind `internal/store.Repository`.
- *Phase 2 Amendment ([ADR 002](./002-sqlite-single-instance-persistence.md))*: For the single-instance MVP, **embedded SQLite 3 (WAL mode, `BEGIN IMMEDIATE`, partial unique indexes)** replaces an external PostgreSQL daemon to eliminate setup and hosting friction, while preserving `internal/store.Repository` for future multi-replica PostgreSQL deployments.

### Decision 2: Default Single-Flight Admission per `(workflow, branch)` with Coalescing & Pre-Dispatch Re-evaluation
- At most **one** active build (`DISPATCH_PENDING`, `DISPATCH_IN_FLIGHT`, `RUNNING`, `DISPATCH_UNCERTAIN`) and at most **one** `COALESCED_PENDING` candidate may exist per `(workflow_key, ref_key)`, enforced by database partial unique indexes.
- While a build is active, burst pushes replace the single `COALESCED_PENDING` slot without reserving additional budget or calling the build provider.
- When the active build terminates, the coalesced candidate undergoes **full policy re-evaluation inside a fresh ACID transaction** immediately before dispatch—guaranteeing sequential failure-threshold enforcement ($N$ identical fingerprints / $M$ consecutive failures).

### Decision 3: Conservative `max_build_duration` Reservations Separated from Estimated Billable Usage & Compute Utilization
- We **do not guarantee invoice-level spending caps**.
- Active builds reserve `max_reservation_minutes` ($\ge$ workflow `max_build_duration`, default 60m) anchored to the reservation's UTC `DAILY` and `MONTHLY` period keys so cross-midnight/month completions never drift counters negative.
- Upon termination, BuildGuard tracks **raw compute utilization** (`finished_at - started_at` across all started VMs) separately from **estimated billable minutes** (`0` for unstarted, `timeout`, and verified Codemagic service errors; conservative `ceil(seconds / 60)` otherwise).

### Decision 4: Lease-Managed Outbox, `DISPATCH_UNCERTAIN` Halt State & Idempotent Finalization
- `dispatch_jobs` workers hold time-bounded `leased_until` leases.
- Before calling `BuildProvider.StartBuild`, the worker commits `DISPATCH_IN_FLIGHT` and tags the request with `labels: ["managed-by:buildguard", "bg:<id>"]`.
- Any ambiguous HTTP response (`5xx`, timeout, connection reset) or expired lease while `DISPATCH_IN_FLIGHT` transitions the record to **`DISPATCH_UNCERTAIN`**—**never blindly retrying `StartBuild`** and **retaining both the single-flight lock and the `max_reservation_minutes` reservation** until reconciled via Team `GET /api/v3/teams/{team_id}/builds?label=...` or explicit operator resolution.
- Terminal finalization is strictly idempotent via `WHERE id = ? AND finalized = 0` inside the atomic finalization transaction.

### Decision 5: Commit-Aware Circuit Breaker with Explicit 6-Way Outcome Classification
- Breakers isolate per `(workflow_key, ref_key)` and differentiate `finished`, `canceled` (neutral), `skipped` (neutral—never closes an `OPEN`/`HALF_OPEN` circuit), `timed_out` (0 billable minutes, configurable slot-protection failure count), `infrastructure-failed` (separate short-cooldown counter; conservative `application-failed` default when ambiguous), and `application-failed` (ephemeral 64 KiB log normalization + SHA-256 fingerprint).
- `OPEN` → `HALF_OPEN` requires **both** exponential cooldown expiry and a new commit SHA (`!= last_failed_commit_sha`), unless explicitly forced by an authenticated `operator`.

### Decision 6: Stale-Push Filtering, Commit-Drift Reconciliation & Monotonic GitHub Statuses
- Tracked `latest_seen_commit_sha` / timestamps reject out-of-order stale pushes (supplemented by optional `GET /repos/{owner}/{repo}/commits/heads/{branch}` verification when `Contents: Read-only` PAT scope is granted).
- Post-fetch `Build.commit.hash` is reconciled against `expected_commit_sha`, and all GitHub Commit Status calls carry a monotonic `status_seq` per `repo:sha:context` so delayed `pending` retries never clobber final `success`/`failure`/`error` states.

### Decision 7: Pluggable Mock/Live Provider, Ephemeral Log Privacy & Focused Push-Only MVP
- External execution abstracts behind `BuildProvider` with a default zero-cost `MockBuildProvider` and an opt-in safety-gated `CodemagicHTTPProvider`.
- Raw 64 KiB logs are never persisted; optional secret-scrubbed excerpts (`<= 1 KiB`) auto-expire after 14 days.
- Dry-run supports both pre-cutover `observe_only` and post-cutover `shadow_dispatch` modes.

---

## 3. Alternatives Considered and Rejected

| Alternative | Why Rejected |
| :--- | :--- |
| **Concurrent Multi-Flight Builds per Branch** | Allows burst pushes while `CLOSED` to start $K > N$ failing VMs concurrently (violating failure threshold expectations) and races multiple Codemagic VMs against the same mutable branch `HEAD`. |
| **Median / p75 Optimistic Budget Reservations** | A build running up to `max_build_duration` (e.g., 60m) after reserving only a 15m p75 estimate can overrun remaining monthly budget by 45 minutes. Conservative `max_build_duration` reservations bound worst-case overrun. |
| **Automatic Outbox Retries on `POST .../builds` Timeouts** | Because Codemagic `POST /api/v3/apps/{app_id}/builds` lacks an idempotency key, retrying an ambiguous `504`/timeout risks spawning duplicate billable VMs. Halting in `DISPATCH_UNCERTAIN` with retained reservations fails closed. |
| **Microservices + Distributed Message Broker + Redis** | Breaks single-transaction ACID coupling across single-flight partial unique indexes, `circuit_breakers`, `usage_counters`, and `dispatch_jobs`, adding operational complexity disproportionate to webhook request rates. |
| **Persisting Full 64 KiB Build Logs in Database** | Expands secret-exposure blast radius because CI build logs frequently echo environment diagnostics or tokens; ephemeral in-memory hashing achieves identical fingerprinting with minimal data liability. |

---

## 4. Consequences and Trade-Offs

- **Deterministic Sequential Thresholds**: Single-flight + pre-dispatch policy re-evaluation ensures a coalesced push never leaks past a breaker that just tripped.
- **Zero Blind Double-Billing**: `DISPATCH_UNCERTAIN` + retained max-duration reservations + idempotent finalization uphold cost safety across hard process crashes (`SIGKILL`) or proxy `504` timeouts.
- **Boundary Conservatism Trade-Off**: Reserving `max_build_duration` (e.g., 60m) blocks automated builds once remaining estimated monthly budget falls below 60m, trading tail utilization for overrun protection.
- **Single-Instance MVP Trade-Off**: SQLite WAL mode restricts the MVP to a single process on local disk ([ADR 002](./002-sqlite-single-instance-persistence.md)), trading immediate active-active clustering for zero-cost 5-minute reproducibility.
