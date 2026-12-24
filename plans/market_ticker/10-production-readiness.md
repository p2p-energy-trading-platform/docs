---
connie-title: Market Ticker Production Readiness
---

# Rollout and production readiness

The sibling workspace has no ticker repository, root Compose include or market RPC yet. This page describes future work by repository. A working local infrastructure stack alone cannot serve the chart.

## Delivery sequence

| Stage | Owners and changes | Exit check |
|---|---|---|
| 1. Contracts | Append only `delivery_slot_start` (field 21) to `TradeExecuted`. Update the engine’s C++ SDK and mapper and the ticker’s Go SDK after release. Add [market messages and query](06-api-gateway-websocket-fanout.md) in `protobuf` and release the SDKs. | A real test fill passes order, notification and ticker decoding. Go and TypeScript round-trip the candle fields. |
| 2. Core service | Create [the Go repository](11-service-folder-structure.md), migrations, consumer, finalizer, outbox, cache publisher and gRPC reader. Work against fixtures while the engine catches up. | Replay and restart produce the same OHLCV. REST integration can start against seeded history. |
| 3. Workspace and infrastructure | Add the repo to `gridx-workspace/Taskfile.yml` and its Compose file to `docker-compose.root.yml`. Provision topics, permissions, migrations, metrics and backups. | A new checkout builds the service and an existing volume upgrades without resetting data. |
| 4. Gateway and web | Add a typed market client, REST handler, topic provider and web adapter. Keep mobile as a separate follow-up using the verified contract. | Authenticated clients obtain history, receive corrections, refresh after disconnect and use LKR/kWh. |
| 5. Archive | Provision an independent sink, private MinIO bucket, service identity, object format and replay procedure. | Compare duplicate and corrected versions with history and verify recovery after an interrupted upload. |

## Configuration for the proposed service

Follow `order-service/internal/config` and `iot-ingestion-dispatch/docker-compose.yml`. Load an optional local `.env`, validate at startup and commit placeholders only in `.env.example`. The endpoints below are Compose service names on `gridx-infra-network`.

| Setting | Proposed value or source |
|---|---|
| `SERVICE_NAME`, `SERVICE_ENV`, `LOG_LEVEL` | `market-ticker-service` plus deployment-specific environment and level |
| `POSTGRES_URL` | Pass `DOCKER_POSTGRES_URL` targeting `timescaledb:5432` and the configured `TIMESCALE_DB`. Use the ticker role. The default host port is 5433. |
| `REDIS_ADDRESS` | `redis:6379` in Compose, `localhost:6379` for the default host mapping |
| `KAFKA_BROKER`, `KAFKA_CLIENT_ID` | `kafka:29092` and `market-ticker-service`. Local host clients use `localhost:9092`. |
| `KAFKA_TRADE_EXECUTED_TOPIC`, `KAFKA_TRADE_CONSUMER_GROUP` | `trade.executed` and dedicated `market-ticker-service` |
| `KAFKA_CANDLE_TOPIC` | `market-candles`. Reject a value equal to the input topic. |
| `KAFKA_TLS`, `KAFKA_SASL_MECHANISM`, `KAFKA_SASL_USER`, `KAFKA_SASL_PASSWORD` | Follow order's Kafka security settings per environment. |
| `GRPC_ADDRESS`, `HEALTH_ADDRESS`, `METRICS_ADDRESS` | `:50051`, `:8080` and `:9090` inside the container. No public host binding required. |
| `HOT_CANDLE_COUNT`, `CANDLE_CLOSE_GRACE` | Positive cache depth per interval and nonnegative duration. Start tests at 72 windows and tune grace from measured arrival delays. |

`api-gateway/.env.example` has a commented `MARKET_SERVICE_GRPC_TARGET=market-service:50053` placeholder. Add a real config entry, validation, client registration and Compose override pointing to `market-ticker-service:50051` if the proposed name and port are adopted. Update SDK pins on both sides. The local SDK checkouts at 2.5.1 contain the trade message but no ticker query.

## Provisioning checks

- [ ] Check `gridx-infra/docker-compose.yml` and Timescale bootstrap against the actual database. Confirm role ownership and restrict inherited AI access to internal tables. Run `task db:status` and `task db:up` once per release before starting workers.
- [ ] Verify actual topic names, partitions, replica counts, retention, acknowledgements and group ACLs. Give ticker read access to input and write access to output. Keep the sink in a separate group. Local single-broker settings cannot demonstrate broker failover.
- [ ] Restrict database and Redis access to their service responsibilities. Use environment-managed secrets and protected connections outside development. Keep metrics and gRPC internal. Test rejected WebSocket tickets and unsupported topics.
- [ ] Verify the [archive contract](05-timescaledb-historical-storage.md) with the chosen sink. `gridx-infra/kafka-connect/Dockerfile` installs the MQTT connector and Compose configures a byte-array value converter. `scripts/init-minio.sh` sets up the KYC bucket. A protobuf-aware candle sink, its permissions and its own bucket still need provisioning.
- [ ] Add a Prometheus scrape job, Grafana panels and actionable alerts. Test the [recovery procedures](08-recovery-and-failure-handling.md) before enabling retention.

## Operating and scaling

Expose `/healthz` for process liveness and use gRPC health for readiness, following order and billing. Keep reads unavailable until migrations and initial catch-up succeed. Expose `/metrics` for the [proposed signals](09-testing-and-observability.md). Report ongoing ingestion lag and live or archive degradation separately. A Redis interruption should not restart a healthy consumer.

Start with a single ticker instance and a single active publisher. All fills touch the same current windows. Adding consumer replicas can increase row-lock contention even when Kafka has spare partitions. Measure this before scaling. Require work claims or a leader for publishing and rebuilds before allowing overlapping instances. Gateway replicas scale independently using local topic subscriptions.

Deploy backward-compatible migrations and consumers before enabling gateway routes and switching the web client. Keep the previous image available. On a regression disable the new client feature, drain the affected workers and roll back to a compatible build. Preserve database rows, outbox and offsets for diagnosis. Rehearse rollback against a copy before removing any schema.

## Release checks and remaining decisions

1. Verify the engine emits the matched slot start and that legacy fills still appear in the platform-wide chart. Ship option 1 only. Defer the slot selector and filtered series to a later release.
2. Agree on how much complete history to expose, tolerated lateness, correction horizon, cache depth and recovery time and data-loss targets. Validate them against a measured outage and restore.
3. Set peak throughput, connection counts, query and delivery latency budgets and alert thresholds from load tests. Verify sustained throughput with all six windows enabled.
4. Agree on archive encoding, object naming, partitioning, access, retention and verification. Do not purge the durable source while archive coverage is unverified.
