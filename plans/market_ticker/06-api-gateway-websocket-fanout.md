---
connie-title: Market Ticker API Gateway and WebSocket Fanout
---


# API Gateway and WebSocket Fanout

## 1. Introduction

The API Gateway is the delivery layer between the Market Ticker Service and frontend applications.

It provides two interfaces:

- **REST API:** Retrieves historical candle data from TimescaleDB.
- **WebSocket API:** Delivers live candle updates received through Redis Pub/Sub.

The API Gateway manages client connections, authentication, subscriptions and message delivery. It does not consume executed trades, calculate OHLCV values, finalize candles or act as permanent market data storage.

## 2. Architecture and Responsibilities

```mermaid
flowchart TD
    ME[Matching Engine] --> K[Kafka Executed Trades]
    K --> MT[Market Ticker Service]

    MT --> R[(Redis)]
    MT --> TS[(TimescaleDB)]

    R -->|Pub/Sub| RM[Redis Subscription Manager]
    RM --> FR[Local Fanout Router]

    FE[Frontend] -->|HTTP| REST[Historical REST API]
    REST --> TS
    TS --> REST

    FE <-->|WebSocket| WS[WebSocket Manager]
    WS --> SM[Subscription Manager]
    SM --> RM
    FR --> WS
    WS --> FE
```

| Component | Responsibility |
|---|---|
| REST API | Retrieves historical candles from TimescaleDB. |
| WebSocket Manager | Manages frontend connections. |
| Authentication Layer | Validates client identity and permissions. |
| Subscription Manager | Tracks local client subscriptions. |
| Redis Subscription Manager | Manages dynamic Redis channel subscriptions. |
| Message Router | Routes updates to matching local clients. |
| Connection Registry | Tracks active connections and their subscriptions. |
| Outbound Handler | Delivers updates without blocking other clients. |

The responsibilities remain separated:

- Matching Engine: Executes trades and publishes trade events.
- Market Ticker Service: Aggregates trades and manages candle lifecycle.
- Redis: Stores latest candle state and distributes live updates.
- TimescaleDB: Stores finalized historical candles.
- API Gateway: Delivers historical and live market data.
- Frontend: Displays historical and live candle information.

## 3. API Interface Design

The following routes are proposed examples and must be aligned with existing GridX API conventions.

### 3.1 Historical REST endpoint

```http
GET /api/market/candles
```

Example:

```http
GET /api/market/candles?market_id=BTC-USD&interval=5m&start_time=2026-12-20T10:00:00Z&end_time=2026-12-20T12:00:00Z&limit=500
```

Expected parameters:

| Parameter | Purpose |
|---|---|
| `market_id` | Requested market. |
| `interval` | Candle timeframe. |
| `start_time` | Beginning of historical range. |
| `end_time` | End of historical range. |
| `limit` | Maximum number of returned candles. |

The gateway validates parameters, enforces result limits and returns candles in chronological order.

### 3.2 WebSocket endpoint

```text
/ws/market
```

The persistent connection supports:

- Market and timeframe subscriptions.
- Unsubscription requests.
- Subscription acknowledgements and errors.
- Initial candle snapshots.
- Live candle updates and finalized candle notifications.
- Connection health checks.

Multiple subscriptions per connection may be supported within configured limits.

## 4. WebSocket Connection Lifecycle

The expected connection and subscription lifecycle is:

1. Client establishes a WebSocket connection.
2. Gateway authenticates the client and registers the connection.
3. Client requests a market and timeframe subscription.
4. Gateway validates the request and checks authorization.
5. Subscription Manager registers the client locally.
6. Redis Subscription Manager ensures the required channel is subscribed.
7. Gateway retrieves the latest candle snapshot from Redis.
8. Gateway sends the snapshot and begins forwarding newer updates.
9. Client may unsubscribe or request additional subscriptions.
10. Gateway cleans up all associated resources when the connection closes.

The connection registry must support cleanup after both normal and unexpected disconnections.

## 5. WebSocket Message Contracts

The following JSON messages are illustrative. Final event names and fields must be agreed with the frontend and Market Ticker Service.

### 5.1 Subscribe and unsubscribe

Subscribe:

```json
{
  "action": "subscribe",
  "market_id": "BTC-USD",
  "interval": "5m"
}
```

Unsubscribe:

```json
{
  "action": "unsubscribe",
  "market_id": "BTC-USD",
  "interval": "5m"
}
```

