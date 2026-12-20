---
connie-title: Market Ticker Architecture
---


---

connie-title: Introduction to Market Ticker Service
---

# Introduction to Market Ticker Service

The Market Ticker Service is responsible for transforming executed trades produced by the Matching Engine into time-based market candles. These candles provide a consolidated representation of market price movements and traded energy volumes over configurable time intervals.

The service consumes executed trade events from Apache Kafka, aggregates them into OHLCV (Open, High, Low, Close, Volume) candles, maintains the latest candle state in Redis, persists finalized candles in TimescaleDB, and publishes finalized candle events back to Kafka for downstream cold-storage ingestion.

The API Gateway consumes live candle updates through Redis Pub/Sub and distributes them to connected frontend clients over WebSockets.

The architecture separates real-time candle processing, hot storage, historical persistence, cold-storage ingestion and frontend delivery into independent responsibilities.

## What Does This Service Do?

The Market Ticker Service performs the following operations:

1. **Consume Executed Trades**

   Listens to the designated Kafka topic containing successfully executed trades produced by the Matching Engine.

2. **Validate and Process Trade Events**

   Validates incoming trade events, identifies duplicate events using unique trade identifiers, and processes trades according to their market and execution timestamps.

3. **Aggregate Market Candles**

   Calculates OHLCV values for each supported timeframe. Every qualifying executed trade updates the corresponding candle's open, high, low, close and volume values.

4. **Maintain Latest Candle State in Redis**

   Stores the latest mutable candle state in Redis. As new trades are executed, the corresponding active candles are updated to reflect the latest market activity.

5. **Publish Live Candle Updates**

   Publishes updated candle information through Redis Pub/Sub channels. API Gateway instances subscribe to the relevant channels and distribute the updates to their connected frontend clients through WebSockets.

6. **Persist Finalized Candles in TimescaleDB**

   Stores finalized candles in TimescaleDB for historical market-data retrieval. This provides a persistent source for historical chart data independently of Redis Pub/Sub.

7. **Publish Finalized Candles to Kafka**

   Publishes finalized candle events to a dedicated Kafka topic. A separate cold-storage ingestion component consumes these events, batches them into suitable file formats and stores them in MinIO.

8. **Support Reliable Processing and Recovery**

   Uses Kafka's durable event stream, unique trade identifiers, persisted candle records and controlled offset management to support recovery after service restarts and temporary infrastructure failures.

## Data Format

### OHLCV Candle Structure

Each candle represents executed trading activity within a specific market and time window.

The candle contains the following fields:

| Field | Data Type | Description |
|---|---|---|
| `open_time` | Integer | Unix timestamp in seconds representing the beginning of the candle window. |
| `close_time` | Integer | Unix timestamp in seconds representing the final second of the candle window. |
| `is_closed` | Boolean | Indicates whether the candle is still active or has been finalized. |
| `open` | Decimal | Execution price of the first qualifying trade in the candle window. |
| `high` | Decimal | Highest execution price recorded within the candle window. |
| `low` | Decimal | Lowest execution price recorded within the candle window. |
| `close` | Decimal | Execution price of the latest qualifying trade in the candle window. |
| `volume` | Decimal | Total executed energy volume within the candle window, measured in kWh. |
| `trade_count` | Integer | Number of qualifying executed trades included in the candle. |

### Example: 15-Minute Candle

The following example illustrates an active 15-minute candle.

```json
{
    "symbol": "GRID_A_GRID_B",
    "interval": "15m",
    "open_time": 1782504000,
    "close_time": 1782504899,
    "is_closed": false,
    "open": 14.50,
    "high": 18.25,
    "low": 12.10,
    "close": 15.10,
    "volume": 2450.75,
    "trade_count": 142
}
```

**Field interpretation:**

- `symbol` identifies the market associated with the candle. The actual market identifier must follow the Matching Engine's market naming convention.
- `interval` identifies the candle timeframe.
- `open_time` and `close_time` define the candle's time boundaries.
- `is_closed` indicates whether the candle is still receiving trades.
- `open`, `high`, `low` and `close` represent the price movements within the interval.
- `volume` represents the accumulated executed energy volume.
- `trade_count` represents the number of executed trades contributing to the candle.

**Important:** The example values are illustrative. The final event schema, field naming conventions, numeric precision and market identifier must be consistent across the Matching Engine, Market Ticker Service and downstream consumers.

### Candle Lifecycle

A candle has two logical states:

**1. Active Candle**

- The candle's time window is still open.
- New executed trades can modify its OHLCV values.
- Updated candle state is written to Redis.
- Live revisions are distributed through Redis Pub/Sub.
- `is_closed` remains `false`.

**2. Finalized Candle**

- The candle's time window has ended.
- Its OHLCV values are finalized.
- The finalized record is persisted in TimescaleDB.
- A finalized candle event is published to Kafka for cold-storage ingestion.
- `is_closed` becomes `true`.

