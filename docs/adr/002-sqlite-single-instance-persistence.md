# ADR 002: Embedded SQLite (WAL Mode) Replacing PostgreSQL for Single-Instance Zero-Cost MVP Persistence

- **Status**: Accepted (Phase 2 — Amends Decision 1 of [ADR 001](./001-architecture.md))
- **Date**: 2026-12-19
- **Deciders**: BuildGuard Architecture Team

---

## 1. Context

In [ADR 001](./001-architecture.md), PostgreSQL was selected as BuildGuard's persistence and work-queue store (`SELECT ... FOR UPDATE` and `FOR UPDATE SKIP LOCKED`) to support multi-replica horizontal scaling.

In Phase 2, we aligned the persistence layer with BuildGuard's core project philosophy:
1. **Zero-Cost, Five-Minute Reproducibility**: An engineer reviewing the repository must be able to clone the project, run `go test ./...`, and execute the complete end-to-end demonstration locally at zero monetary cost without provisioning cloud services, installing a PostgreSQL daemon, or requiring Docker.
2. **Modest Single-Node Write Volume**: CI/CD webhook traffic for an application or mobile team arrives at tens to hundreds of events per day (sub-1 RPS sustained, occasional bursts), well within single-node embedded database capacity.
3. **Uncompromised Correctness Invariants**: Replacing the storage engine must preserve every Phase 1 transactional safety property—delivery deduplication, database-enforced single-flight and coalescing invariants, conservative budget reservations, `DISPATCH_UNCERTAIN` crash halts, and idempotent terminal finalization.

---

## 2. Decision

1. **Adopt Embedded SQLite 3 (WAL Mode) for the MVP**: Replace PostgreSQL in the MVP with embedded **SQLite 3** accessed through Go's standard `database/sql` package and the pure-Go (`CGO_ENABLED=0`) driver **`modernc.org/sqlite` (`v1.64.0`)**.
2. **Enforce Strict SQLite Connection & Transaction Discipline**:
   - Apply mandatory connection pragmas on initialization: `PRAGMA journal_mode = WAL;`, `PRAGMA synchronous = FULL;`, `PRAGMA foreign_keys = ON;`, `PRAGMA busy_timeout = 5000;`, and `PRAGMA temp_store = MEMORY;`.
   - Serialize mutating operations through a dedicated **single-connection writer `*sql.DB` pool (`SetMaxOpenConns(1)`)** executing **`BEGIN IMMEDIATE`** transactions (paired with a read-only `*sql.DB` pool for concurrent status/metrics reads).
   - Enforce single-flight active builds and single-slot pending coalescing at the schema level using SQLite **partial unique indexes** (`CREATE UNIQUE INDEX ... WHERE ...`).
3. **Streamline Operational Persistence to 6 Tables**: Load declarative project/workflow/policy definitions from a version-controlled JSON configuration file + environment variables, keeping the database strictly focused on mutable runtime state (`webhook_deliveries`, `circuit_breakers`, `builds`, `usage_counters`, `dispatch_jobs`, `audit_events`, plus `schema_migrations`).
4. **Isolate Storage Behind a Database-Agnostic Go Interface**: Domain packages depend exclusively on a high-level `internal/store.Repository` interface expressing atomic domain transitions (never raw SQL dialect queries), preserving a clean adapter seam for future PostgreSQL multi-replica support.

---

## 3. Technical Trade-Offs and Limitations

### Why SQLite Works Cleanly Here
- **Zero External Infrastructure**: A single local file (`buildguard.db`, `-wal`, `-shm`) eliminates daemon installation, port conflicts, container orchestration, and cloud database costs.
- **No Read-Upgrade Deadlocks**: Using `SetMaxOpenConns(1)` on the writer handle combined with `BEGIN IMMEDIATE` eliminates `SQLITE_BUSY` mid-transaction read-to-write upgrade failures and makes multi-table deadlocks impossible, while achieving hundreds of durable `fsync`-backed transactions per second (`< 1–2 ms` per local transaction).
- **Full Constraint Parity**: SQLite supports partial unique indexes (since 3.8.0), `ON CONFLICT` upserts (since 3.24.0), and `RETURNING` clauses (since 3.35.0), matching every constraint required by our admission and outbox state machines.

### Explicit Limitations Accepted for MVP
- **Single-Instance Process Requirement**: BuildGuard in SQLite mode **must run as a single OS process**. Running multiple active replicas against one SQLite file is unsupported.
- **Local Filesystem Requirement**: The SQLite database file and its `-wal`/`-shm` companions must reside on a local POSIX or NTFS disk—**never on network filesystems (NFS, SMB, EFS)** where advisory file locking semantics can fail and corrupt WAL state.
- **Serialized Write Ceiling**: Write throughput is bounded by single-writer disk `fsync` (~500–1,500 write tx/s), which exceeds single-team CI webhook volume by >100× but is not designed for multi-tenant SaaS ingestion.

---

## 4. Future Extensibility Path to PostgreSQL

Because `internal/store.Repository` encapsulates transaction boundaries and locking behind atomic domain methods (`AdmitOrCoalesce`, `LeaseNextDispatchJob`, `MarkDispatchUncertain`, `FinalizeBuildAndPromoteCoalesced`), adding multi-instance high availability later requires only adding an `internal/store/postgres` implementation (using `SELECT ... FOR UPDATE` and `FOR UPDATE SKIP LOCKED` as originally specified in [ADR 001](./001-architecture.md)) with zero changes to admission, circuit-breaker, fingerprinting, or provider modules.
