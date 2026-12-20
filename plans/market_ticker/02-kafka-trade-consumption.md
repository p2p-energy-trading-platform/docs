---
connie-title: Market Ticker Kafka Trade Consumption
---


---

connie-title: Market Ticker - Kafka Trade Consumption
---

# Market Ticker - Kafka Trade Consumption

## 1. Introduction

Apache Kafka acts as the durable event transport layer between the GridX Matching Engine and the Market Ticker Service.

Whenever the Matching Engine successfully executes a trade, it publishes an executed-trade event to Kafka. The ticker consumes these events, validates them and passes valid trades to the Candle Aggregation Engine.

This document defines the Kafka integration, event requirements, partitioning, consumer behaviour, duplicate detection and offset management.

Actual topic names, event schemas and field names must follow the existing GridX implementation and shared contracts.

## 2. Component Responsibilities

| Component | Responsibility |
|---|---|
| Matching Engine | Publishes successfully executed trades with stable identifiers and execution details. |
| Kafka | Provides durable event transport, partition ordering, consumer groups and replay. |
| Market Ticker | Consumes, validates and deduplicates events before candle aggregation. |

The Matching Engine remains the authoritative source of trade execution information. Events must represent completed executions, not order submissions or unexecuted orders.

Kafka provides partition-level ordering but does not guarantee application-level duplicate-free processing.

## 3. Kafka Topic and Partitioning

### 3.1 Executed-Trade Topic

The ticker consumes events from the topic containing successfully executed trades.

The existing GridX naming convention must be reused. `completed-trades` is used as an illustrative topic name, not a confirmed deployed name.

| Configuration | Requirement |
|---|---|
| Partitions | Support parallel processing across markets. |
| Message key | Stable market identifier. |
| Replication | Appropriate deployment-level replication. |
| Retention | Sufficient for recovery and replay. |
| Cleanup policy | Preserve required trade events. |

Final partition count, replication factor and retention must reflect workload and recovery requirements.

### 3.2 Market-Based Partitioning

The Matching Engine should publish trades using the market identifier as the Kafka message key.

For example: `GRID_A_GRID_B`.

This routes trades for the same market to the same partition under a stable partitioning configuration.

Kafka guarantees ordering within a partition, not across partitions. This allows same-market processing to remain ordered while different markets are processed concurrently.

### 3.3 Consumer Group

The Market Ticker Service uses a dedicated consumer group. All replicas participating in the same logical workload share its group identifier.

Kafka distributes partitions among active consumers. The number of consumers cannot provide more partition-level parallelism than the number of assigned partitions.

```mermaid
flowchart TB
    K[("Executed Trades Topic")]
    P0["Partition 0"]
    P1["Partition 1"]
    P2["Partition 2"]
    P3["Partition 3"]
    C1["Ticker Consumer 1"]
    C2["Ticker Consumer 2"]

    K --> P0
    K --> P1
    K --> P2
    K --> P3

    P0 --> C1
    P1 --> C1
    P2 --> C2
    P3 --> C2
```

The assignment is illustrative; Kafka determines actual partition allocation.

## 4. Executed-Trade Event Contract

Each event must provide enough information to identify the execution and update the appropriate candle.

| Field | Purpose |
|---|---|
| `trade_id` | Stable unique execution identifier. |
| `market_id` | Market identifier. |
| `price` | Execution price. |
| `quantity` | Executed energy quantity. |
| `executed_at` | Actual execution timestamp. |
| `event_id` | Separate event identifier, if supported. |

Illustrative JSON representation:

```json
{
  "trade_id": "trade-12345",
  "market_id": "GRID_A_GRID_B",
  "price": "25.50",
  "quantity": "12.75",
  "executed_at": "2026-12-20T10:15:32.450Z"
}
```

This example describes the logical information required. It does not replace the actual protobuf or other serialization contract.

The production contract must define:

- Numeric representation, precision and units.
- Timestamp format and precision.
- Trade identifier uniqueness and stability.
- Rules for invalid price and quantity values.

The execution timestamp determines candle assignment. Kafka arrival time must not replace it. Timestamps must be normalized to UTC before aggregation.

## 5. Consumer Processing

The ticker processes events from its assigned Kafka partitions.

```mermaid
flowchart TD
    A["Receive Kafka Event"]
    B["Deserialize and Validate"]
    C{"Valid Event?"}
    D["Check Trade Identity"]
    E{"Already Processed?"}
    F["Apply Candle Update"]
    G["Make Processing Recoverable"]
    H["Commit Offset"]
    I["Handle Invalid Event"]

    A --> B --> C
    C -->|No| I
    C -->|Yes| D --> E
    E -->|Yes| G
    E -->|No| F --> G
    G --> H
```

The logical workflow is:

1. Deserialize and validate the event.
2. Check whether the trade has already been processed.
3. Apply the candle update if it is new.
4. Ensure processing effects are recoverable.
5. Commit the corresponding Kafka offset.

