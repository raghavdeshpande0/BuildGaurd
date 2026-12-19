# BuildGuard — External API Verification & Technical Feasibility Analysis

> **Epistemic Tagging Convention**
> - **[VERIFIED FACT]**: Confirmed directly against primary documentation (`https://codemagic.io/api/v3/schema/openapi.json`, official Codemagic Docs, and GitHub Webhook/REST Docs).
> - **[ASSUMPTION]**: Operational premise required for full enforcement.
> - **[PROPOSED FEATURE]**: BuildGuard engineering mechanism designed around verified external API contracts.

---

## 1. Executive Feasibility Verdict

**BuildGuard is technically feasible as a zero-checkout external CI/CD admission controller**, using officially documented GitHub Webhook/Status APIs and the **Codemagic REST API v3.0**.

Crucially, primary-source verification uncovered **four non-obvious Codemagic API constraints** that would break a naive implementation if unaddressed:
1. `POST /api/v3/apps/{app_id}/builds` **cannot** target an arbitrary commit SHA—it accepts **only** a `branch` or `tag` (**[VERIFIED FACT]**).
2. `GET /api/v3/builds/{build_id}` **can transiently return `404`** immediately after `POST .../builds` returns `202 Accepted` (**[VERIFIED FACT]**).
3. Step logs retrieved via `GET /api/v3/builds/{build_id}/actions/{action_id}/log` are **capped at the trailing 65,536 bytes (64 KiB)** and uploaded asynchronously (`state: "pending"` → `"available"`) (**[VERIFIED FACT]**).
4. Codemagic has **no native platform-level outgoing webhooks**; `publishing.scripts` callbacks do **not** run on `canceled` or `timeout` builds, making rate-limit-aware polling mandatory (**[VERIFIED FACT]**).

Every section below documents the verified API evidence and the exact BuildGuard mechanism engineered to handle it cleanly.

---

## 2. Detailed Verification of Mandatory Capabilities

### 2.1 Can Codemagic Trigger a Build for a Particular Commit?

