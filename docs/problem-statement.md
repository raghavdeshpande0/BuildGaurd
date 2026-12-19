# BuildGuard — Problem Statement & Project Scope

> **Epistemic Tagging Convention**
> - **[VERIFIED FACT]**: Directly verified from official Codemagic/GitHub documentation, the Codemagic OpenAPI v3.0 specification, or the original incident report.
> - **[ASSUMPTION]**: Operational or environmental premise requiring operator adherence.
> - **[PROPOSED FEATURE]**: Capability introduced by BuildGuard.

---

## 1. Origin: The Codemagic Billing Incident (`discussions/3541`)

BuildGuard is motivated by a documented production failure mode reported in [Codemagic GitHub Discussion #3541](https://github.com/orgs/codemagic-ci-cd/discussions/3541) (**[VERIFIED FACT]**):

- **What Happened**: An engineering team added a `push` trigger to a new Android workflow in `codemagic.yaml` containing a one-line Gradle error. Over **eight days**, every `git push` triggered a `Mac mini M2` build that failed at the exact same line with the exact same error. None of the builds produced artifacts, yet every run consumed billable machine minutes—resulting in an unexpected **\$180** charge notification.
- **Why Native Skip Filters Did Not Trigger**: The user relied on `when: changeset`, which Codemagic documentation presents as a way to skip unnecessary builds. Codemagic Support confirmed—matching the official documentation ([Starting builds automatically](https://docs.codemagic.io/yaml-running-builds/starting-builds-automatically/))—that **`when: changeset` requires at least one prior successful build on that workflow before any subsequent builds can be skipped** (**[VERIFIED FACT]**). Because the new workflow had never turned green, `changeset` did nothing.
- **Why Failed Builds Were Billed**: Per official Codemagic billing rules ([Billing](https://docs.codemagic.io/billing/billing/)), *"Builds that time out or fail because of a Codemagic service error will not count towards billing usage. Builds that fail for any other reason will count towards billing usage"* (**[VERIFIED FACT]**).
- **Missing Platform Guardrails**:
  1. **No user-configurable spend or minute cap** on pay-as-you-go accounts (**[VERIFIED FACT]**).
  2. **No automatic circuit breaker** to pause a workflow that fails identically $N$ times in a row (**[VERIFIED FACT]**).
  3. **No default failure or spend-threshold notifications** unless explicitly wired up per workflow (**[VERIFIED FACT]**).

---

## 2. Structural Root Cause: Open-Loop CI/CD Triggering

Standard repository-to-CI integrations operate as **stateless, open-loop pipelines**:

```text
git push / PR update ──► Git Webhook ──► Provision Paid Build VM (Unconditional)
```

Neither GitHub webhooks nor Codemagic's native trigger engine evaluate **historical build health** or **cumulative resource consumption** before allocating a VM. On mobile CI/CD infrastructure, this open-loop model carries disproportionate cost and capacity risk:

1. **High Per-Minute Compute Cost** (**[VERIFIED FACT]** — [Codemagic Pricing](https://docs.codemagic.io/billing/pricing/)):
   - Personal accounts receive **250 free minutes/month** only on `macOS (M2)` VMs (resetting on the **1st of each month**; 0 free minutes on Linux/Windows or Team pay-as-you-go plans).
   - Metered rates are **\$0.095/min** (`macOS M2`), **\$0.114/min** (`macOS M4`), and **\$0.045/min** (`Linux X2` and `Windows`). A 15-minute iOS/Flutter build costs ~\$1.43–\$1.71 per attempt.
2. **Deterministic Failure Loops**: Broken Gradle/CocoaPods dependencies, compiler errors, or expired code-signing certificates do not self-heal on retry. Running 50 pushes against a broken build pipeline produces zero engineering signal after the first 2–3 identical failures.
3. **Concurrency Queue Starvation**: Even on Fixed Annual plans with unlimited build minutes (\$3,990–\$5,400/year), teams default to **3 concurrent build slots**, with extra slots costing **\$49/month** (PAYG) or **\$1,500–\$1,800/year** (Annual) (**[VERIFIED FACT]**). A failing loop on an active branch starves healthy PRs and production releases waiting in the queue.

---

## 3. Existing Mechanisms and Their Limitations

| Existing Control | Verified Behavior **[VERIFIED FACT]** | Architectural Limitation |
| :--- | :--- | :--- |
| **`when: changeset` (`codemagic.yaml`)** | Skips builds if watched files did not change *since the last successful build*. Always runs if `codemagic.yaml` changed. | **Blind on never-green workflows**; also still starts a build and clones the repository before evaluating `changeset` and marking status `skipped`. Zero awareness of failure history or spend. |
| **`when: condition` (`codemagic.yaml`)** | Evaluates boolean rules over `env.*` and current webhook `event.*` *after cloning the repository*. | Purely stateless—cannot query prior build failures, error fingerprints, or monthly consumed minutes. |
| **`[skip ci]` / `[ci skip]`** | Commit message token that skips automatic webhook builds. | Requires manual developer discipline on every commit; fails when developers are unaware a parallel workflow is broken. |
| **`cancel_previous_builds: true`** | Cancels queued/running webhook builds on the same branch when a newer commit arrives. | Only mitigates overlapping rapid pushes; commits spaced 10–30 minutes apart each execute to failure and incur full charges. |
| **`max_build_duration` (30–120 min)** | Terminates individual hung builds (`timeout` builds are unbilled). | Stops *single hung builds*, not *hundreds of fast-failing builds* (e.g., a 4-minute Gradle error triggered 45 times/day). |
| **Custom GitHub Actions Pre-Gate** | Runs a GitHub Action that calls Codemagic REST API. | Consumes paid GitHub Actions runner minutes on private repos, lacks ACID persistent state for race-free quota reservations and `HALF_OPEN` single-probe locks across concurrent branches, and scatters logic across repos. |

---

## 4. Project Objectives

**BuildGuard** transforms CI triggering into a **stateful, closed-loop admission control system** positioned between GitHub and Codemagic (**[PROPOSED FEATURE]**):

1. **Prevent Repeated Failure Waste**: Automatically detect consecutive and identical build failures per `(workflow, branch/tag)` and trip a **persistent circuit breaker** before provisioning additional Codemagic VMs.
2. **Enforce Configurable Usage & Cost Budgets**: Track active and finalized build minutes against daily and monthly limits—using **pessimistic in-flight reservations** so concurrent bursts cannot overshoot caps.
3. **Guarantee Safe, Low-Cost Recovery**: Recover from `OPEN` circuits through a controlled `HALF_OPEN` single-probe state that requires cooldown expiry *and* a new commit SHA (or explicit operator override), preventing thundering-herd retries.
4. **Deliver Immediate Developer Visibility**: Publish clear, actionable status feedback directly on GitHub commits/PRs (and optional Slack/webhook channels) whenever a build is admitted, superseded, or blocked.
5. **Fail Closed Against Unintended Billing**: Guarantee that internal faults (such as database unavailability or crash recovery ambiguity) never trigger unauthorized or duplicate billable builds.

---

## 5. Target Users and Core Use Cases

### 5.1 Target Users
- **Indie Mobile Developers & Bootstrapped Teams**: Operating on Codemagic Personal Free + Overage or Team Pay-As-You-Go plans where an unnoticed failure loop causes direct personal or startup financial harm.
- **Small-to-Midsize Mobile Engineering Teams (5–50 Engineers)**: Managing multiple Flutter, iOS, Android, React Native, or KMM workflows who need per-branch blast-radius isolation and protection against concurrency-queue starvation.
- **Platform / DevEx Engineers**: Seeking a lightweight, self-hosted policy engine with REST controls, Prometheus metrics, and an immutable audit trail.

### 5.2 Core Use Cases
- **UC-1 — Identical Failure Circuit Trip**: After $N$ (e.g., 3) failures on `feat/checkout` with the same normalized Gradle/Xcode error fingerprint, BuildGuard transitions the branch breaker to `OPEN`, blocks push #4 at zero Codemagic cost, and posts a descriptive GitHub `failure` status on the commit.
- **UC-2 — Controlled `HALF_OPEN` Single-Probe Recovery**: Once the exponential cooldown elapses and the developer pushes a new fix commit, BuildGuard transitions to `HALF_OPEN` and admits **strictly one** probe build while rejecting concurrent pushes on that branch until the probe resolves (`finished` → `CLOSED`; `failed` → `OPEN` with doubled cooldown).
- **UC-3 — Tiered Monthly Budget Enforcement**: At 80% of the monthly minute/USD budget, BuildGuard sends a warning alert; at 85%, it blocks automated feature-branch builds while reserving the remaining 15% for `main` and release tags; at 100%, it enforces a hard cap unless explicitly overridden by an admin.
- **UC-4 — Rapid-Push Superseding**: When multiple pushes hit the same branch in quick succession, BuildGuard coalesces queued dispatches or cancels the superseded Codemagic build via REST API to conserve machine minutes.
- **UC-5 — Out-of-Band Fix & Operator Override**: When a failure is fixed outside Git (e.g., updating an expired Apple provisioning profile in Codemagic variables), an operator triggers an authenticated probe or breaker reset via BuildGuard's Admin API with full audit logging.

---

## 6. Project Scope and Boundaries

### 6.1 In Scope
- GitHub webhook ingestion (`push` and `pull_request` events), HMAC-SHA256 verification, idempotency, and `[skip ci]` pre-filtering.
- Persistent per-`(workflow, ref)` circuit breakers, step-log tail error fingerprinting, and pessimistic daily/monthly minute and estimated-cost budgets.
- Codemagic REST API v3 build triggering, cancellation, adaptive status polling, optional `publishing.scripts` fast-path callback handling, and team-build bypass detection.
- GitHub Commit Status reporting, Slack/webhook alerting, operator Admin REST API, Prometheus metrics, and Docker Compose self-hosting.

### 6.2 Out of Scope (Non-Goals)
- **Executing Builds or Cloning Repositories**: BuildGuard is strictly a control-plane admission proxy; it never checks out user source code or executes build commands.
- **Exact Financial Invoicing**: Because Codemagic's API does not expose exact per-build billed dollars (**[VERIFIED FACT]**), BuildGuard enforces conservative estimated minute/cost budgets rather than generating billing-grade financial statements.
- **Artifact Hosting, Signing, or Store Deployment**: Handled natively by Codemagic after admission.
- **Direct Execution of Untrusted External Fork PRs**: Outside Codemagic's branch/tag-only `POST /api/v3/apps/{app_id}/builds` API contract (**[VERIFIED FACT]**) and intentionally excluded to protect CI secrets and paid compute from untrusted public forks.