The gateway validates the market, timeframe, client permissions and subscription limits. Clients must never supply Redis channel names directly.

### 5.2 Subscription acknowledgement

```json
{
  "event": "subscription.confirmed",
  "market_id": "BTC-USD",
  "interval": "5m"
}
```

The acknowledgement confirms registration, not necessarily successful delivery of the initial snapshot.

### 5.3 Candle snapshot and live update

Both messages should carry the complete candle state.

Illustrative snapshot:

```json
{
  "event": "candle.snapshot",
  "market_id": "BTC-USD",
  "interval": "5m",
  "revision": 12,
  "candle": {
    "open_time": "2026-12-20T10:15:00Z",
    "close_time": "2026-12-20T10:20:00Z",
    "open": "87500.00",
    "high": "87650.00",
    "low": "87450.00",
    "close": "87600.00",
    "volume": "12.450",
    "trade_count": 38,
    "is_closed": false
  }
}
```

Illustrative live update:

```json
{
  "event": "candle.updated",
  "market_id": "BTC-USD",
  "interval": "5m",
  "revision": 13,
  "candle": {
    "open_time": "2026-12-20T10:15:00Z",
    "close_time": "2026-12-20T10:20:00Z",
    "open": "87500.00",
    "high": "87700.00",
    "low": "87450.00",
    "close": "87680.00",
    "volume": "13.120",
    "trade_count": 41,
    "is_closed": false
  }
}
```

The frontend updates the existing candle rather than appending a duplicate.

A finalized candle notification may use `candle.closed` with `is_closed: true`. Its contract must match the Market Ticker Service publication format.

### 5.4 Errors and heartbeats

Subscription errors should use structured codes and avoid exposing internal infrastructure details.

```json
{
  "event": "subscription.error",
  "market_id": "BTC-USD",
  "interval": "5m",
  "code": "UNSUPPORTED_INTERVAL",
  "message": "The requested candle interval is not supported."
}
```

Connection health may use WebSocket protocol-level Ping/Pong frames or application-level messages. The implementation should choose one consistent approach.

## 6. Dynamic Redis Subscription Management

Each API Gateway instance maintains its own mapping between Redis channels and local WebSocket clients.

For example:

```text
BTC-USD:5m
  ├── Client A
  ├── Client B
  └── Client C

ETH-USD:15m
  ├── Client D
  └── Client E
```

Use local reference counting:

1. First local subscriber joins: create the mapping and subscribe to Redis.
2. Additional clients join: reuse the existing Redis subscription.
3. A client leaves: remove it and decrement the reference count.
4. Reference count reaches zero: unsubscribe from Redis and remove the mapping.

This creates one Redis subscription per required market/timeframe channel per gateway instance, not one subscription per WebSocket client.

The detailed Redis key, channel and synchronization design is covered in `04-redis-hot-storage-and-pubsub.md`.

## 7. Message Routing and Snapshot Synchronization

### 7.1 Local fanout

When a Redis message arrives, the gateway:

1. Identifies the market and timeframe.
2. Validates the message structure.
3. Finds the corresponding local subscriber group.
4. Checks candle identity and revision.
5. Ignores stale or duplicate states.
6. Forwards the update to matching clients.

The gateway must not recalculate or modify candle values. It should not query TimescaleDB for every live update.

WebSocket writes must be isolated from Redis message processing so a slow client cannot block other clients. Per-client queues and backpressure handling are covered in `07-slow-client-and-backpressure.md`.

### 7.2 Snapshot and live update synchronization

Redis Pub/Sub is transient. A client subscribing while updates are arriving must not receive an older live state after a newer snapshot.

The proposed sequence is:

1. Register the client locally and ensure the Redis subscription is active.
2. Buffer incoming updates while retrieving the latest Redis snapshot.
3. Send the snapshot to the client.
4. Compare buffered updates with the snapshot revision.
5. Discard updates with older or equal revisions.
6. Forward newer updates and continue normal delivery.

Identify each candle using:

```text
market_id + interval + open_time
```

Revision comparisons apply only to the same candle identity. They must not be treated as a global ordering across markets or timeframes.

The frontend must also merge historical REST results and live messages using candle identity and revision to avoid duplicate or stale candles.

## 8. Multiple Gateway Instances

The API Gateway should support horizontal scaling.

Each instance independently manages:

- Its WebSocket connections.
- Its local subscriber registry.
- Its Redis channel subscriptions.
- Its client outbound delivery mechanisms.

