---
connie-title: Market Ticker Architecture and Data Flow
---


---

connie-title: Market Ticker - Architecture and Data Flow
---

# Market Ticker - Architecture and Data Flow

## 1. Introduction

The Market Ticker Service transforms successfully executed energy trades into time-based OHLCV (Open, High, Low, Close, Volume) candles.

It consumes executed-trade events from Apache Kafka, aggregates candle data, maintains the latest candle state in Redis and persists finalized candles in TimescaleDB.

Live updates are distributed to frontend clients through Redis Pub/Sub and the API Gateway's WebSocket connections. Finalized candle events are also published to Kafka for independent cold-storage ingestion into MinIO.

The architecture separates trade processing, candle aggregation, storage, client delivery and archival operations into independent responsibilities.

## 2. Architectural Objectives

The architecture aims to provide:

- **Reliable processing:** Process executed trades from a durable Kafka event stream while preventing duplicate trade processing.
- **Low-latency access:** Use Redis for retrieving and distributing the latest candle state.
- **Historical availability:** Persist finalized candles in TimescaleDB for historical chart queries.
- **Independent client delivery:** Keep WebSocket connection management and frontend delivery within the API Gateway.
- **Slow-client isolation:** Use bounded outbound queues and latest-state coalescing to prevent slow clients from affecting other connections.
- **Independent archival:** Publish finalized candles to Kafka so a separate component can handle batching and MinIO uploads.

## 3. System Architecture

The Market Ticker Service sits between the Matching Engine's executed-trade stream and the platform's market-data consumers.

### 3.1 Architecture Diagram

```mermaid
flowchart TB

    subgraph Trading["Trading Domain"]
        OM["Order Management Service"]
        ME["Matching Engine"]
    end

    subgraph Events["Event Platform"]
        KT[("Kafka: Executed Trades")]
        KC[("Kafka: Finalized Candles")]
    end

    MT["Market Ticker Service"]

    subgraph Storage["Storage"]
        R[("Redis")]
        TS[("TimescaleDB")]
        M[("MinIO")]
    end

    subgraph Delivery["Client Delivery"]
        AG["API Gateway"]
        FE["Frontend Clients"]
    end

    SINK["Cold-Storage Ingestion"]

    OM --> ME
    ME --> KT
    KT --> MT

    MT --> R
    MT --> TS
    MT --> KC

    R --> AG
    AG --> FE

    KC --> SINK
    SINK --> M
```

### 3.2 Component Responsibilities

| Component | Responsibility |
|---|---|
| Order Management Service | Manages buy and sell orders. |
| Matching Engine | Matches orders, executes trades and produces executed-trade events. |
| Kafka | Transports executed trades and finalized candle events. |
| Market Ticker Service | Validates trades, aggregates OHLCV candles and manages candle updates. |
| Redis | Stores the latest mutable candle state and distributes live update notifications. |
| TimescaleDB | Stores finalized candles for historical queries. |
| Cold-storage ingestion | Consumes finalized candle events, batches records and writes objects to MinIO. |
| API Gateway | Manages WebSocket connections, subscriptions and live client delivery. |
| Frontend | Displays live and historical market data. |
| MinIO | Stores long-term candle datasets. |

The Market Ticker Service does not execute trades, manage frontend connections or directly upload files to MinIO.

## 4. End-to-End Data Flow

### 4.1 Trade Execution

The Matching Engine executes a trade and publishes an event to the designated Kafka executed-trade topic.

The event must contain the information required for candle aggregation, including:

- Unique trade identifier.
- Market identifier.
- Execution price.
- Executed energy quantity.
- Execution timestamp.

### 4.2 Trade Consumption and Aggregation

The Market Ticker Service consumes the event and:

1. Validates the event.
2. Checks for duplicate trade identifiers.
3. Determines the applicable market and candle timeframe.
4. Updates the corresponding OHLCV candle.
5. Maintains the latest candle revision.

