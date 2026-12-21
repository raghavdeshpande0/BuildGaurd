# BuildGuard — Zero-Cost Mock Provider & Demonstration Strategy

BuildGuard is engineered so any reviewer can reproduce the original Codemagic failure-loop problem ([Discussion #3541](https://github.com/orgs/codemagic-ci-cd/discussions/3541)) and verify BuildGuard's protective guarantees **locally, offline, in seconds, at \$0 cost**—without creating a Codemagic account, registering a credit card, or setting up a public webhook tunnel.

---

## 1. Pluggable Build-Provider Architecture

BuildGuard decouples core admission, circuit-breaking, fingerprinting, and monitoring logic from external HTTP transport via two narrow Go interfaces:

1. **`BuildProvider`**:
   - `StartBuild(ctx, StartBuildRequest) (StartedBuild, error)`
   - `GetBuild(ctx, providerBuildID string) (BuildSnapshot, error)`
   - `GetFailedActions(ctx, providerBuildID string) ([]BuildAction, error)`
   - `GetActionLog(ctx, providerBuildID, actionID string, maxBytes int) (ActionLog, error)`
2. **`StatusReporter`**:
   - `ReportCommitStatus(ctx, CommitStatusInput) error`

### Runtime Adapter Selection
- **`mock` Mode *(Default for Development, CI Tests & Demonstrations)***:
  - Uses `MockBuildProvider` + `LocalStatusRecorder`.
  - Requires **zero external network calls** and **zero credentials**.
- **`codemagic` Mode *(Strictly Opt-In Only)***:
  - Uses `CodemagicHTTPProvider` + optional `GitHubStatusClient`.
  - **Hard Safety Interlocks**: Refuses to initialize unless `BUILDGUARD_PROVIDER=codemagic` **and** `BUILDGUARD_ALLOW_LIVE_CODEMAGIC=true` are explicitly set alongside `CODEMAGIC_API_TOKEN`, enforces a session dispatch cap (`BUILDGUARD_MAX_LIVE_DISPATCHES`, default `3`), and restricts testing strictly to an existing personal free-tier allowance (never touching billing APIs or requiring paid plans).

---

## 2. `MockBuildProvider` Simulation Capabilities

`MockBuildProvider` implements an in-process state machine faithful to Codemagic REST API v3 semantics, supporting deterministic fault and workload profiles selected via commit-message scenario tags or scripted workload files:

| Simulated Behavior | How `MockBuildProvider` Models Real Codemagic v3 Behavior | What It Verifies in BuildGuard |
| :--- | :--- | :--- |
| **1. Successful Build** | Transitions `initializing → building → finished`; populates `started_at`, `finished_at` (e.g., `8m` virtual runtime in `100ms` wall-clock time), `instance_type: "mac_mini_m2"`, and `commit.hash`. | Reservation release, estimated billable minute accounting, `HALF_OPEN → CLOSED` recovery, ordered `success` status. |
| **2. Repeated Identical Failure** | Fails in `building_android` (`Gradle Assemble`) with randomized ISO timestamps, `/Users/builder/clone/...` paths, task timings, and PIDs surrounding the *exact same* fatal Gradle error line. | Volatile-token stripping, deterministic SHA-256 fingerprint stability, circuit trip at exact threshold $N$. |
| **3. Distinct Failure Signatures** | Fails across differing steps/messages (`Compile Kotlin` type error vs. `Unit Tests` assertion failure vs. `setup_code_signing` error). | Fingerprints differ as expected, while consecutive-failure threshold $M$ still trips the circuit breaker reliably. |
| **4. Configurable Build Durations & Timeouts** | Decouples `simulated_duration_seconds` (reported via `finished_at - started_at`) from wall-clock sleep delay, including `status: "timeout"` runs. | Multi-day minute accumulation tested in `< 5s`; `timeout` builds add compute seconds while adding `0` estimated billable minutes. |
| **5. Post-`202` Transient `404`s** | Returns `404 Not Found` on the first $K$ `GetBuild` polls after `StartBuild` before returning `initializing`. | Poller grace-window resilience without false build-loss failures. |
| **6. Temporary API Unavailability** | Injects `429 Too Many Requests` (with `ratelimit-reset`) or `503 Service Unavailable` during status/log polling. | Adaptive backoff and `ratelimit-*` pacing without corrupting state. |
| **7. Ambiguous Build-Creation Timeout** | Simulates a client timeout / `504` on `StartBuild` (with configurable internal toggle for whether the remote build secretly spawned or not). | Transition to `DISPATCH_UNCERTAIN`, **zero blind retries**, retained single-flight & `max_reservation_minutes` holds, and operator resolution flow. |
| **8. Fix & Controlled Recovery** | After an `OPEN` circuit's accelerated demo cooldown expires, a commit tagged `[scenario:fix]` runs as the single `HALF_OPEN` probe and finishes green. | Commit-aware `HALF_OPEN` single-probe lock and clean reset to `CLOSED`. |

---

## 3. Local Signed-Webhook Simulator (Zero Tunnel Required)

Instead of requiring `ngrok`, a public VPS, or live GitHub repository webhooks, BuildGuard includes a local simulation runner (`cmd/demosim` / `go test` harness) that:
1. Constructs realistic GitHub `push` JSON payloads (`ref`, `before`, `after`, `forced`, `repository.full_name`, `head_commit`).
2. Computes genuine `X-Hub-Signature-256` HMAC-SHA256 headers over the raw payload bytes using the local demo webhook secret and assigns unique `X-GitHub-Delivery` GUIDs.
3. Sends real HTTP `POST` requests to BuildGuard's local ingress (`http://127.0.0.1:8080/webhooks/github/demo-app`).

---

## 4. Reproducible Baseline vs. BuildGuard Comparison Methodology

During Phase 4/5 implementation, the simulator will run the **exact same deterministic event trace**—modeled on Discussion `#3541` (e.g., 30 pushes with an identical Gradle failure on `mac_mini_m2` at 6 simulated minutes per failure, including a 5-push concurrent burst, 3 duplicate webhook retries, and 2 recovery pushes after a fix)—under two configurations:

1. **Baseline (Unprotected Open-Loop Simulation)**: Direct pass-through where every distinct push executes a simulated build with no single-flight coalescing, no circuit breaker, and no budget cap.
2. **BuildGuard (Protected Enforcing Mode)**: Default single-flight + coalescing, `max_identical_failures = 3`, commit-aware exponential cooldown, and estimated monthly minute cap enabled.

### Measured Metrics (Recorded from Actual Test Execution Only)

> **Integrity Rule**: Every number published in Phase 5 reports or README tables **must** be generated directly by reproducible local test/simulator runs and explicitly labeled **"Simulated CI Workload Results (MockBuildProvider)"**—never extrapolated or presented as live Codemagic production benchmarks.

| Metric | Definition |
| :--- | :--- |
| **Attempted Webhook Events** | Total inbound HTTP `push` deliveries (including duplicate retries and bursts). |
| **Deduplicated / Coalesced Events** | Deliveries absorbed by `X-GitHub-Delivery` idempotency or single-slot `COALESCED_PENDING` superseding before dispatch. |
| **Executed Builds** | Actual `BuildProvider.StartBuild` invocations executed. |
| **Circuit- / Budget-Prevented Builds** | Eligible pushes blocked by an `OPEN`/`HALF_OPEN` circuit breaker or conservative budget cap. |
| **Simulated Build Minutes Consumed** | Sum of simulated `est_billable_minutes` across executed builds. |
| **Estimated Avoidable Resource Usage** | Difference in simulated machine minutes (and published \$0.095/min `mac_mini_m2` equivalent) between Baseline and BuildGuard runs. |
| **Recovery & Restart Correctness** | Pass/fail verification that (a) stop/restart mid-open-circuit preserves `OPEN` state on disk, (b) identical broken SHA is still blocked after cooldown, and (c) fixed SHA probes once in `HALF_OPEN` and closes the breaker. |

### Required Fault-Injection Scenarios
The automated verification suite must execute and assert outcomes for:
1. **Concurrent Event Burst**: 10 simultaneous goroutines pushing sequential commits + duplicate `X-GitHub-Delivery` IDs (`-race` enabled).
2. **Invalid / Failed Webhooks**: Bad HMAC signature (`401`), wrong repository slug (`403`), and simulated DB error (`503` fail-closed + safe redelivery recovery).
3. **Repeated Identical vs. Distinct Failures**: Proving threshold $N$ (fingerprint match) and threshold $M$ (varied errors) both trip deterministically.
4. **Ambiguous API Timeout**: `StartBuild` timeout → `DISPATCH_UNCERTAIN` with `0` retries and retained reservation.
5. **Process Crash / Restart Recovery**: Closing and reopening the SQLite database mid-flight and verifying active polling, open circuits, and reservations resume intact.
