---
connie-title: Market Ticker Production Readiness
---


# Production Readiness

## 1. Introduction

The Market Ticker consumes executed trades, aggregates OHLCV candles, stores latest state, persists historical data and distributes real-time updates.

Before production deployment, the implementation must satisfy requirements for deployment, configuration, security, scalability, reliability, performance and observability.

Actual settings must be validated against existing GridX infrastructure and service contracts.

## 2. Production Architecture

```mermaid
flowchart TD
    A[Matching Engine] --> B[Kafka]
    B --> C[Market Ticker]
    C --> D[Candle Aggregation]
    D --> E[Redis Latest State]
    D --> F[TimescaleDB]
    D --> G[Finalized Candle Kafka]
    E --> H[Redis Pub/Sub]
    H --> I[API Gateway]
    I --> J[WebSocket Clients]
    G --> K[Cold Storage Sink]
    K --> L[MinIO]
    C --> M[Prometheus]
    I --> M
    M --> N[Grafana]
```

| Component | Responsibility |
|---|---|
| Matching Engine | Publishes executed trades |
| Kafka | Durable event transport |
| Market Ticker | Validates trades and aggregates candles |
| Redis | Latest mutable candle state and Pub/Sub |
| TimescaleDB | Finalized historical candles |
| Cold-storage sink | Archives finalized candles |
| MinIO | Archived market data |
| API Gateway | Client subscriptions and WebSocket delivery |
| Prometheus/Grafana | Monitoring and dashboards |

The ticker must remain independent of frontend connections. The gateway owns client connection management and fanout.

## 3. Deployment and Configuration

Deploy the ticker and API Gateway as independently managed, containerized services.

Containers should use reproducible builds, non-root execution where possible, environment-based configuration, health checks and graceful shutdown.

Required infrastructure includes Kafka, Redis, TimescaleDB, MinIO, Prometheus and Grafana. Prefer existing GridX infrastructure where appropriate.

Maintain separate configurations for development, CI, staging and production.

Externalize Kafka topics, consumer groups, Redis connections, database credentials, candle intervals, processing settings, gateway limits and observability configuration.

Validate required configuration at startup. Never commit production credentials or expose secrets in logs.

## 4. Security Requirements

- Authenticate and authorize service-to-service connections.
- Restrict Kafka, Redis, TimescaleDB and MinIO network access.
- Store credentials through the approved secrets-management mechanism.
- Protect metrics endpoints and operational dashboards.
- Enforce WebSocket authentication and authorization where required.
- Validate market identifiers, intervals and subscription requests.
- Validate trade identifiers, prices, quantities, timestamps and event versions.
- Avoid logging passwords, tokens and sensitive connection details.

Security settings must follow the existing GridX infrastructure model.

## 5. Scalability Strategy

Scale components according to measured bottlenecks.

| Component | Scaling consideration |
|---|---|
| Kafka/Ticker | Partition count, consumer capacity and per-market ordering |
| Redis | Memory, CPU, connections, latency and key distribution |
| API Gateway | Horizontal instances, WebSocket connections and fanout |
| TimescaleDB | Write throughput, indexes, retention and storage growth |
| MinIO | Archive volume, object layout and retrieval capacity |
| Cold-storage sink | Consumer capacity and upload throughput |

Partition executed trades by market to preserve per-market ordering. Additional ticker instances only improve parallelism when sufficient Kafka partitions exist.

Gateway instances independently manage local clients and dynamically subscribe to required Redis channels.

Avoid adding infrastructure before measurements demonstrate a need.

## 6. Reliability and Recovery

Production configuration must address:

- Kafka replication, acknowledgements, retention and offset management.
- Redis reconnection, resubscription and latest-state refresh.
- TimescaleDB backups, restoration and persistence retries.
- Ticker recovery from durable events and recoverable state.
- Gateway reconnection and snapshot delivery.
- Cold-storage retry and archival recovery.

Support graceful shutdown, bounded retries, connection timeouts and health checks.

Define and validate Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO), along with checkpoint frequency, Kafka retention and acceptable persistence delays.

See `08-recovery-and-failure-handling.md` for detailed recovery requirements.

## 7. Data Consistency

Use a consistent candle identity:

`(market_id, interval, open_time)`

