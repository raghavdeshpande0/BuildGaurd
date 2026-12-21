# BuildGuard — Zero-Cost Local Development Environment

BuildGuard requires **zero paid tools, zero cloud accounts, zero public webhook tunnels, and zero background database servers** to develop, test, and demonstrate.

An engineer reviewing the repository only needs **Go** and **Git** to build, test, and run the complete benchmark in under five minutes.

---

## 1. Essential Free Prerequisites

| Tool | Requirement | Notes |
| :--- | :--- | :--- |
| **Go** | **`1.26` or newer** *(verified with `go1.27.x`)* | Download free from [go.dev/dl](https://go.dev/dl/). Pure-Go SQLite (`CGO_ENABLED=0`) means **no C compiler (`gcc`/`clang`) is required**. |
| **Git** | **`2.30+`** | Standard version control ([git-scm.com](https://git-scm.com/)). |
| **Database** | **None to install** | SQLite 3 is embedded directly in the Go binary (`modernc.org/sqlite`) and creates a local `./data/buildguard.db` WAL file automatically on startup. |
| **Docker** | **Optional** | Not needed for local development, tests, or demos. |

---

## 2. Five-Minute Quickstart Workflow (Target Developer Experience)

Once Phase 4 implementation is complete, a reviewer reproduces the entire project in four commands:

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/buildguard.git
cd buildguard

# 2. Run the full unit, concurrency (-race), and crash-recovery test suite (offline, zero credentials)
CGO_ENABLED=0 go test -race ./...

# 3. Start BuildGuard locally in safe zero-cost Mock Mode (auto-creates ./data/buildguard.db)
go run ./cmd/buildguard -config ./configs/demo.mock.json

# 4. (In a second terminal) Run the signed GitHub webhook simulator & Baseline-vs-BuildGuard comparison
go run ./cmd/demosim -target http://127.0.0.1:8080 -admin http://127.0.0.1:9090
```

*(A single-command `go test -v ./internal/demo/...` mode will also run both the in-process server and simulator end-to-end without needing two terminals.)*

---

## 3. Configuration & Environment Variables

BuildGuard separates **non-secret routing/policy settings** (declarative JSON file) from **secrets and runtime safety flags** (environment variables).

### 3.1 Safe Default Mock Configuration (Zero External Credentials)

| Variable | Default (Mock Mode) | Purpose |
| :--- | :--- | :--- |
| `BUILDGUARD_CONFIG` | `./configs/demo.mock.json` | Path to declarative JSON workflow & usage-policy config. |
| `BUILDGUARD_DB_PATH` | `./data/buildguard.db` | Local filesystem path for embedded SQLite WAL database. |
| `BUILDGUARD_PUBLIC_ADDR` | `127.0.0.1:8080` | Bind address for webhook ingress (`POST /webhooks/github/{slug}`). |
| `BUILDGUARD_ADMIN_ADDR` | `127.0.0.1:9090` | Isolated bind address for Admin API, `/healthz`, `/readyz`, `/metrics`. |
| `BUILDGUARD_PROVIDER` | `mock` | Build provider adapter (`mock` default; `codemagic` opt-in only). |
| `BUILDGUARD_GITHUB_MODE` | `mock` | Commit status sink (`mock` local recorder; `github` REST API). |
| `BUILDGUARD_WEBHOOK_SECRET` | `demo-local-hmac-secret-change-me` | HMAC-SHA256 secret shared with local webhook simulator (supports `BUILDGUARD_WEBHOOK_SECRET_PREVIOUS` for rotation). |
| `BUILDGUARD_ADMIN_OPERATOR_TOKEN` | `demo-operator-token-change-me` | Bearer token (hashed with SHA-256 in memory) for mutating Admin calls (`BUILDGUARD_ADMIN_VIEWER_TOKEN` for read-only access). |
| `BUILDGUARD_LOG_FORMAT` | `text` | `log/slog` output format (`text` for local readability, `json` for structured production logs). |

### 3.2 Optional Real Codemagic & GitHub Integration *(Strictly Opt-In & Free-Tier Bounded)*

> **Billing & Credential Safety Rules**:
> - **Never** commit real tokens to Git or place them in JSON config files.
> - **Never** enable paid Codemagic billing or attach a credit card for testing. If optional live validation is performed, use only a personal account's built-in free monthly allowance on a minimal 5-second `echo` workflow.

```bash
# Example placeholder environment for optional authorized sandbox verification ONLY
export BUILDGUARD_PROVIDER="codemagic"
export BUILDGUARD_ALLOW_LIVE_CODEMAGIC="true"     # Mandatory explicit safety interlock
export BUILDGUARD_MAX_LIVE_DISPATCHES="3"         # Hard per-session dispatch fuse
export CODEMAGIC_API_TOKEN="<YOUR_CODEMAGIC_API_TOKEN_PLACEHOLDER>"

# Optional GitHub Commit Status reporting (Fine-Grained PAT with ONLY 'Commit statuses: Read and write')
export BUILDGUARD_GITHUB_MODE="github"
export GITHUB_TOKEN="<YOUR_FINE_GRAINED_GITHUB_PAT_PLACEHOLDER>"
```

---

## 4. Optional Docker Setup

Docker is **not required** at any stage of development or evaluation. An optional multi-stage `Dockerfile` (`golang:1.27-alpine` builder compiling a static `CGO_ENABLED=0` binary into `scratch` or `distroless/static-debian12` mounting a local `/data` volume for SQLite WAL persistence) may be included in Phase 5 strictly for reviewers who prefer single-container execution.
