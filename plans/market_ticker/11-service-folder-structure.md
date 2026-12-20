---
connie-title: Market Ticker Service Folder Structure
---


---

connie-title: Market Ticker Folder Structure
---

Market Ticker Folder Structure
===============================

Folder structure of the Market Ticker service.

Layout
------

```text
market-ticker/
├── cmd/
│   └── ticker/
│       └── main.go
├── internal/
│   ├── app/
│   │   ├── app.go
│   │   └── shutdown.go
│   ├── config/
│   │   ├── config.go
│   │   └── validate.go
│   ├── domain/
│   │   ├── trade.go
│   │   ├── candle.go
│   │   ├── interval.go
│   │   ├── market.go
│   │   └── errors.go
│   ├── consumer/
│   │   ├── trade_consumer.go
│   │   ├── handler.go
│   │   └── offset_manager.go
│   ├── aggregation/
│   │   ├── aggregator.go
│   │   ├── candle_builder.go
│   │   ├── interval_manager.go
│   │   └── revision.go
│   ├── store/
│   │   ├── redis/
│   │   │   ├── client.go
│   │   │   ├── candle_store.go
│   │   │   └── publisher.go
│   │   └── timescale/
│   │       ├── db.go
│   │       └── candle_repo.go
│   ├── producer/
│   │   └── candle_producer.go
│   ├── recovery/
│   │   ├── checkpoint.go
│   │   └── recovery.go
│   ├── observability/
│   │   ├── logging.go
│   │   ├── metrics.go
│   │   └── tracing.go
│   └── worker/
│       ├── persistence_worker.go
│       └── archival_worker.go
├── migrations/
│   └── 000001_create_market_candles.sql
├── test/
│   ├── integration/
│   └── e2e/
├── configs/
│   └── config.example.yaml
├── Dockerfile
├── docker-compose.yml
├── Taskfile.yml
├── go.mod
├── go.sum
└── .env.example
```