Maintain consistent identity and revision handling across Redis, TimescaleDB, Kafka, MinIO and API responses.

- Older revisions must not overwrite newer state.
- Candle boundaries must use UTC and agreed exclusive-end semantics.
- Prices and quantities must preserve required financial precision.
- Historical and live updates must be merged using candle identity and revision.
- Database writes and Kafka publication must use an explicit recoverable coordination strategy.

Do not assume independent infrastructure operations are automatically atomic.

## 8. Performance Requirements

Establish measurable targets for:

- Expected and peak trades per second.
- Supported market and interval counts.
- Kafka consumer lag and processing latency.
- Concurrent WebSocket connections.
- End-to-end update latency.
- Snapshot retrieval time.
- Persistence delay and historical query latency.
- Archive completion time and storage growth.

Validate targets through realistic load tests. Record p50, p95 and p99 latency, throughput, CPU, memory, Kafka lag and database performance.

## 9. Deployment and Release Management

The release pipeline should:

1. Retrieve the approved source revision.
2. Run formatting, static analysis and tests.
3. Build and scan the container image.
4. Publish a versioned image.
5. Deploy to the target environment.
6. Verify service readiness.

Expose application version, Git commit and build information.

Support rolling deployments, Kafka consumer rebalancing, gateway reconnection and rollback.

Schema changes must follow an agreed compatibility strategy so Matching Engine and downstream consumers remain compatible.

## 10. Backup, Retention and Archival

Define Kafka retention for downtime and replay, TimescaleDB backup and restore procedures, Redis persistence settings, and MinIO archival policies.

MinIO archival must specify object naming, format, retention, access controls and upload verification.

Test restoration rather than assuming that successful backup creation guarantees recoverability.

Redis persistence may reduce recovery time but must not replace the ticker's durable recovery mechanism.

## 11. Operational Readiness

Document runbooks for:

- Kafka consumer lag and stalled processing.
- Redis outages and subscription recovery.
- TimescaleDB persistence failures.
- WebSocket delivery degradation and slow clients.
- Cold-storage backlog and failed uploads.

Runbooks should explain diagnosis, recovery actions and how to verify that processing and backlogs have returned to normal.

## 12. Production Readiness Checklist

### Architecture and correctness

- [ ] Confirm Matching Engine topic, event schema and partition key.
- [ ] Approve candle intervals, boundaries and late-trade policy.
- [ ] Define revision and recovery semantics.
- [ ] Confirm Redis, database, REST and WebSocket contracts.
- [ ] Verify OHLCV, persistence and live delivery.

### Reliability and performance

- [ ] Test Kafka replay and ticker recovery.
- [ ] Test Redis and TimescaleDB outages.
- [ ] Test gateway and sink recovery.
- [ ] Validate slow-client isolation.
- [ ] Measure expected and peak throughput.
- [ ] Document scaling limits and RTO/RPO.

### Security and operations

- [ ] Secure credentials and service communication.
- [ ] Restrict infrastructure network access.
- [ ] Configure WebSocket security.
- [ ] Configure Prometheus and Grafana.
- [ ] Create operational alerts and runbooks.
- [ ] Test backup restoration.
- [ ] Document deployment and rollback procedures.

## 13. Outstanding Architecture Decisions

The following must be confirmed before production readiness:

| Area | Required decision |
|---|---|
| Trade ingestion | Actual topic, schema and partition key |
| Aggregation | Supported intervals and late-trade policy |
| Revisions | Generation and comparison rules |
| Recovery | Checkpoint and Kafka replay coordination |
| Persistence | Durable database/Kafka handoff strategy |
| Redis | Atomic state update and publication requirements |
| API | Final REST and WebSocket contracts |
| Cold storage | Archive format and object naming |
| Capacity | Throughput, connection and storage targets |
| Operations | RTO, RPO, retention and alert thresholds |

These remain decisions to validate, not completed implementation guarantees.

## 14. Conclusion

Production readiness requires more than successful candle aggregation.

The implementation must demonstrate correct market data, durable processing, recoverable persistence, reliable real-time delivery, secure infrastructure, independent scaling and effective monitoring.

Once outstanding contracts and operational decisions are confirmed, this architecture and the accompanying technical documents can serve as the reference for implementation, review, testing and deployment.