A finalized candle is not modified through ordinary live trade processing. Any exceptional late-event correction must follow an explicitly defined correction and revision policy.

## Supported Timeframes

The candle aggregator supports configurable timeframes.

The initial proposed timeframe set is:

| Timeframe | Identifier | Duration |
|---|---|---|
| 5 minutes | `5m` | 5 minutes |
| 15 minutes | `15m` | 15 minutes |
| 30 minutes | `30m` | 30 minutes |
| 1 hour | `1h` | 1 hour |
| 4 hours | `4h` | 4 hours |
| 1 day | `1d` | 1 day |
| 1 week | `1w` | 1 week |
| 1 month | `1M` | Calendar month |

All candle boundaries use UTC to avoid inconsistencies caused by local timezone changes.

Fixed-duration intervals are aligned to their corresponding UTC boundaries. Weekly and monthly candles follow calendar-based UTC boundaries rather than being treated as fixed numbers of seconds.

The timeframe list is the initial proposed configuration. Additional intervals can be introduced through configuration without changing the overall architecture.

## High-Level Architecture and Data Flow

The following diagram illustrates the complete data flow, including trade ingestion, candle aggregation, hot storage, historical persistence, live delivery and cold-storage ingestion.

```mermaid
flowchart TD

    %% Trade Event Source
    MatchingEngine["Matching Engine"]
    KafkaTrades[("Kafka Topic:<br/>Executed Trades")]

    MatchingEngine -->|"Publish executed trade events"| KafkaTrades

    %% Market Ticker Service
    subgraph MarketTickerService["Market Ticker Service"]

        Consumer["Kafka Trade Consumer"]

        Validation["Trade Validation<br/>and Deduplication"]

        Aggregator["Candle Aggregator<br/>OHLCV Calculation"]

        Finalizer["Candle Finalization"]

        Consumer --> Validation
        Validation --> Aggregator
        Aggregator --> Finalizer

    end

    KafkaTrades -->|"Consume trade events"| Consumer

    %% Hot Storage and Live Distribution
    RedisHot[("Redis<br/>Latest Candle State")]
    RedisPubSub[("Redis Pub/Sub<br/>Live Candle Updates")]

    Aggregator -->|"Update active candle state"| RedisHot
    Aggregator -->|"Publish candle revisions"| RedisPubSub

    %% Historical Storage
    TimescaleDB[("TimescaleDB<br/>Finalized Historical Candles")]

    Finalizer -->|"Persist finalized candles"| TimescaleDB

    %% Cold Storage Pipeline
    KafkaCandles[("Kafka Topic:<br/>market-candles")]
    SinkTool["Cold Storage Sink<br/>Kafka Connect / Vector"]
    MinIO[("MinIO<br/>Cold Storage")]

    Finalizer -->|"Publish finalized candle events"| KafkaCandles

    KafkaCandles -->|"Consume and batch"| SinkTool
    SinkTool -->|"Write historical datasets"| MinIO

    %% Client Delivery
    subgraph ClientDelivery["Real-Time Client Delivery"]

        APIGateway["API Gateway"]

        WebSocket["WebSocket Connections"]

        Frontend["Frontend UI / Clients"]

        APIGateway -->|"Forward live updates"| WebSocket
        WebSocket --> Frontend

    end

    RedisPubSub -->|"Subscribe to active channels"| APIGateway

    %% Historical Query Path
    Frontend -.->|"Historical candle request"| APIGateway
    APIGateway -.->|"Query historical data"| TimescaleDB

```

### Data Flow Explanation

**1. Executed Trade Production**

The Matching Engine publishes successfully executed trade events to Kafka. Each event contains the information required to identify the market, execution price, executed quantity, execution timestamp and unique trade identifier.

**2. Trade Consumption and Validation**

The Market Ticker Service consumes the executed trade events. It validates the required fields and identifies previously processed events to prevent duplicate aggregation.

**3. Candle Aggregation**

The validated trade is processed by the candle aggregator. The aggregator identifies the applicable timeframe windows and updates their OHLCV values.

**4. Redis Hot Storage**

The updated active candle state is stored in Redis. This provides a fast retrieval mechanism for the latest candle snapshot.

**5. Redis Pub/Sub Distribution**

The Market Ticker Service publishes updated candle revisions through Redis Pub/Sub. API Gateway instances with active subscriptions receive these updates.

**6. WebSocket Delivery**

The API Gateway forwards the received updates to relevant frontend clients through their WebSocket connections. Each gateway maintains its own local subscription state and handles slow clients independently.

**7. TimescaleDB Persistence**

When a candle is finalized, its completed OHLCV record is persisted in TimescaleDB. This supports historical market-data retrieval.

**8. Kafka Finalized-Candle Publication**

The finalized candle is published to the `market-candles` Kafka topic.

**9. MinIO Cold-Storage Ingestion**

