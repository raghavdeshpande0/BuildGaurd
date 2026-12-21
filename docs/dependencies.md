# BuildGuard — External Dependencies Register

BuildGuard follows a **standard-library-first** policy: external packages are permitted only when the Go standard library does not provide the underlying capability and reimplementing it from scratch would compromise reliability.

As a result, BuildGuard's MVP requires **exactly one direct external dependency**.

---

## 1. Approved External Dependencies

### 1.1 `modernc.org/sqlite`

| Attribute | Verified Detail |
| :--- | :--- |
| **Official Package Name** | `sqlite` (CGo-free pure-Go SQLite3 `database/sql` driver) |
| **Import Path** | `modernc.org/sqlite` |
| **Verified Stable Version** | **`v1.64.0`** *(published `2026-12-01` on `proxy.golang.org`, requires `go 1.26.0`, verified compatible with `go 1.27.x`)* |
| **License** | **BSD-3-Clause** *(Go driver & translated runtime)*; upstream SQLite engine is **Public Domain** |
| **Classification** | **Essential** (sole direct dependency in `go.mod`) |
| **Purpose** | Provides an embedded, ACID-compliant SQLite 3 storage engine backing Go's standard `database/sql` interface for persistent circuit breakers, single-flight build states, conservative budget reservations, durable dispatch jobs, and audit logs. |
| **Why `stdlib` Is Insufficient** | Go's standard library includes `database/sql` (connection pooling and abstract SQL interfaces) but ships **zero relational database drivers or embedded storage engines**. Implementing custom crash-safe WAL/B-tree file persistence in user code would be error-prone and unsafe. |
| **Maintenance & Security** | Actively maintained on GitLab (`gitlab.com/cznic/sqlite`) with automated upstream SQLite test-suite verification, module checksum verification via `sum.golang.org`, and published CycloneDX SBOM metadata. Because it compiles with `CGO_ENABLED=0`, it eliminates C-compiler toolchain requirements across Linux, macOS, and Windows and removes CGo FFI memory-safety risks. |

---

## 2. Evaluated Alternative (Not Selected as Default)

| Package | Version & License | Comparison & Reason Not Selected as Default |
| :--- | :--- | :--- |
| **`github.com/mattn/go-sqlite3`** | `v1.14.55` (MIT) | Mature CGo wrapper around the C SQLite amalgamation. Not chosen as default because `CGO_ENABLED=1` requires a local C compiler (`gcc`/`clang`/MinGW) to run `go test ./...` or cross-compile, adding unnecessary friction for reviewers on Windows or fresh macOS machines. |

---

## 3. Rejected External Libraries (Standard Library Sufficiency)

Every dependency category below was evaluated and rejected in favor of standard Go packages:

| Rejected Category & Examples | Go Standard Library Replacement | Justification |
| :--- | :--- | :--- |
| **HTTP Routers & Frameworks** (`go-chi/chi`, `gin-gonic/gin`, `labstack/echo`, `gorilla/mux`) | `net/http` (`http.NewServeMux`) | Go 1.22+ `ServeMux` natively supports HTTP method matching and path wildcards (e.g., `"POST /webhooks/github/{slug}"`, `r.PathValue("slug")`). |
| **Circuit-Breaker Libraries** (`sony/gobreaker`, `afex/hystrix-go`) | Internal `internal/circuit` package + SQLite | Third-party libraries implement transient in-memory RPC breakers that lose state on restart and lack commit-SHA gating, single-flight coalescing, and 6-way CI outcome rules. |
| **Structured Loggers** (`uber-go/zap`, `rs/zerolog`, `sirupsen/logrus`) | `log/slog` | `log/slog` ships in stdlib with structured JSON and text handlers, context propagation, and custom attribute redaction. |
| **Configuration & YAML/Env Loaders** (`spf13/viper`, `gopkg.in/yaml.v3`, `joho/godotenv`) | `encoding/json`, `os`, `flag` | Declarative JSON config files + standard environment variables eliminate third-party parser vulnerabilities and transitive dependencies. |
| **UUID Generators** (`github.com/google/uuid`, `oklog/ulid`) | `crypto/rand`, `encoding/hex`, `fmt` | Reading 16 bytes from `crypto/rand.Read` produces cryptographically strong 128-bit unique IDs in < 10 lines of code. |
| **Database Migration Frameworks** (`golang-migrate/migrate`, `pressly/goose`) | `embed`, `database/sql` | Embedding `.sql` files with `//go:embed` and tracking versions in a `schema_migrations` table requires ~40 lines of transparent SQL code. |
| **Prometheus Client SDK** (`prometheus/client_golang`) | `net/http`, `sync/atomic`, `fmt` | Rendering ~10 counters and gauges in Prometheus text exposition format (`text/plain; version=0.0.4`) directly via `fmt.Fprintf` avoids ~15 transitive protobuf/metrics dependencies. |
| **Test Assertion Suites** (`stretchr/testify`, `onsi/gomega`) | `testing`, `net/http/httptest` | Idiomatic table-driven Go tests with explicit `t.Fatalf`/`t.Errorf` checks are dependency-free and easier to debug. |
