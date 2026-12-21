# BuildGuard — Measurable MVP Acceptance Criteria

Every criterion below must be verified by automated `go test -race ./...` unit/integration tests or the reproducible local simulation harness during Phases 4–5 before the MVP is considered complete.

---

## 1. Core Workflow & Admission Invariants

| ID | Linked Req | Test Scenario | Pass / Fail Acceptance Criterion |
| :--- | :--- | :--- | :--- |
| **AC-01** | `FR-01`, `NFR-01`, `NFR-06` | Send unsigned, tampered-HMAC, wrong-repo, oversized (`> 2 MiB`), and valid HMAC-SHA256 `push` webhooks. | Invalid requests return `401`/`403`/`413` with `0` DB build rows; valid webhook persists and returns `202` in **< 200 ms p99** locally. Dual-secret rotation accepts both active and retiring secrets. |
| **AC-02** | `FR-02` | Send 50 concurrent deliveries with the same `X-GitHub-Delivery` GUID, plus branch-deletion, `[skip ci]`, and out-of-order stale-commit payloads. | Exactly **1** delivery creates a build intent; the 49 duplicates return `200 OK` idempotently; deletion, `[skip ci]`, and stale non-forced pushes dispatch **0** builds. |
| **AC-03** | `FR-03` | Trip the circuit breaker on `(android-ci, branch:feat/broken)` and push to `(android-ci, branch:main)` and `(ios-ci, branch:feat/broken)`. | Both `main` and `ios-ci` pushes are **admitted normally**; branch/workflow isolation has zero cross-branch false positives. |
| **AC-04** | `FR-04`, `FR-05` | While Build #1 is `RUNNING` on `(android-ci, branch:feat/a)`, deliver 8 sequential new commits (`C2..C9`) for the same workflow and branch. | Active builds for `(android-ci, branch:feat/a)` never exceed **1**; `C2..C8` are marked `SUPERSEDED` with **0** `StartBuild` calls; only `C9` occupies the single `COALESCED_PENDING` slot. |
| **AC-05** | `FR-05` | Continuing `AC-04`, let Build #1 complete as the 3rd identical failure (tripping the circuit breaker to `OPEN`). | During pre-dispatch re-evaluation, waiting candidate `C9` observes the newly `OPEN` circuit and transitions directly to `BLOCKED` with **0** additional `StartBuild` calls. |

---

## 2. Failure Detection, Circuit Breaking & Recovery

| ID | Linked Req | Test Scenario | Pass / Fail Acceptance Criterion |
| :--- | :--- | :--- | :--- |
| **AC-06** | `FR-07`, `NFR-06` | Feed 3 failed mock builds containing identical fatal Gradle errors wrapped in differing timestamps, temp paths, PIDs, ANSI codes, and embedded dummy tokens (`Bearer secret123`). | All 3 produce the **exact same SHA-256 `error_fingerprint`**; raw 64 KiB logs do not exist in SQLite; stored `redacted_excerpt` is `<= 1024 bytes` with `secret123` scrubbed (`<REDACTED>`), or `NULL` when `store_error_excerpts = false`. |
| **AC-07** | `FR-06`, `FR-08` | Configure `max_identical_failures = 3`, `max_consecutive_failures = 5`: (a) run 3 identical failures; (b) on another branch, run 5 distinct failures. | Case (a) trips `CLOSED → OPEN` on failure **#3** (blocking push #4); Case (b) trips `CLOSED → OPEN` on failure **#5** (blocking push #6). |
| **AC-08** | `FR-06` | Execute terminal outcomes `canceled`, `skipped`, `timed_out`, and `infrastructure-failed` (including `skipped` and `canceled` during `HALF_OPEN`). | `canceled` and `skipped` leave application failure counters unchanged and **do not** transition `HALF_OPEN → CLOSED`; `timed_out` records `compute_seconds > 0` and `est_billable_minutes = 0`. |
| **AC-09** | `FR-10` | With circuit `OPEN`: (a) push during active cooldown; (b) re-push `last_failed_commit_sha` after cooldown expires; (c) push a new commit SHA after cooldown expires (first failing, then succeeding after doubled cooldown). | (a) Blocked; (b) Blocked (same known-bad SHA); (c) Enters `HALF_OPEN` for 1 probe: failed probe re-opens with doubled cooldown (`backoff_level + 1`), subsequent green probe after cooldown resets `backoff_level = 0` and transitions to `CLOSED`. |

---

## 3. Usage Protection, Crash Safety & Operational Modes

| ID | Linked Req | Test Scenario | Pass / Fail Acceptance Criterion |
| :--- | :--- | :--- | :--- |
| **AC-10** | `FR-09` | Configure `monthly_minute_cap = 100` and `max_reservation_minutes = 60`. Start Build A on `branch-1` (reserving 60m) and push to `branch-2` while Build A runs; then finish Build A in 10 simulated minutes (`600s`) and push to `branch-2` again. | While Build A is active (`reserved = 60`, `available = 40 < 60`), `branch-2` is **blocked** from over-committing the cap; once Build A finalizes (`reserved = 0`, `est_billable = 10`, `available = 90 >= 60`), `branch-2` is **admitted**. Cross-month completion releases reservation from the anchored reservation period (`reserved_minutes >= 0` always). |
| **AC-11** | `FR-11` | Run identical failing push sequences in `observe_only` and `shadow_dispatch` dry-run modes. | `observe_only` makes `0` `StartBuild` and `0` status calls while recording simulated audit decisions; `shadow_dispatch` logs `would_have_blocked = true` after threshold $N$ while still enforcing single-flight (`<= 1` active build) and respecting operator freeze. |
| **AC-12** | `FR-12`, `FR-13`, `NFR-02` | Inject an HTTP timeout / `504` on `BuildProvider.StartBuild` (and test simulated post-`202` initial `404`s on `GetBuild`). | Ambiguous `StartBuild` transitions build to `DISPATCH_UNCERTAIN` with **0 automatic retries**, retaining single-flight lock and `60m` reservation until reconciled/operator-resolved. Initial `GetBuild` `404`s within the grace window recover cleanly once the build appears. |
| **AC-13** | `FR-14`, `FR-15`, `NFR-03` | Stop the BuildGuard server instance and reopen the same SQLite database file while (a) Branch 1 is `OPEN`, (b) Branch 2 has a `RUNNING` build, and (c) Branch 3 is `DISPATCH_UNCERTAIN`; also race out-of-order `pending` (`seq=1`) vs. `failure` (`seq=2`) status jobs, and replay terminal finalization 10 times. | After restart: Branch 1 stays `OPEN`, Branch 2 resumes polling to completion, Branch 3 remains halted without duplicate dispatch. Finalization mutates counters **exactly once**, and lower-`status_seq` status updates never overwrite higher-`status_seq` states. |
| **AC-14** | `NFR-04`, `NFR-05`, `NFR-07` | Fresh clone verification (`go test -race ./...` and local demo script execution with `CGO_ENABLED=0`). | Passes with **0** race warnings, **1** direct external dependency (`modernc.org/sqlite`), **0** external services/credentials required, completing test + demo verification in **< 5 minutes**. |
