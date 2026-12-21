# BuildGuard — Technical Feasibility Analysis & Phase 1 Gate

> **Epistemic Classification Legend**
> - **[VERIFIED FACT]**: Proven directly from public official specifications (`https://codemagic.io/api/v3/schema/openapi.json`, official Codemagic Markdown docs, GitHub Webhook/REST docs).
> - **[REQUIRES INTEGRATION VERIFICATION]**: Specific runtime edge cases not enumerated in public OpenAPI schemas that must be validated in a controlled, authorized sandbox test prior to live production use.
> - **[ASSUMPTION]**: Required repository/account configuration maintained by the user.
> - **[PROPOSED FEATURE]**: BuildGuard architectural design addressing external API behavior.

*(For exact MVP endpoint schemas, headers, request bodies, and response fields, see [`api-contracts.md`](./api-contracts.md).)*

---

## 1. Executive Feasibility Verdict

**BuildGuard's MVP is technically feasible using officially documented GitHub Webhook/Commit Status APIs and the Codemagic REST API v3.0, without cloning user repositories or modifying build scripts.**

Auditing the Codemagic OpenAPI v3.0 specification uncovered **six external platform boundaries** that shape BuildGuard's architecture:

1. **Branch/Tag-Only Build Start**: `POST /api/v3/apps/{app_id}/builds` accepts `branch` or `tag`, **never a commit SHA** (**[VERIFIED FACT]**).
2. **Async Creation Lag (`202` → transient `404`)**: `GET /api/v3/builds/{build_id}` can return `404` briefly after `POST .../builds` returns `202 Accepted` (**[VERIFIED FACT]**).
3. **64 KiB Tail-Only Step Logs**: `GET /api/v3/builds/{build_id}/actions/{action_id}/log` returns at most the trailing `65,536` bytes (`max_bytes`) once `state == "available"` (**[VERIFIED FACT]**).
4. **No Invoice/Billing API**: `Build` exposes `started_at`, `finished_at`, `status`, and `instance_type`, **not** billed minutes or dollar charges (**[VERIFIED FACT]**).
5. **No Trigger-Source Field in REST API & Limited Personal Build Listing**: `CM_TRIGGER_SOURCE` (`webhook`, `schedule`, `api`) and `CM_BUILD_STARTED_BY` exist **only as in-VM build environment variables**—no REST API v3 response schema exposes how an unmanaged build was triggered, and Personal accounts lack a `/builds` list endpoint (exposing only `last_build_id` on `Application`) (**[VERIFIED FACT]**).
6. **No Native Outgoing Completion Webhooks**: Adaptive polling within the **5,000 requests/hour** token rate limit is mandatory (**[VERIFIED FACT]**).

---

## 2. Subsystem Feasibility Analysis

### 2.1 Single-Flight Branch Admission, Coalescing & Branch-HEAD Semantics
- Because `POST /api/v3/apps/{app_id}/builds` checks out the live `HEAD` of `branch`, permitting concurrent builds on the same `(workflow, branch)` would cause duplicate VMs to build identical commits while allowing rapid push bursts to bypass failure threshold $N$ before any build completes.
- Enforcing **single-flight per `(workflow, branch)`** with a single `COALESCED_PENDING` slot aligns cleanly with branch `HEAD` semantics: while Build #1 runs, pushes `C2..C5` coalesce into `C5`; once Build #1 terminates, `C5` undergoes **fresh policy re-evaluation** before dispatch.
- If `C6` lands on GitHub between BuildGuard's `POST .../builds` for `C5` and Codemagic's `fetching` step, `GET /api/v3/builds/{id}` populates `data.commit.hash == C6`, enabling BuildGuard to reconcile commit statuses and absorb `C6`'s coalesced candidate without triggering a redundant build.

### 2.2 Error Fingerprinting Within the 64 KiB Log Cap & Strict Log Privacy
- Mobile toolchain failures (Gradle, Kotlin/Java, Xcode/Swift, Flutter/Dart, CocoaPods, Fastlane) reliably print their fatal error diagnostics near the end of the failing `BuildAction` output—well inside Codemagic's **64 KiB** (`65,536`-byte) tail window.
- Processing the 64 KiB `BuildActionLog.text` **ephemerally in RAM** satisfies both deterministic SHA-256 fingerprinting and strict secret hygiene: raw logs are never written to SQLite, and optional diagnostic excerpts (`<= 1 KiB`) are scrubbed of secret tokens and auto-expired after 14 days.
- When `BuildActionLog.state` is `missing`, `too_large`, or `unavailable` (or root errors occur >64 KiB above verbose teardown output), Tier-1 structural hashing (`action.type | action.name | normalized(failure_message)`) paired with `max_consecutive_failures` ($M$) guarantees bounded failure containment.

