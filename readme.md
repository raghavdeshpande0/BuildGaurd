# BuildGuard

**BuildGuard** is a zero-checkout, stateful CI/CD admission controller in Go positioned between GitHub and Codemagic. It prevents repeated deterministic CI build failures and avoidable machine-minute consumption before paid build VMs are provisioned.

> **Project Status:** Phase 1 (System Design & Feasibility) and Phase 2 (Minimal Requirements, Tech Stack & Zero-Cost Strategy) are complete. Implementation begins after Phase 3 (Low-Level Design).

---

## Why BuildGuard?

Standard GitHub-to-Codemagic triggers are stateless and open-loop: every `git push` spawns a build VM regardless of active builds on that branch, consecutive identical failures, or cumulative monthly usage.

BuildGuard addresses the production failure mode documented in [Codemagic GitHub Discussion #3541](https://github.com/orgs/codemagic-ci-cd/discussions/3541), where a one-line Gradle error in a new workflow executed on every push for eight days and accrued an unexpected \$180 charge because:
- `when: changeset` remains inactive until a workflow completes its first green build.
- Failed builds (excluding timeouts and Codemagic service errors) consume billable machine minutes.
- Pay-as-you-go accounts lack built-in usage caps or automatic failure circuit breakers.

---

## Minimal Architecture & Zero-Cost Philosophy

BuildGuard is engineered for clarity, concurrency safety, and **five-minute zero-cost local reproducibility**:

- **Go Standard Library + Embedded SQLite (WAL Mode)**: Single statically compiled pure-Go binary (`CGO_ENABLED=0`) using `net/http`, `database/sql`, `log/slog`, `crypto/hmac`, `crypto/sha256`, and a single external dependency (`modernc.org/sqlite v1.64.0`)—requiring **zero** background PostgreSQL, Redis, Kafka, or Docker services.
- **Single-Flight Branch Serialization & Coalescing**: Enforces at most 1 active build and 1 coalesced pending candidate per `(workflow, branch)` via SQLite partial unique indexes, re-evaluating all policies immediately before dispatch.
- **Persistent Commit-Aware Circuit Breakers & Fingerprinting**: Trips per-`(workflow, branch)` breakers on repeated identical SHA-256 normalized log fingerprints or consecutive failures, recovering via a single `HALF_OPEN` probe after exponential cooldown + a new commit SHA.
- **Conservative Estimated Usage Protection**: Holds `max_build_duration` reservations on UTC daily/monthly periods, separating raw compute utilization from estimated billable minutes (without making false invoice-exact spend guarantees).
- **Crash-Safe Dispatch (`DISPATCH_UNCERTAIN`)**: Never blindly retries ambiguous non-idempotent build-start calls across timeouts or process restarts.
- **Zero-Credential Mock Mode by Default**: Ships with a deterministic `MockBuildProvider` and local HMAC-signed webhook simulator to benchmark Baseline vs. BuildGuard workloads offline at \$0 cost, while supporting opt-in safety-gated Codemagic REST API v3 and GitHub Commit Statuses integration.

```text
GitHub Push Webhooks (or Local Simulator)
        │
        ▼
BuildGuard (Single Go Binary + Embedded SQLite WAL)
        ├──► BuildProvider  ──► MockBuildProvider (Default, $0 Offline) | Codemagic API v3 (Opt-In)
        └──► StatusReporter ──► Local Status Recorder (Default)         | GitHub Statuses API (Opt-In)
```

---

## Project Roadmap

- [x] **Phase 1** — High-Level System Design & External API Feasibility
- [x] **Phase 2** — Minimal Requirements, Technology Stack & Zero-Cost Strategy
- [ ] **Phase 3** — Low-Level Design
- [ ] **Phase 4** — Code Implementation
- [ ] **Phase 5** — Testing, Code Review, Reproducible Benchmark & Deployment

---

## Documentation

Start at the **[Documentation Index (`docs/README.md`)](./docs/README.md)**:

- **Context & Design**: [`problem-statement.md`](./docs/problem-statement.md) · [`feasibility-analysis.md`](./docs/feasibility-analysis.md) · [`system-design.md`](./docs/system-design.md)
- **Specs & Stack**: [`requirements.md`](./docs/requirements.md) · [`tech-stack.md`](./docs/tech-stack.md) · [`dependencies.md`](./docs/dependencies.md) · [`api-contracts.md`](./docs/api-contracts.md)
- **Verification & Setup**: [`demo-strategy.md`](./docs/demo-strategy.md) · [`acceptance-criteria.md`](./docs/acceptance-criteria.md) · [`development-environment.md`](./docs/development-environment.md)
- **Architecture Decisions**: [`adr/001-architecture.md`](./docs/adr/001-architecture.md) · [`adr/002-sqlite-single-instance-persistence.md`](./docs/adr/002-sqlite-single-instance-persistence.md)