A separate sink consumes finalized candle events, batches them into suitable storage files and writes them to MinIO.

This separation keeps cold-storage ingestion independent from real-time candle aggregation.

## Storage Responsibilities

The Market Ticker architecture uses three storage tiers.

### 1. Hot Storage - Redis

Redis maintains the latest mutable candle state and supports live update distribution.

Responsibilities:

- Store the latest candle for each market and timeframe.
- Update active candles as new trades are processed.
- Provide candle snapshots for newly connected WebSocket clients.
- Distribute live candle updates through Pub/Sub.

Redis Pub/Sub is transient and does not guarantee message delivery to disconnected subscribers. Redis must therefore be treated as the latest-state store and notification mechanism, not as the durable historical source.

### 2. Warm Storage - TimescaleDB

TimescaleDB stores finalized historical candles.

Responsibilities:

- Persist finalized OHLCV records.
- Support historical candle queries.
- Provide data for frontend chart initialization and historical navigation.
- Support time-range queries and historical analysis.

The API Gateway or the relevant backend API retrieves historical candles from this storage layer.

### 3. Cold Storage - MinIO

MinIO stores long-term historical candle datasets.

Responsibilities:

- Retain historical candle data beyond the operational hot and warm storage requirements.
- Support analytical workloads.
- Provide datasets for future data-processing and machine-learning pipelines.

The Market Ticker Service does not write directly to MinIO. A separate Kafka-based ingestion component handles batching and object-storage writes.

## Key Architectural Decisions

### 1. Redis for Latest Candle State

Redis is responsible for the latest mutable candle state.

The service does not need to repeatedly retrieve the active candle from TimescaleDB whenever a new trade arrives.

TimescaleDB remains responsible for finalized historical records.

### 2. Redis Pub/Sub for Live Distribution

Redis Pub/Sub is used to distribute live candle revisions to API Gateway instances.

The API Gateway does not need to maintain a separate Kafka consumer for every frontend market subscription.

Since Pub/Sub is transient, the gateway retrieves a fresh Redis snapshot when establishing or restoring a subscription.

### 3. Dynamic API Gateway Redis Subscriptions

Each API Gateway instance maintains local reference counts for its Redis channel subscriptions.

- The first local WebSocket client requesting a market/timeframe causes the gateway to subscribe to that Redis channel.
- Additional clients reuse the existing gateway subscription.
- When the final local client disconnects from that stream, the gateway unsubscribes.
- Each gateway replica manages its subscriptions independently.

This avoids maintaining unnecessary Redis subscriptions for markets that have no connected clients on a particular gateway instance.

### 4. Slow WebSocket Client Isolation

Each WebSocket connection uses a bounded outbound message queue.

If a client cannot consume updates quickly enough, pending mutable candle updates are coalesced by market and timeframe. The newest revision replaces older pending revisions for the same stream.

Persistently unhealthy clients are disconnected using configured write deadlines and connection-management rules.

This policy applies only to outbound live WebSocket updates. It does not allow Kafka trade events to be discarded or candle aggregation to be skipped.

### 5. Separate Cold-Storage Ingestion

The Market Ticker Service publishes finalized candles to Kafka.

A separate ingestion component batches these events and writes them to MinIO.

This prevents object-storage operations, file generation and upload retries from increasing the responsibility and complexity of the real-time ticker service.

## Detailed Architecture Documentation

The following documents describe the individual components and their implementation design.

| Document | Description |
|---|---|
| [01 - Architecture and Data Flow](01-architecture-and-data-flow.md) | Detailed system architecture, component boundaries and end-to-end processing. |
| [02 - Kafka Trade Consumption](02-kafka-trade-consumption.md) | Kafka consumer configuration, event validation, partitioning, ordering and deduplication. |
| [03 - Candle Aggregation](03-candle-aggregation.md) | OHLCV calculation, timeframe boundaries, candle revisions and finalization. |
| [04 - Redis Hot Storage and Pub/Sub](04-redis-hot-storage-and-pubsub.md) | Redis key structure, latest-state updates and Pub/Sub distribution. |
| [05 - TimescaleDB Historical Storage](05-timescaledb-historical-storage.md) | Historical candle schema, persistence and retrieval. |
| [06 - API Gateway WebSocket Fanout](06-api-gateway-websocket-fanout.md) | Dynamic Redis subscriptions, WebSocket lifecycle and client fanout. |
| [07 - Slow Client and Backpressure](07-slow-client-and-backpressure.md) | Bounded queues, update coalescing and slow-client isolation. |
| [08 - Recovery and Failure Handling](08-recovery-and-failure-handling.md) | Kafka replay, restart recovery, Redis reconnection and persistence consistency. |
| [09 - Testing and Observability](09-testing-and-observability.md) | Unit tests, integration tests, monitoring and operational metrics. |
| [10 - Production Readiness](10-production-readiness.md) | Deployment, configuration, horizontal scaling and production-readiness requirements. |
