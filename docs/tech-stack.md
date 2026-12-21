# BuildGuard — Minimal Technology Stack

BuildGuard deliberately minimizes its technology stack so that engineering quality, concurrency safety, and reliability are immediately visible without infrastructure sprawl.

---

## 1. Selected Technology Stack

| Component | Technology | Role in BuildGuard |
| :--- | :--- | :--- |
| **Language & Runtime** | **Go `1.26+`** | Statically typed, memory-safe compiled binary with built-in concurrency, fast startup, and cross-platform reproducibility. |
| **HTTP Servers, Routing & Clients** | **`net/http`** *(Go stdlib)* | Serves public webhook ingress and internal admin/metrics endpoints using Go 1.22+ pattern routing (`"POST /webhooks/github/{slug}"`); drives timeouts and no-redirect HTTP clients for Codemagic and GitHub APIs. |
| **Persistent State Engine** | **SQLite 3 (WAL Mode)** via `database/sql` + `modernc.org/sqlite` | Embedded ACID relational store persisting deliveries, circuit breakers, single-flight build states, budget reservations, outbox jobs, and audit history in a single local file ([ADR 002](./adr/002-sqlite-single-instance-persistence.md)). |
| **Configuration & Serialization** | **`encoding/json`, `os`, `flag`** *(Go stdlib)* | Parses declarative JSON workflow/policy configuration, webhook/API payloads, CLI flags, and environment variable secrets with zero external config libraries. |
| **Cryptography & Identity** | **`crypto/hmac`, `crypto/sha256`, `crypto/subtle`, `crypto/rand`** *(Go stdlib)* | Constant-time `X-Hub-Signature-256` verification, hashed RBAC admin token checks, deterministic SHA-256 error fingerprinting, and 128-bit random identifiers. |
| **Structured Logging** | **`log/slog`** *(Go stdlib)* | Emits structured JSON (production) or human-readable key-value (local demo) logs correlated by `delivery_id`, `build_id`, and `workflow_key`. |
| **Schema Migrations** | **`embed` + `database/sql`** *(Go stdlib)* | Embeds versioned `.sql` migration files directly into the binary and applies them transactionally on startup. |
| **Metrics Exposition** | **`net/http` + `sync/atomic` + `fmt`** *(Go stdlib)* | Serves standard plain-text metrics on `/metrics` (`text/plain; version=0.0.4`) and JSON summaries on `/api/v1/status` without external SDK bloat. |
| **Testing & Simulation** | **`testing`, `net/http/httptest`** *(Go stdlib)* | Powers table-driven unit tests, `-race` concurrency tests, crash-recovery tests, mock HTTP tests, and the local signed-webhook benchmark harness. |
| **Version Control & Hosting** | **Git & GitHub** | Source control and open-source repository distribution. |
| **Containerization *(Optional)*** | **Docker** | Optional multi-stage `Dockerfile` for containerized deployment; **never required** to build, test, or demonstrate BuildGuard locally. |

---

## 2. SQLite Architecture, Locking & Single-Instance Requirements

Replacing an external database server with embedded SQLite requires explicit operational discipline to guarantee ACID durability and concurrency safety:

### 2.1 Mandatory Connection Pragmas
Every SQLite connection initializes with the following pragmas before serving queries:

```sql
PRAGMA journal_mode = WAL;       -- Concurrent readers alongside a single serialized writer
PRAGMA synchronous = FULL;       -- Durable fsync on commit; survives process crash and power loss
PRAGMA foreign_keys = ON;        -- Enforces FK constraints (off by default in SQLite)
PRAGMA busy_timeout = 5000;      -- 5s backoff if an external sqlite3 CLI inspects the DB file
PRAGMA temp_store = MEMORY;      -- Keeps transient sort/index buffers in RAM
```

### 2.2 Transaction & Connection-Pool Model
- **Why Naive SQLite Pools Fail in Go**: Go's `database/sql` opens multiple connections by default. If two goroutines begin default `DEFERRED` transactions (`SELECT` followed by `UPDATE`), SQLite rejects the second writer immediately with `SQLITE_BUSY` to prevent a read-to-write upgrade deadlock—ignoring `busy_timeout`.
- **BuildGuard's Solution**:
  1. **Single-Connection Writer Pool (`writerDB.SetMaxOpenConns(1)`)**: All mutating repository methods execute through `writerDB` inside **`BEGIN IMMEDIATE`** transactions, serializing write lock acquisition cleanly in Go's pool queue with zero `SQLITE_BUSY` upgrade conflicts and zero multi-table lock deadlocks.
  2. **Concurrent Reader Pool (`readerDB.SetMaxOpenConns(4)`, read-only mode)**: Read-only status, audit, health, and metrics queries run concurrently against consistent WAL snapshots without blocking behind active writes.

### 2.3 Deployment Boundaries & Concurrency Limitations
- **Single-Instance Only**: Because SQLite coordinates WAL state via OS kernel shared memory (`-shm` file), **exactly one BuildGuard server process** may open a given database file for writing. BuildGuard enforces an exclusive advisory lock / startup guard on its data directory to prevent accidental dual-process corruption.
- **Local Disk Storage**: The SQLite database file (`./data/buildguard.db`) must reside on a local filesystem (ext4, XFS, APFS, NTFS)—never on NFS or SMB network mounts.
- **Throughput Envelope**: Local WAL + `synchronous = FULL` executes a mutating admission transaction in ~0.5–2 ms (~500–1,500 write tx/s), providing >100× headroom for mobile CI webhook workloads while keeping steady-state RAM under 32–64 MiB.

### 2.4 Clean Extensibility to PostgreSQL
Domain services never import `modernc.org/sqlite` or execute raw SQL strings. Instead, `internal/store` defines a narrow `Repository` interface encapsulating atomic state-machine operations:
- `IngestAndEvaluatePush(...)`
- `LeaseNextDispatchJob(...)`
- `RecordDispatchResult(...)` / `MarkDispatchUncertain(...)`
- `FinalizeBuildAndPromoteCoalesced(...)`
- `ApplyOperatorAction(...)`

If a team later requires active-active multi-replica deployment behind a load balancer, a PostgreSQL adapter (`internal/store/postgres`) implementing `internal/store.Repository` via `SELECT ... FOR UPDATE` and `FOR UPDATE SKIP LOCKED` can be plugged in without modifying domain packages.

---

## 3. Explicitly Excluded Technologies

To keep the project lean, auditable, and zero-cost, BuildGuard **excludes**:
- **External Caches & Brokers**: Redis, Kafka, RabbitMQ, NATS (durable SQLite `dispatch_jobs` handles asynchronous dispatch and retries in-process).
- **Orchestration & IaC**: Kubernetes, Helm, Terraform (unnecessary for demonstrating CI admission logic).
- **Microservices & Separate Frontends**: Adds network failure modes and UI maintenance without improving admission correctness.
- **Search / ML / SaaS APM**: Elasticsearch, LLM/ML log classifiers (deterministic regex normalization + SHA-256 fingerprinting is faster, free, and explainable), Datadog/New Relic.
- **Mandatory Prometheus / Grafana Stack**: `/metrics` is exposed in standard plain-text format out of the box, while running Prometheus or Grafana remains strictly optional.