Redis Pub/Sub delivers publications to every gateway instance currently subscribed to the relevant channel. Each instance forwards updates only to its own matching local clients.

Instances do not need shared in-memory connection registries. A gateway subscribes only to channels required by its local clients.

Redis Pub/Sub provides at-most-once delivery. Messages published during a gateway's Redis disconnection are not replayed, making fresh snapshot retrieval essential after recovery.

## 9. Recovery and Connection Cleanup

### 9.1 Redis interruption

When Redis connectivity is interrupted:

1. Detect the failure and mark affected subscriptions unavailable.
2. Keep valid WebSocket connections where possible.
3. Reconnect using the configured retry strategy.
4. Restore subscriptions for active local clients.
5. Retrieve fresh candle snapshots.
6. Synchronize snapshots with newly received updates.
7. Resume normal delivery.

### 9.2 Client disconnection

When a WebSocket client disconnects:

- Remove its connection record.
- Remove it from all subscriber groups.
- Decrement the corresponding reference counts.
- Unsubscribe from channels with no remaining local subscribers.
- Release client-specific queues and resources.

### 9.3 Gateway restart

A restarted instance rebuilds its local state as clients reconnect. It must recreate required Redis subscriptions and provide fresh snapshots rather than relying on previous in-memory connection state.

## 10. Security and Performance

The gateway must follow existing GridX authentication and authorization conventions.

Key requirements:

- Authenticate clients during connection establishment or through an explicitly defined authentication message.
- Avoid exposing credentials in URLs and application logs.
- Validate market, timeframe, permissions and subscription limits.
- Reject malformed JSON, unsupported actions and oversized messages.
- Construct Redis channel names internally.
- Use HTTPS and secure WebSockets (`wss://`) in production.
- Restrict Redis and TimescaleDB access to authorized backend services.

Performance controls should include configurable connection and subscription limits, efficient market/timeframe-to-client routing, Redis subscription reuse, and WebSocket-compatible load balancing.

Slow-client isolation, bounded queues, coalescing and write timeouts are specified separately in `07-slow-client-and-backpressure.md`.

## 11. Observability and Testing

Suggested gateway metrics:

| Metric | Purpose |
|---|---|
| Active WebSocket connections | Measure connected clients. |
| Connection and disconnection rates | Identify connection instability. |
| Active local and Redis subscriptions | Monitor subscription demand. |
| Subscription failures | Identify rejected or failed requests. |
| Redis message receive rate | Measure incoming updates. |
| WebSocket message send rate | Measure outgoing throughput. |
| Snapshot retrieval latency | Monitor initial delivery performance. |
| Message delivery latency | Measure gateway-to-client write latency. |
| Client queue depth | Identify slow consumers. |
| Redis reconnect count | Monitor connectivity instability. |
| Authentication failures | Detect unauthorized access. |

Testing should cover:

- Historical REST queries, validation, ordering and result limits.
- WebSocket authentication, connection lifecycle and cleanup.
- Subscription, unsubscription and reference-counting behaviour.
- Redis message routing and unrelated-client isolation.
- Snapshot/live synchronization and revision handling.
- Redis interruption, reconnection and fresh snapshot delivery.
- Multiple gateway instances and independent local registries.
- Slow-client behaviour and bounded outbound queues.

## 12. Implementation Contract Checklist

Before implementation, confirm:

- [ ] REST route, query parameters, response schema and pagination.
- [ ] WebSocket route, authentication and message contracts.
- [ ] Supported markets and candle intervals.
- [ ] Redis key and Pub/Sub channel naming conventions.
- [ ] Candle identity and revision semantics.
- [ ] Dynamic subscription and local reference-counting behaviour.
- [ ] Snapshot/live synchronization strategy.
- [ ] Connection limits, subscription limits and rate limits.
- [ ] Recovery, cleanup and backpressure behaviour.
- [ ] Metrics, logging and load-testing targets.

## 13. Summary

The API Gateway separates historical retrieval from real-time delivery:

- REST retrieves finalized historical candles from TimescaleDB.
- WebSockets deliver live candle states to frontend clients.
- Redis Pub/Sub distributes updates to subscribed gateway instances.
- Dynamic subscriptions and local reference counting avoid unnecessary Redis subscriptions.
- Snapshot synchronization and revision checks prevent stale updates from replacing newer states.
- Independent connection management and recovery support horizontal scaling.

The gateway remains a delivery layer rather than a candle-processing or persistence component. This keeps frontend connection management separate from the Market Ticker Service and its data pipeline.