Invalid events must follow configured error handling. An event must not be skipped simply because it was received.

## 6. Validation and Error Handling

Validation should cover:

- Deserialization and required fields.
- Valid trade and market identifiers.
- Execution timestamp format.
- Price and quantity representation.
- Supported market and execution rules.

| Failure | Expected handling |
|---|---|
| Malformed payload | Route to error handling. |
| Missing identifiers | Reject and record. |
| Invalid timestamp or numeric value | Reject and record. |
| Unsupported market | Apply configured policy. |
| Duplicate trade | Skip repeated aggregation. |
| Temporary processing failure | Retry according to policy. |

A dead-letter topic may isolate events that cannot be processed normally. Records should preserve the original payload, topic, partition, offset and failure reason.

Replayed events must pass through the same validation and idempotency controls.

## 7. Duplicate Detection and Idempotency

Kafka events may be delivered again after consumer crashes, partition reassignment or deliberate replay.

Without duplicate detection, repeated trades can incorrectly increase candle volume and trade count or change OHLC values.

The ticker must use a stable trade identifier for deduplication. If identifiers are not globally unique, the deduplication key must include the appropriate market or namespace.

Deduplication state must be persistent or recoverable; an in-memory set alone is insufficient.

Trade identity and candle updates must also be coordinated. Recording a trade before updating its candle can cause a lost update, while updating the candle before recording the identity can cause double-counting after replay.

The implementation therefore requires an idempotent processing strategy, such as transactional persistence, a durable processing ledger or another recoverable design.

Redis, TimescaleDB and Kafka offset commits must not be assumed to participate in one atomic transaction.

## 8. Ordering and Offset Management

### 8.1 Trade Ordering

Kafka preserves ordering within a partition. Market-based partitioning supports per-market ordering, but arrival order is not necessarily execution-time order.

The aggregation engine must use execution timestamps and the agreed stable tie-breaker for trades sharing a timestamp.

Late-event handling is defined in [03 - Candle Aggregation](03-candle-aggregation.md).

### 8.2 Offset Management

The ticker must not commit an offset merely because an event has been received.

The event's effects must first be successfully applied or made recoverable.

The consumer should use explicit offset management rather than uncontrolled automatic commits.

When processing fails:

- Do not commit past an event whose effects are not recoverable.
- Retry transient failures according to policy.
- Avoid unbounded retries for permanently invalid events.
- Prevent later events from advancing offsets past earlier unfinished events.

If events are processed concurrently, offset commits must respect completion order within each partition.

Detailed coordination between Kafka offsets, aggregation state and persistence is covered in [08 - Recovery and Failure Handling](08-recovery-and-failure-handling.md).

## 9. Consumer Rebalancing

Kafka may reassign partitions when consumers join, leave or fail.

When a partition is revoked, the ticker must stop accepting new work for it, complete or safely abandon in-flight processing, and commit only safely processed offsets.

When a partition is assigned, it must restore the required aggregation and deduplication state before resuming consumption.

Rebalancing must not cause previously applied trades to be counted twice.

## 10. Observability and Testing

Recommended metrics:

| Metric | Purpose |
|---|---|
| Consumed events | Incoming trade throughput. |
| Consumer lag | Unprocessed Kafka backlog. |
| Processing latency | Event processing duration. |
| Validation failures | Invalid event frequency. |
| Duplicate events | Deduplication activity. |
| Retry and dead-letter counts | Processing failures. |
| Offset commit failures | Consumer progress problems. |
| Rebalance count | Consumer-group stability. |

Logs should include trade ID, market ID, topic, partition, offset and processing result where available.

Testing must cover event validation, consumer-group behaviour, partition ordering, duplicate delivery, offset commits, replay, rebalancing, dead-letter handling and failures between deduplication and candle updates.

## 11. Implementation Contract Checklist

Before integration, confirm the following against the existing GridX codebase:

| Contract | Required confirmation |
|---|---|
| Topic | Actual executed-trade topic. |
| Serialization | Existing event format and schema. |
| Message key | Market identifier convention. |
| Trade identity | Stable unique trade ID. |
| Numeric fields | Price and quantity types, precision and units. |
| Timestamp | Execution timestamp format and precision. |
| Partitioning | Per-market ordering requirements. |
| Consumer group | Dedicated ticker group identifier. |
| Offset strategy | Processing and commit policy. |
| Error handling | Retry and dead-letter policy. |
| Retention | Required recovery and replay window. |

## 12. Summary

Kafka provides the durable executed-trade pipeline for the Market Ticker Service.

The Matching Engine publishes completed trades, while the ticker consumes, validates, deduplicates and forwards them for candle aggregation.

The design depends on stable market-based partitioning, unique trade identifiers, idempotent processing, explicit offset management and recoverable consumer state.
