# BuildGuard Documentation Index

Welcome to the engineering documentation for **BuildGuard**, an open-source Golang CI/CD admission controller addressing repeated build failures and avoidable resource consumption on Codemagic ([GitHub Discussion #3541](https://github.com/orgs/codemagic-ci-cd/discussions/3541)).

Each document has a single responsibility to prevent cross-file duplication.

---

## 1. Problem, Feasibility & System Architecture

| Document | Purpose |
| :--- | :--- |
| [`problem-statement.md`](./problem-statement.md) | Origin incident (`discussions/3541`), open-loop CI failure & cost mechanics, limitations of native Codemagic filters, project objectives, honest non-guarantees, and MVP vs. Post-MVP scope. |
| [`feasibility-analysis.md`](./feasibility-analysis.md) | Technical feasibility analysis, external platform boundaries (branch-only builds, 64 KiB log tail, missing REST `trigger_source`, personal-account drift limits), operational assumptions, and the Phase 1 Feasibility Gate. |
| [`system-design.md`](./system-design.md) | High-level modular monolith architecture, Mermaid diagrams, single-flight coalescing + pre-dispatch re-evaluation, persistent circuit-breaker state machine, 6-way outcome matrix, conservative reservation accounting, `DISPATCH_UNCERTAIN` crash safety, 6-table SQLite schema, and security controls. |

---

## 2. Requirements, Minimal Stack & Zero-Cost Verification

| Document | Purpose |
| :--- | :--- |
| [`requirements.md`](./requirements.md) | Concise functional (`FR-01`–`FR-15`) and non-functional (`NFR-01`–`NFR-07`) requirements, plus the **Engineering Guarantees vs. Best-Effort Boundaries** matrix. |
| [`tech-stack.md`](./tech-stack.md) | Minimal Go standard-library + embedded SQLite (WAL mode) stack, `BEGIN IMMEDIATE` writer-pool rules, single-instance constraints, `store.Repository` PostgreSQL migration seam, and excluded technologies. |
| [`dependencies.md`](./dependencies.md) | Verified specification for BuildGuard's sole external dependency (`modernc.org/sqlite v1.64.0`, BSD-3-Clause), CGo alternative comparison, and rejected stdlib-redundant packages. |
| [`api-contracts.md`](./api-contracts.md) | Canonical MVP wire contracts for Codemagic REST API v3.0 and GitHub Push Webhooks / Commit Statuses, separating `[VERIFIED FACT]` from `[REQUIRES INTEGRATION VERIFICATION]`. |
| [`demo-strategy.md`](./demo-strategy.md) | Zero-cost `BuildProvider` / `MockBuildProvider` design, local HMAC-signed webhook simulator, fault-injection matrix, and Baseline vs. BuildGuard simulated workload methodology. |
| [`acceptance-criteria.md`](./acceptance-criteria.md) | Measurable pass/fail test criteria (`AC-01`–`AC-14`) mapped directly to MVP requirements. |
| [`development-environment.md`](./development-environment.md) | Completely free `< 5-minute` local setup (`Go 1.26+`, `Git`), safe mock defaults, optional live free-tier safety interlocks, and test commands. |

---

## 3. Architecture Decision Records (`adr/`)

| ADR | Status | Decision Summary |
| :--- | :--- | :--- |
| [`adr/001-architecture.md`](./adr/001-architecture.md) | Accepted *(Decision 1 amended by ADR 002)* | Modular monolith, single-flight coalescing with pre-dispatch policy re-evaluation, conservative `max_build_duration` reservations, `DISPATCH_UNCERTAIN` zero-blind-retry outbox, and 6-way commit-aware circuit breaking. |
| [`adr/002-sqlite-single-instance-persistence.md`](./adr/002-sqlite-single-instance-persistence.md) | Accepted | Embedded SQLite 3 (WAL mode, `synchronous = FULL`, `BEGIN IMMEDIATE` single-writer pool) replacing PostgreSQL for single-instance zero-cost MVP reproducibility behind `internal/store.Repository`. |
