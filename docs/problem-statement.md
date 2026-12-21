# BuildGuard — Problem Statement & Project Scope

> **Epistemic Classification Legend**
> - **[VERIFIED FACT]**: Confirmed directly against public official documentation (`https://codemagic.io/api/v3/schema/openapi.json`, Codemagic Docs, GitHub Webhook/REST Docs, or Discussion `#3541`).
> - **[REQUIRES INTEGRATION VERIFICATION]**: Runtime behavior not fully specified in public schemas that must be validated in an authenticated non-billable/sandbox integration test.
> - **[ASSUMPTION]**: Operational precondition that must be configured and maintained by the repository/account owner.
> - **[PROPOSED FEATURE]**: Capability engineered within BuildGuard.

---

## 1. Origin: The Codemagic Billing Incident (`discussions/3541`)

BuildGuard addresses a production cost and reliability failure mode documented in [Codemagic GitHub Discussion #3541](https://github.com/orgs/codemagic-ci-cd/discussions/3541) (**[VERIFIED FACT]**):

- **Incident Summary**: A team configured a `push` trigger on a new Android workflow containing a one-line Gradle error. For **eight consecutive days**, every `git push` triggered a `Mac mini M2` build that failed on the exact same line with the exact same error. Every failed attempt consumed paid machine minutes, resulting in an unexpected **\$180** charge notification.
- **`when: changeset` Cold-Start Blind Spot**: Codemagic Support confirmed—matching official documentation ([Starting builds automatically](https://docs.codemagic.io/yaml-running-builds/starting-builds-automatically/))—that **`when: changeset` requires at least one prior successful build on that workflow before subsequent builds can be skipped** (**[VERIFIED FACT]**). On a new or never-green workflow, `changeset` provides zero protection.
- **Billable Failed Builds**: Official Codemagic billing documentation ([Billing](https://docs.codemagic.io/billing/billing/)) states: *"Builds that time out or fail because of a Codemagic service error will not count towards billing usage. Builds that fail for any other reason will count towards billing usage"* (**[VERIFIED FACT]**).
- **Platform Guardrail Gaps**:
  1. **No user-configurable spend or build-minute cap** on pay-as-you-go accounts (**[VERIFIED FACT]**).
  2. **No automatic circuit breaker** to pause a workflow failing consecutively or identically (**[VERIFIED FACT]**).
  3. **No default failure or usage notifications** unless explicitly configured by the team (**[VERIFIED FACT]**).

---

## 2. Structural Problem: Open-Loop CI Triggering

Standard Git-to-CI webhook pipelines are **stateless and open-loop**: every branch push independently spawns compute regardless of active builds on that branch, historical build failures, or cumulative monthly machine time.

On metered mobile CI/CD runners, open-loop triggering creates three operational hazards:

1. **Direct Metered Overage Exposure** (**[VERIFIED FACT]** — [Codemagic Pricing](https://docs.codemagic.io/billing/pricing/)):
   - Personal accounts receive **250 free minutes/month** only on `macOS (M2)` VMs (resetting on the **1st of each month**; 0 free minutes on Linux/Windows or Team pay-as-you-go plans).
   - Metered pay-as-you-go rates are **\$0.095/min** (`macOS M2`), **\$0.114/min** (`macOS M4`), and **\$0.045/min** (`Linux X2` and `Windows`).
2. **Deterministic Failure Amplification**: Compiler, Gradle/Xcode configuration, dependency, and code-signing errors are deterministic—re-running 40 pushes against a broken build script yields zero new diagnostic signal after the first 2–3 identical failures.
3. **Concurrency Slot Starvation**: Even on Fixed Annual plans with unlimited minutes (\$3,990–\$5,400/year), teams default to **3 concurrent build machines** (extra slots cost **\$49/month** PAYG or **\$1,500–\$1,800/year** Annual) (**[VERIFIED FACT]**). Overlapping or looping failed builds consume scarce compute slots and delay healthy branches.

---

## 3. Existing Mechanisms and Their Limitations

| Existing Control | Verified Behavior **[VERIFIED FACT]** | Why It Fails as an Admission Controller |
| :--- | :--- | :--- |
| **Codemagic `when: changeset`** | Skips builds if watched files did not change *since the last successful build*; always runs if `codemagic.yaml` changed. | **Inactive on never-green workflows**; still starts a build and clones sources before terminating as `skipped`; has no memory of failures or cumulative usage. |
| **Codemagic `when: condition`** | Evaluates boolean expressions over `env.*` and current webhook `event.*` *after cloning the repository*. | Stateless—cannot inspect prior build outcomes, error fingerprints, or cumulative machine minutes. |
| **`[skip ci]` / `[ci skip]`** | Commit-message directive skipping automatic triggers. | Relies on manual human discipline per commit; ineffective when developers push normally while unaware a workflow is failing. |
| **`cancel_previous_builds: true`** | Cancels queued/running webhook builds on the same branch when a newer commit arrives. | Only cancels *overlapping* builds; sequential pushes spaced 10–30 minutes apart over days each run to failure and incur full charges. |
| **`max_build_duration` (30–120 min)** | Terminates a single hung build (`timeout` builds are unbilled). | Bounds *single-build* runtime, not *cumulative* runtime across dozens of fast-failing 4-minute builds. |
| **Custom GitHub Actions Wrapper** | Runs a GitHub Action workflow to call Codemagic's REST API. | Consumes paid GitHub Actions minutes on private repos and lacks ACID persistent state for single-flight coalescing, conservative reservations, and crash-safe dispatch tracking. |

---

## 4. Project Objectives & Honest Guarantees

**BuildGuard** acts as an **external, stateful CI/CD admission controller** between GitHub and Codemagic (**[PROPOSED FEATURE]**), runnable locally in zero-cost Mock Mode or connected to Codemagic's REST API v3:

1. **Single-Flight Branch Serialization & Coalescing**: Enforce at most **one active build per `(workflow, branch)`** by default, coalescing burst pushes while a build is active into a single pending candidate and re-evaluating policies immediately before dispatch so failure thresholds are strictly honored sequentially.
2. **Persistent Failure Containment**: Trip a database-backed circuit breaker per `(workflow, branch)` upon repeated identical error fingerprints or consecutive application failures, and recover safely via a commit-aware `HALF_OPEN` probe after exponential cooldown.
3. **Estimated Usage Protection (Not Invoice-Level Spend Guarantees)**:
   - Enforce configurable daily and monthly machine-minute and estimated-USD guardrails using **conservative maximum-duration reservations** (`max_build_duration`) while builds are active.
   - Track **raw compute utilization** separately from **estimated billable usage**.
   - *Explicit Non-Guarantee*: Because Codemagic does not expose an external billing/invoice API, sub-minute rounding rules, taxes, credits, or subscription concurrency fees (**[VERIFIED FACT]**), BuildGuard provides **operational usage protection based on conservative estimates**, never a legally or financially exact Stripe invoice cap.
4. **Ordered Developer Feedback & Safe Adoption**: Publish monotonically ordered GitHub Commit Statuses explaining every admitted, coalesced, or blocked commit, and support **dry-run mode** so teams can validate policies safely before enabling blocking enforcement.
5. **Fail-Closed Dispatch Integrity & Zero-Cost Reproducibility**: Never blindly retry ambiguous build-creation requests, and provide a deterministic local mock provider + signed webhook simulator so any engineer can verify the solution at zero monetary cost.

---

## 5. Target Users and Core Use Cases

### 5.1 Target Users
- **Indie Mobile Developers & Bootstrapped Startups** *(Personal Free + Overage / Team PAYG)*: Seeking automated protection against multi-day failure loops and unexpected overage bills on macOS M2/M4 runners.
- **Small-to-Midsize Mobile Teams (5–50 Engineers)** *(Team PAYG & Fixed Annual Plans)*: Requiring branch-isolated failure containment and protection against concurrency-slot starvation across active branches.
- **Platform / DevEx Engineers & Technical Reviewers**: Evaluating practical reliability engineering via self-hosted CI guardrails, structured audit logs, dry-run validation, and reproducible simulation benchmarks.

### 5.2 Core MVP Use Cases
- **UC-1 — Sequential Single-Flight & Burst Coalescing**: Four rapid pushes (`C1..C4`) arrive on `feat/auth`. `C1` is admitted and dispatched; `C2` and `C3` are coalesced and superseded in BuildGuard's pending slot; when `C1` finishes, `C4` undergoes fresh policy re-evaluation before dispatch (blocking `C4` immediately if `C1` just tripped the breaker).
- **UC-2 — Identical Failure Circuit Trip**: Three sequential builds on `feat/gradle` fail with the same normalized Gradle error fingerprint. BuildGuard opens the circuit for `(android-ci, branch:feat/gradle)` and blocks subsequent pushes at zero Codemagic cost, posting a GitHub `failure` status.
- **UC-3 — Controlled `HALF_OPEN` Recovery**: After cooldown expires, a push with a **new commit SHA** transitions the breaker to `HALF_OPEN` and dispatches that single build (`finished` → `CLOSED`; `application-failed` → `OPEN` with doubled cooldown).
- **UC-4 — Conservative Usage Budget Cutoff**: With 45 estimated billable minutes remaining in a 250-minute monthly budget and a workflow `max_build_duration` of 60 minutes, BuildGuard blocks automated admission because a 60-minute conservative reservation would risk exceeding the monthly budget cap.
- **UC-5 — Dry-Run Rollout & Outage Recovery**: An operator onboards a workflow in `dry_run` mode to inspect `would_have_blocked` metrics and audit logs before switching to `enforcing`, and uses GitHub webhook redelivery or the Admin manual-trigger API to recover cleanly after maintenance.

---

## 6. Project Scope: MVP vs. Post-MVP Boundaries

### 6.1 Focused MVP Scope
1. **Push-Triggered Branch Workflows**: GitHub `push` webhooks for configured branch patterns (`[skip ci]`, branch-deletion, and stale-push filtering).
2. **Default Single-Flight Dispatch & Coalescing**: Strictly 1 active build and at most 1 pending coalesced candidate per `(workflow, branch)`, with pre-dispatch policy re-evaluation and lease-protected SQLite `dispatch_jobs`.
3. **Persistent Circuit Breakers**: Per-`(workflow, branch)` `CLOSED`/`OPEN`/`HALF_OPEN` state machine stored in embedded SQLite WAL across restarts, with dual thresholds and 6-way outcome handling.
4. **Failure Fingerprinting**: Ephemeral in-memory normalization of failed `/actions` + 64 KiB `/log` tail with secret redaction and structural fallback.
5. **Estimated Usage Protection**: Daily/monthly UTC budgets using conservative `max_build_duration` reservations, separating raw compute utilization from estimated billable usage.
6. **Pluggable Mock/Live Build Provider & Ordered Statuses**: Default zero-cost `MockBuildProvider` + local webhook simulator, optional safety-gated `CodemagicHTTPProvider`, and monotonically sequenced (`status_seq`) GitHub Commit Statuses.
7. **Basic Operator Controls, Dry-Run & Metrics**: Internal RBAC Admin API (`viewer`/`operator`), `observe_only` and `shadow_dispatch` dry-run modes, structured `log/slog` + `audit_events`, `/healthz`, `/readyz`, and plain-text `/metrics`.

### 6.2 Post-MVP Roadmap (Deferred)
- Multi-replica PostgreSQL storage adapter implementing `internal/store.Repository`.
- `pull_request` and tag-release triggers, mid-build `cancel_superseded` preemption, and branch-priority budget percentage carving.
- Optional `POST /webhooks/codemagic` `publishing.scripts` fast-path wakeup endpoint and background account-drift reconcilers.
- Cross-branch workflow-wide systemic failure correlation, GitHub App + Checks API (`/check-runs`), GitLab/Bitbucket adapters, and Web UI / CLI tooling.

### 6.3 Strict Non-Goals
- Cloning source code or executing build steps inside BuildGuard.
- Providing legally/financially exact invoice caps or replacing Codemagic billing dashboards.
- Building untrusted external fork branches.

*(For formal requirements, testable pass/fail criteria, and benchmark methodology, see [`requirements.md`](./requirements.md), [`acceptance-criteria.md`](./acceptance-criteria.md), and [`demo-strategy.md`](./demo-strategy.md).)*