Kafka partitioning by market provides ordering within each market's partition. The execution timestamp, rather than Kafka arrival time, determines the candle window.

### 4.3 Latest State and Live Distribution

The service writes the updated candle state to Redis and publishes a live update through the corresponding Redis Pub/Sub channel.

API Gateway instances subscribed to that channel receive the update and forward it to their relevant local WebSocket clients.

Redis keys provide retrievable latest state, while Pub/Sub provides transient notifications. Pub/Sub messages are not a durable history.

### 4.4 Finalization and Persistence

When a candle's time window ends, the service finalizes the candle.

The finalized record is:

- Persisted in TimescaleDB for historical queries.
- Published to a separate Kafka topic for downstream consumers.

The cold-storage ingestion component consumes finalized candle events, batches records and writes the resulting datasets to MinIO.

The exact persistence, publication and Kafka offset coordination strategy must ensure that retries and restarts do not cause unrecoverable data loss or duplicate accumulation.

## 5. Real-Time and Historical Data Paths

The architecture separates live client delivery from historical data retrieval.

### 5.1 Real-Time Path

```mermaid
flowchart LR

    K[("Kafka")]
    MT["Market Ticker"]
    R[("Redis Latest State")]
    P[("Redis Pub/Sub")]
    AG["API Gateway"]
    WS["WebSocket"]
    FE["Frontend"]

    K --> MT
    MT --> R
    MT --> P
    P --> AG
    AG --> WS
    WS --> FE
```

Redis provides the latest candle snapshot and live update notifications. The API Gateway distributes updates to connected frontend clients.

### 5.2 Historical and Archival Path

```mermaid
flowchart TD

    K[("Kafka: Executed Trades")]
    MT["Market Ticker"]
    F["Finalized Candle"]

    TS[("TimescaleDB")]
    KC[("Kafka: Finalized Candles")]
    S["Cold-Storage Ingestion"]
    M[("MinIO")]

    K --> MT
    MT --> F
    F --> TS
    F --> KC
    KC --> S
    S --> M
```

TimescaleDB supports operational historical queries, while MinIO provides long-term object storage through an independent ingestion pipeline.

## 6. Storage Responsibilities

| Component | Stored data | Purpose |
|---|---|---|
| Kafka executed-trade topic | Executed trade events | Durable event processing and replay. |
| Redis keys | Latest mutable candles | Low-latency snapshot retrieval. |
| Redis Pub/Sub | Candle update notifications | Live API Gateway distribution. |
| TimescaleDB | Finalized candle records | Historical chart queries. |
| Kafka finalized-candle topic | Finalized candle events | Downstream archival ingestion. |
| MinIO | Batched candle datasets | Long-term storage and analytics. |

Important consistency boundaries:

- Duplicate executed trades must not increase candle volume more than once.
- Candle revisions must prevent older updates from replacing newer state.
- Redis Pub/Sub must not be treated as durable storage.
- Finalized candle persistence and publication must tolerate retries and recovery.
- TimescaleDB, rather than Redis, provides the historical query source.

## 7. Key Architectural Decisions

| Area | Decision | Reason |
|---|---|---|
| Latest candle storage | Redis | Fast access to the latest mutable candle state. |
| Historical candle storage | TimescaleDB | Persistent time-series queries. |
| Live update distribution | Redis Pub/Sub | Decouples ticker processing from API Gateway instances. |
| WebSocket ownership | API Gateway | Keeps client connection management outside the ticker service. |
| Slow-client handling | Bounded queues with latest-state coalescing | Prevents slow clients from blocking live delivery. |
| Gateway subscriptions | Dynamic subscriptions with local reference counts | Avoids unnecessary subscriptions within each gateway instance. |
| Cold-storage ingestion | Separate Kafka consumer/sink | Keeps file generation and MinIO uploads outside the ticker service. |

### 7.1 Important Reliability Considerations