### 2.3 Preventing Direct Automatic Trigger Bypass & Drift Limits
- **Verified Onboarding Mechanism**: Omitting `triggering:` / `events:` in `codemagic.yaml` (and unchecking UI triggers in Workflow Editor) disables all native automatic webhook builds, while Codemagic's official Builds API confirms that `POST /api/v3/apps/{app_id}/builds` ignores YAML/UI trigger filters (**[VERIFIED FACT]**). Keeping the Codemagic GitHub App installed provides repository clone access without triggering builds.
- **Why Personal-Account Drift Reconciliation Is Best-Effort**: Because OpenAPI v3 lacks both a `trigger_source` field and a `/user/builds` list endpoint, Personal accounts only expose `last_build_id` per app (`GET /api/v3/apps/{app_id}`). Background drift scanners are therefore deferred to **Post-MVP** and documented strictly as best-effort on Personal accounts.

### 2.4 Zero-Cost Local Verification Without Credentials
- Wrapping Codemagic's 4 MVP read/start endpoints behind a minimal Go `BuildProvider` interface allows a deterministic `MockBuildProvider` to simulate real status progressions, post-`202` `404`s, noisy 64 KiB failure logs, `429`/`503` backoffs, and ambiguous `StartBuild` timeouts completely offline at **\$0 cost** (see [`demo-strategy.md`](./demo-strategy.md)).

---

## 3. Operational Assumptions (`[ASSUMPTION]`)

1. **Direct Trigger Removal** *(Live Mode Only)*: Target workflows in `codemagic.yaml` omit `triggering:` (and UI workflows have automatic triggers unchecked), and any direct `https://api.codemagic.io/hooks/<appId>` webhook in GitHub is removed so GitHub delivers `push` webhooks solely to BuildGuard.
2. **Repository Clone Access Retained** *(Live Mode Only)*: Codemagic retains read access to the GitHub repository so API-started builds can clone the target branch.
3. **Aligned `max_build_duration`**: Operators configure `max_reservation_minutes` in BuildGuard to be $\ge$ the workflow's `max_build_duration` in Codemagic (default 60 min; 30–120 min standard / 180 min Enterprise **[VERIFIED FACT]**).
4. **Single-Instance Local Disk**: In SQLite MVP mode, a single BuildGuard process owns the local `./data/buildguard.db` WAL file ([ADR 002](./adr/002-sqlite-single-instance-persistence.md)).

---

## 4. Two-Stage Feasibility Gate

### Stage A — Architecture & Documentation Gate (Complete)
- [x] Every MVP external endpoint, request parameter, status enum, and rate-limit header verified against Codemagic OpenAPI v3.0 and GitHub REST/Webhook docs ([`api-contracts.md`](./api-contracts.md)).
- [x] Branch-only build-start constraint mitigated via single-flight serialization, coalescing, pre-dispatch re-evaluation, and `commit.hash` reconciliation.
- [x] Non-idempotent `POST /api/v3/apps/{app_id}/builds` crash window mitigated via worker leases, `DISPATCH_UNCERTAIN` halt state, and retained reservations (zero blind retries).
- [x] Invoice-cap overclaims removed; conservative `max_build_duration` reservations separated from estimated billable usage and raw compute utilization.
- [x] Zero-cost offline reproduction path established via embedded SQLite WAL + `MockBuildProvider` + local signed webhook simulator.

### Stage B — Optional Authorized Sandbox Verification Gate (Phase 5 — Zero Billing Risk)
> **Safety Rule**: Default development, automated CI, and benchmark verification run 100% against `MockBuildProvider` at zero cost. Live Stage B checks are **strictly optional**, require explicit user authorization (`BUILDGUARD_ALLOW_LIVE_CODEMAGIC=true`), never enable paid billing or attach a credit card, and cap dispatches to `<= 3` minimal free-tier runs.

- [ ] **FG-01**: Confirm `BuildStart.labels` round-trips `["managed-by:buildguard", "bg:<id>"]` on `GET /api/v3/builds/{id}`.
- [ ] **FG-02**: Observe post-`202` `GET /api/v3/builds/{id}` visibility delay and confirm `120s` transient-`404` grace handling.
- [ ] **FG-03**: Confirm `GET /api/v3/builds/{id}/actions?status=failed` and `/actions/{action_id}/log?max_bytes=65536` (`pending → available`) on a 1-second `exit 1` script.
- [ ] **FG-04**: Confirm `Build.commit.hash` nullability fallback when a build terminates before `fetching`.
