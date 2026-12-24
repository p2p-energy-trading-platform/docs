---
connie-title: Market Ticker Service Folder Structure
---

# Go service folder structure

Use `market-ticker-service` as the proposed repository and Go module name. The short binary name is `ticker`, following `order-service/cmd/order` and `billing-wallet-service/cmd/billing`. The tree shows the intended package boundaries. Add files as their responsibilities are implemented.

```text
market-ticker-service/
├── cmd/
│   ├── ticker/main.go
│   └── migrate/main.go
├── internal/
│   ├── app/
│   │   ├── app.go
│   │   └── shutdown.go
│   ├── config/
│   │   ├── config.go
│   │   └── validate.go
│   ├── domain/
│   │   ├── trade_execution.go
│   │   ├── interval.go
│   │   ├── candle.go
│   │   ├── candle_test.go
│   │   └── errors.go
│   ├── messaging/
│   │   └── kafka/
│   │       ├── clients.go
│   │       ├── trade_executed.go
│   │       ├── trade_executed_test.go
│   │       └── candle.go
│   ├── observability/
│   │   ├── logging.go
│   │   └── metrics.go
│   ├── service/
│   │   ├── process_trade_usecase.go
│   │   ├── close_candles_usecase.go
│   │   └── query_candles.go
│   ├── store/
│   │   ├── postgres/
│   │   │   ├── db.go
│   │   │   ├── trade_repo.go
│   │   │   ├── candle_repo.go
│   │   │   ├── candle_queries.go
│   │   │   ├── outbox_repo.go
│   │   │   └── errors.go
│   │   └── redis/
│   │       ├── client.go
│   │       └── candle_cache.go
│   ├── transport/
│   │   └── grpc/
│   │       ├── server.go
│   │       ├── interceptors.go
│   │       ├── errors.go
│   │       └── services/
│   │           ├── market_handler.go
│   │           └── status.go
│   └── worker/
│       ├── trade_consumer.go
│       ├── trade_consumer_test.go
│       ├── recovery_readiness.go
│       ├── candle_finalizer.go
│       ├── live_publisher.go
│       └── outbox_relay.go
├── migrations/
│   ├── embed.go
│   ├── 20261224090000_create_trade_tracking.sql
│   ├── 20261224090100_create_candles.sql
│   └── 20261224090200_create_candle_publications.sql
├── test/
│   └── integration/
│       ├── schema_test.go
│       ├── replay_test.go
│       └── publication_test.go
├── .github/workflows/
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── Taskfile.yml
├── go.mod
├── go.sum
└── README.md
```

## How this follows the existing services

| Package | Responsibility and reference |
|---|---|
| `cmd/ticker`, `internal/app` | Thin entry point, dependency wiring, worker lifecycle, HTTP health, gRPC readiness and bounded shutdown. Follow `order-service/internal/app` and billing's Redis wiring. |
| `internal/config`, `internal/observability` | Load and validate [environment settings](10-production-readiness.md), configure structured `slog` logging and add ticker metrics. |
| `internal/domain` | Pure execution, interval, ordering and candle rules. Keep Kafka, protobuf, SQL and Redis types out of domain calculations. |
| `internal/service` | Coordinate use cases through small interfaces. The trade use case invokes one atomic repository operation. Never commit a deduplication record separately from its candle updates. |
| `internal/messaging/kafka` | Follow order's franz-go clients and generated protobuf codecs. Keep polling, retries and offset management in `internal/worker`. |
| `internal/store/postgres` | Use `pgx/v5` against TimescaleDB. Own transaction boundaries, locking, quarantine, pending work, history queries and outbox SQL. The package name follows order, billing and IoT. |
| `internal/store/redis` | Follow billing's `go-redis/v9` client pattern. Implement bounded recent state and publication here. |
| `internal/transport/grpc` | Register the generated service and health handler. Convert RPC input, status and output at the boundary. WebSocket and REST handlers belong to `api-gateway`. |
| `internal/worker` | Consumer, progress checks, timer-driven finalizer, cache bootstrap and live publication, Kafka outbox relay. The separate archive sink owns file creation and MinIO uploads. |

Both reference services use `internal/provider` for outbound clients such as billing or Stripe. The current ticker design needs no outbound business-service RPC. Add a provider only when there is an actual dependency. Shared protobuf definitions and generated SDKs stay in their existing repositories.

## Build, migrations and tests

Use the Go version shared by order and billing (1.27 at review time). Pin the released `go-sdk/v2` module in `go.mod`. Build the service and migration binaries separately. The service Compose file joins the shared network and points to existing infrastructure.

Follow `cmd/migrate/main.go` and `migrations/embed.go` in both services. Embed timestamped Goose SQL with Up and Down sections, using the ticker role and `market_data` schema. The timestamps above illustrate naming. Generate the actual files with `task db:create NAME=create_candles`. Support `db:up`, `db:down` and `db:status`. Billing uses `Taskfile.yml` and order uses `Taskfile.yaml` with the same task names.

Keep unit tests beside the packages they exercise. Use billing's `test/integration` pattern for multi-dependency tests and testcontainers. The [test plan](09-testing-and-observability.md) specifies what to prove before rollout.