- Kafka provides the durable executed-trade input stream.
- Redis stores the latest state, but Pub/Sub notifications can be missed during disconnections.
- API Gateway instances must recover by resubscribing and retrieving fresh candle snapshots.
- Slow-client coalescing applies to outbound mutable candle updates, not incoming trade events or historical persistence.
- Finalized candle writes and Kafka publication require a recovery-safe processing strategy.

## 8. Scaling and Failure Isolation

The main components can scale independently:

- **Market Ticker:** Scale consumers according to Kafka partition count and trade-processing throughput.
- **API Gateway:** Scale horizontally according to WebSocket connection volume.
- **Redis:** Monitor latest-state operations, Pub/Sub throughput and memory usage.
- **TimescaleDB:** Tune historical query performance, indexing and retention.
- **Cold-storage ingestion:** Scale independently according to Kafka consumption and object-storage throughput.

Failures should remain isolated wherever possible. For example, a MinIO outage should affect archival ingestion rather than block live candle aggregation. Similarly, a slow WebSocket client should not block updates to other clients.

Recovery procedures and component-specific failure handling are documented separately.

## 9. Interface Boundaries

| Producer | Consumer | Data | Transport |
|---|---|---|---|
| Matching Engine | Market Ticker | Executed trades | Kafka |
| Market Ticker | Redis | Latest candle state | Redis commands |
| Market Ticker | API Gateway | Live candle updates | Redis Pub/Sub |
| Market Ticker | TimescaleDB | Finalized candles | Database connection |
| Market Ticker | Cold-storage ingestion | Finalized candle events | Kafka |
| API Gateway | Frontend | Live updates | WebSocket |
| Frontend | Historical market-data API | Historical candle requests | HTTP |
| Cold-storage ingestion | MinIO | Candle datasets | Object storage API |

Topic names, schemas, API paths, Redis key formats and database structures must be aligned with the actual GridX service contracts before implementation.

## 10. Detailed Documentation

The following documents describe each part of the architecture in greater detail.

| Document | Subject |
|---|---|
| [01 - Architecture and Data Flow](01-architecture-and-data-flow.md) | Overall system architecture and component responsibilities. |
| [02 - Kafka Trade Consumption](02-kafka-trade-consumption.md) | Executed-trade events, consumers, ordering and offset management. |
| [03 - Candle Aggregation](03-candle-aggregation.md) | OHLCV calculations, timeframe boundaries and candle lifecycle. |
| [04 - Redis Hot Storage and Pub/Sub](04-redis-hot-storage-and-pubsub.md) | Latest candle state and live update distribution. |
| [05 - TimescaleDB Historical Storage](05-timescaledb-historical-storage.md) | Finalized candle persistence and historical queries. |
| [06 - API Gateway WebSocket Fanout](06-api-gateway-websocket-fanout.md) | Client subscriptions and WebSocket delivery. |
| [07 - Slow Clients and Backpressure](07-slow-client-and-backpressure.md) | Bounded queues, update coalescing and slow-client isolation. |
| [08 - Recovery and Failure Handling](08-recovery-and-failure-handling.md) | Restart recovery, retries and consistency. |
| [09 - Testing and Observability](09-testing-and-observability.md) | Validation, metrics, dashboards and testing strategy. |
| [10 - Production Readiness](10-production-readiness.md) | Deployment requirements and production-readiness checks. |

## 11. Summary

The Market Ticker architecture transforms executed trades into live and historical market data through clearly separated responsibilities.

- The Matching Engine produces executed trades.
- Kafka provides durable trade-event transport.
- The Market Ticker Service generates OHLCV candles.
- Redis maintains the latest candle state and distributes live notifications.
- TimescaleDB stores finalized historical candles.
- A separate Kafka ingestion pipeline archives finalized candles to MinIO.
- The API Gateway delivers live updates to frontend clients through WebSockets.

This separation provides a foundation for scalable candle processing, low-latency market updates, historical data access and independent archival operations.