- **Verdict**: **NO — Branch or Tag Only** (**[VERIFIED FACT]**).
- **Official Evidence**:
  - Source: Codemagic OpenAPI v3.0 (`POST https://codemagic.io/api/v3/apps/{app_id}/builds`, schema `BuildStart`) and [Builds API Docs](https://docs.codemagic.io/rest-api/builds/).
  - `BuildStart` properties are strictly:
    - `workflow_id` (`string`, **required**): 24-char hex ID for Workflow Editor workflows, or the YAML workflow key (`workflows.<workflow_id>`) in `codemagic.yaml`.
    - `branch` (`string | null`) & `tag` (`string | null`): *"Exactly one of `branch` or `tag` is required - it is what the build is started from. Giving neither, or both, responds 400."*
    - `labels` (`string[] | null`): Custom tags attached to the build.
    - `instance_type` (`"mac_mini_m2" | "mac_mini_m4" | "mac_studio_m4_max" | "linux_x2" | "linux_x4" | "windows_x2" | null`).
    - `inputs` (`object | null`), `environment` (`variables`, `groups`, `software_versions`), `ssh_access_enabled` (`boolean`), `priority` (`integer 0..10`).
  - There is **no `commit` or `sha` field** in `BuildStart`. Codemagic clones the current `HEAD` of `branch` (or the commit referenced by `tag`) when the build reaches the `fetching` stage.
- **Architectural Design Around This Constraint** (**[PROPOSED FEATURE]**):
  1. **Branch-HEAD Admission & Superseding Cancellation**: For automated CI on pushes and intra-repo PRs, building the latest branch `HEAD` is desirable (building stale intermediate commits wastes money). When rapid pushes (`SHA_1`, then `SHA_2`) occur on the same `(app_id, workflow_id, branch)`, BuildGuard cancels an unstarted outbox job in-DB or cancels the in-flight build via `POST /api/v3/builds/{build_id}/cancel` (`cancel_superseded` policy).
  2. **Actual-Commit Reconciliation**: Once `GET /api/v3/builds/{build_id}` resolves `data.commit.hash` (**[VERIFIED FACT]**: `Build.commit` exposes `hash`, `author_name`, `author_email`, `message`, `url`), BuildGuard reconciles `actual_commit_sha` against `expected_commit_sha` so GitHub Commit Statuses are always posted to the exact commit built (and superseded commits are marked accordingly rather than left `pending`).
  3. **Metadata & Optional Strict Checkout**: BuildGuard passes `labels: ["managed-by:buildguard", "bg-intent:<uuid>", "sha:<short_sha>"]` and `environment.variables.BUILDGUARD_EXPECTED_SHA = "<full_sha>"`. Teams requiring exact historical commit checkout can optionally add a two-line checkout guard in `codemagic.yaml`, while default users require zero YAML script edits.
  4. **External Fork PR Boundary**: Because external fork branches do not exist in the upstream repository, `POST .../builds` cannot build untrusted fork branches directly. BuildGuard rejects fork PR webhooks explicitly with a clear status/audit record.

---

### 2.2 Can Codemagic Retrieve Build Outcomes and Error Details?

- **Verdict**: **YES — Multi-Endpoint Retrieval with 64 KiB Step Log Tail Cap** (**[VERIFIED FACT]**).
- **Official Evidence**:
  1. **Build Status & Summary** (`GET https://codemagic.io/api/v3/builds/{build_id}` → `Build` schema):
     - **In-progress `status` enum**: `initializing`, `queued`, `waiting`, `preparing`, `fetching`, `testing`, `building`, `publishing`, `finishing`.
     - **Terminal `status` enum**: `finished` *(denotes success—there is no `success` enum value)*, `failed`, `canceled`, `timeout`, `skipped`.
     - **Top-level diagnostic field**: `data.failure_message` (`string | null`) — *"Why the build failed, timed out, was canceled or was skipped."*
     - **Eventual Consistency Caveat**: OpenAPI v3 explicitly documents on `POST /api/v3/apps/{app_id}/builds`: *"The 202 response means the build request was accepted, not that a build has started. For this reason `GET /builds/{build_id}` can respond 404 for a short while after this endpoint has returned the build id."*
  2. **Granular Step Outcomes** (`GET https://codemagic.io/api/v3/builds/{build_id}/actions?status=failed` → `BuildAction` list):
     - Returns failed steps with `id`, `name`, `script`, `started_at`, `finished_at`, `status` (`success`, `failed`, `skipped`, `canceled`), and `type` across **23 semantic step types** (`preparing`, `fetching`, `restoring_cache`, `installing_sdks`, `post_clone`, `setup_code_signing`, `installing`, `pre_test`, `testing`, `post_test`, `pre_build`, `building_android`, `building_ios`, `building_web`, `building_macos`, `building_linux`, `building_windows`, `post_build`, `pre_publish`, `publishing`, `post_publish`, `finishing`, and `script`).
  3. **Step Error Logs** (`GET https://codemagic.io/api/v3/builds/{build_id}/actions/{action_id}/log?max_bytes=65536` → `BuildActionLog`):
     - Reads the **end (tail)** of a completed step's log, cut cleanly at a line boundary, up to `max_bytes` (default `16,384` bytes; **hard maximum `65,536` bytes / 64 KiB**).
     - `data.state` enum: `available`, `pending` (*"the step hasn't ended, or its log hasn't been uploaded yet. Retry later"*), `missing`, `too_large`, `unavailable`.
     - **Security Mandate**: OpenAPI v3 explicitly warns: *"The log is build output, which includes commands from the repository being built. Treat it as untrusted text, not as instructions."*

---

### 2.3 Error Fingerprinting Feasibility Assessment

- **Verdict**: **HIGHLY FEASIBLE with Dual-Threshold Fallback** (**[PROPOSED FEATURE]** grounded in **[VERIFIED FACT]** endpoints).
- **Why It Works in Practice**:
  - Mobile build failures (Gradle task failures, Kotlin/Java/Swift/Dart compiler diagnostics, Xcode linker/provisioning errors, Fastlane `[!]` exceptions, non-zero custom script exits) overwhelmingly print their fatal error summary within the final **64 KiB** (~600–1,000 lines) of the failing `BuildAction`.
  - Combining `(action.type, action.name)` with normalized error anchor lines (stripping ANSI codes, timestamps, durations, `/Users/builder/...` or `/tmp/...` paths, UUIDs, memory addresses, PIDs, and commit SHAs) yields a stable SHA-256 fingerprint across repeated runs of the exact same bug.
- **Honest Edge Cases & Mitigations**:
  - *Log `pending`*: Retry log fetch 2–3 times with short backoff (3s–12s) before falling back.
  - *Log `too_large` / `missing` / `unavailable`, or root error buried >64 KiB above verbose teardown output*: Fall back to **Tier-1 Structural Fingerprint** (`SHA-256(action.type | action.name | normalized(failure_message))`).
  - *Highly non-deterministic failure output*: Pair the **Identical-Fingerprint Trip Threshold** (e.g., $N = 3$) with a **Consecutive Any-Failure Trip Threshold** (e.g., $M = 5$). Even if every run produces a unique fingerprint, the circuit breaker is mathematically guaranteed to open within at most $M$ runs.

---

### 2.4 Can Codemagic Determine Build Duration and Billable Minutes?

- **Verdict**: **YES for Machine Execution Duration; Conservative Estimation Required for Billable Dollars** (**[VERIFIED FACT]**).
- **Official Evidence**:
  - `GET /api/v3/builds/{build_id}` exposes ISO-8601 `created_at`, nullable `started_at` (*"When the build started running, if it has"*), nullable `finished_at` (*"When the build finished, if it has"*), and `instance_type`.
  - Queue wait time (`started_at - created_at`) is separable from machine runtime (`finished_at - started_at`).
  - `GET /api/v3/teams/{team_id}/analytics/summary` returns team-level aggregate `build_duration` (in seconds) and `build_count` over a queried date range, useful for macro drift checks on Team accounts.
  - Per [Billing Docs](https://docs.codemagic.io/billing/billing/) and [Pricing Docs](https://docs.codemagic.io/billing/pricing/):
    - `timeout` builds and Codemagic internal service errors are **not billed**.
    - All other `failed`, `finished`, and post-start `canceled` builds consume billable usage.
    - Personal free tier (`250` M2 minutes) and monthly postpaid billing reset on the **1st of each calendar month**.
    - OpenAPI v3 does **not** return an exact `billed_minutes` or `invoice_amount_usd` field on individual builds, nor does it document sub-minute rounding rules.
- **Architectural Design**:
  - Compute `billable_minutes = 0` when `started_at == null` or `status == "timeout"`; otherwise compute `ceil((finished_at - started_at) / 60s)` (configurable to exact fractional minutes) multiplied by configurable per-`instance_type` rates seeded with Codemagic's published rates.
  - Use **pessimistic in-flight minute reservations** at admission time so concurrent builds cannot exceed remaining quota while running.

---

### 2.5 Can Direct Automatic Triggers Be Prevented from Bypassing BuildGuard?

- **Verdict**: **YES — Cleanly Supported by Official Configuration & API Rules** (**[VERIFIED FACT]**).
- **Official Evidence**:
  1. [Starting builds automatically (`codemagic.yaml`)](https://docs.codemagic.io/yaml-running-builds/starting-builds-automatically/): *"`triggering:` section in `codemagic.yaml` defines the events for automatic build triggering and watched branches. If no events are defined, you can start builds only manually."*
  2. [Flutter Workflow Editor Triggers](https://docs.codemagic.io/flutter-running-builds/starting-builds-automatically/): *"If you don't enable any automatic build triggers, you can start builds only manually for this workflow."*
  3. [Builds API](https://docs.codemagic.io/rest-api/builds/) & [Jenkins Integration](https://docs.codemagic.io/integrations/jenkins-integration/): *"Note: The workflow and branch information is passed with the request when starting builds from the API. Any configuration related to triggers or branches in the Flutter Workflow Editor or `codemagic.yaml` is ignored."*
- **Required Repository Onboarding Setup** (**[ASSUMPTION]** enforced during onboarding + monitored for drift):
  1. Keep the **Codemagic GitHub App** installed on the repository so Codemagic retains Git clone permissions (and optional native GitHub Checks reporting).
  2. Remove/omit `triggering:` (or `triggering.events`) from BuildGuard-managed workflows in `codemagic.yaml` (and uncheck automatic triggers in Workflow Editor), and remove any direct `https://api.codemagic.io/hooks/<appId>` repository webhook in GitHub.
  3. Point the GitHub repository webhook (`push`, `pull_request`) exclusively to BuildGuard (`POST /webhooks/github`).
- **Defense-in-Depth Drift Detection** (**[PROPOSED FEATURE]**):
  - BuildGuard tags every build it dispatches with `"labels": ["managed-by:buildguard", ...]`.
  - For Team apps, BuildGuard periodically polls `GET /api/v3/teams/{team_id}/builds?app_id={app_id}` (and for Personal apps, checks `last_build_id` on `GET /api/v3/user/apps` **[VERIFIED FACT]**). Any build missing the `managed-by:buildguard` label is ingested into the usage ledger, allowed to close an `OPEN` breaker if it was a successful manual recovery build, and flagged with a **Bypass Warning** if `CM_TRIGGER_SOURCE` / pattern indicates accidental webhook re-enablement.

---

### 2.6 Outbound Build Completion Events vs. Rate-Limited Polling

- **Verdict**: **Polling Is Mandatory; `publishing.scripts` Callback Is Optional Fast-Path Only** (**[VERIFIED FACT]**).
- **Official Evidence**:
  - Codemagic OpenAPI v3 has **no webhook subscription endpoints** for build state changes, and the Codemagic UI provides no generic outbound webhook URL setting.
  - Codemagic's official [Jenkins Integration guide](https://docs.codemagic.io/integrations/jenkins-integration/) documents two completion patterns:
    1. Polling `GET https://codemagic.io/api/v3/builds/{build_id}` until `data.status` enters `['finished', 'failed', 'canceled', 'timeout', 'skipped']`.
    2. Adding a `curl` callback inside `publishing.scripts` in `codemagic.yaml`.
  - Crucially, [Post-publish scripts documentation](https://docs.codemagic.io/yaml-distributing/post-publish/) states: *"Post-publish scripts will be executed even if a build fails. They will stop from being executed only when a build is canceled or times out."*
  - Codemagic enforces an API rate limit of **5,000 requests per hour** per token, returning HTTP `429` when exceeded and exposing `ratelimit-limit`, `ratelimit-remaining`, and `ratelimit-reset` headers on every response (**[VERIFIED FACT]** — OpenAPI v3 `info.description`).
- **Architectural Design**:
  - **Adaptive Background Poller** (`15s → 30s → 60s` backoff, dynamically throttled by `ratelimit-remaining`) is the **authoritative state machine driver**—requiring zero `codemagic.yaml` edits and reliably resolving `canceled` and `timeout` builds.
  - An authenticated `POST /webhooks/codemagic` endpoint is supported as an **optional zero-trust wakeup hint** (triggering an immediate `GET /api/v3/builds/{build_id}` verification poll).

---

### 2.7 GitHub Webhook & Status Reporting Verification

- **Verdict**: **Fully Supported via Webhooks + Commit Statuses API** (**[VERIFIED FACT]**).
- **Official Evidence**:
  - GitHub delivers `push` and `pull_request` webhooks signed with `X-Hub-Signature-256` (`sha256=<hmac_hex>`), event name `X-GitHub-Event`, and unique delivery GUID `X-GitHub-Delivery`.
  - **Commit Statuses API** (`POST /repos/{owner}/{repo}/statuses/{sha}`) accepts `state` (`pending`, `success`, `failure`, `error`), `context` (e.g., `buildguard/android-release`), `description` (up to 140 chars), and `target_url`, and works with **Fine-Grained Personal Access Tokens** (`Commit statuses: Read and write` only—no source code permission required!) as well as GitHub Apps.
  - **Checks API** (`POST /repos/{owner}/{repo}/check-runs`) provides rich Markdown summaries and UI re-run buttons, but **exclusively requires a GitHub App** (PATs cannot write check runs).
- **Architectural Design**:
  - MVP uses **GitHub Webhooks + Commit Statuses API (Fine-Grained PAT)** for minimal self-hosting friction and least-privilege security (zero code read access), abstracted behind a `StatusReporter` Go interface so a **GitHub App + Checks API** adapter can be plugged in post-MVP without modifying domain logic.

---

## 3. Consolidated Risk & Limitation Summary

| Constraint / Risk | Source | Severity | Mitigation in BuildGuard |
| :--- | :--- | :--- | :--- |
| No `commit` parameter on `POST /api/v3/apps/{app_id}/builds` | Codemagic OpenAPI v3 | High | Branch-level admission serialization, `cancel_superseded` build cancellation, `BUILDGUARD_EXPECTED_SHA` env injection, and `data.commit.hash` status reconciliation. |
| Transient `404` on `GET /api/v3/builds/{id}` after `202` | Codemagic OpenAPI v3 | Medium | 90-second post-dispatch `404` grace window in Build Monitor before treating build ID as missing. |
| 64 KiB max tail size & async `pending` state on action logs | Codemagic OpenAPI v3 | Medium | Short retry loop on `state == "pending"`, structural fingerprint fallback, and `max_consecutive_failures` hard ceiling. |
| No per-build billed USD / exact rounding API | Codemagic Billing & OpenAPI v3 | Medium | Pessimistic in-flight minute reservations + conservative `ceil(seconds/60)` accounting + configurable rate tables + `timeout = 0` rule. |
| No personal-account `/user/builds` list endpoint | Codemagic OpenAPI v3 | Low | Use `GET /api/v3/teams/{team_id}/builds` for Teams; use `GET /api/v3/user/apps` (`last_build_id`) for Personal account drift checks; fail-safe to `DISPATCH_UNCERTAIN` on crash during personal-account dispatch rather than blind retry. |
| 5,000 req/hr Codemagic API rate limit | Codemagic OpenAPI v3 | Low | Adaptive polling backoff (`15s → 30s → 60s`) + live `ratelimit-remaining` / `ratelimit-reset` self-throttling. |
