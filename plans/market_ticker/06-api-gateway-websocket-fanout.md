---
connie-title: Market Ticker API Gateway and WebSocket Fanout
---

# Gateway and trading terminal

The gateway already implements ticket authentication, a WebSocket protocol and per-instance subscriptions. The **market feature** below is proposed. It fits [gateway story US-7.6](../../implementation_stories/api_gateway/stories.md) and the controls in [web story US-7.2](../../implementation_stories/Web/stories.md).

## Two views of the same chart

| View | Frontend behavior | Data required |
|---|---|---|
| Option 1 · Initial release | Show “All delivery slots” and the existing timeframe controls. Changing the order form's delivery slot leaves the chart alone. | One platform-wide series per interval, using the REST and WebSocket contracts below. |
| Option 2 · Later extension | Add a selector with “All delivery slots” as the default and individual dated slots such as “20 Dec 2026, 12:00–12:30 UTC”. Reuse the same chart and timeframe controls. | For a selected slot, load history and subscribe to live candles for that slot only. |

Both views plot execution time on the X-axis and energy price in LKR/kWh on the Y-axis. Selecting a five-minute timeframe changes the candle width. Selecting a delivery slot later will change which trades enter each candle.

Before enabling option 2, add slot-specific aggregation and distinguish the selected slot in storage, cache keys, queries and subscriptions. On a slot change, switch both the history request and the live subscription together. Keep the two series separate. Filtering platform-wide candles in the browser cannot reconstruct individual slot prices.

## Proposed read contract

Add `gridx.market.v1.MarketService/ListCandles` under `protobuf/proto/gridx/market/v1/`. Release Go and TypeScript SDKs before wiring the handlers. The [proposed delivery slot field](02-kafka-trade-consumption.md) stays on the trade. The initial chart API has no slot parameter. Use this field mapping for a shared `Candle` message, REST items, Redis snapshots and WebSocket payloads.

| Protobuf field | Type | JSON field and meaning |
|---|---|---|
| `interval` | string | `interval` from the [allowlist](03-candle-aggregation.md) |
| `open_time`, `close_time` | `google.protobuf.Timestamp` | `openTime`, `closeTime` in RFC 3339 UTC, end exclusive |
| `open`, `high`, `low`, `close` | int64 | Same names, LKR minor units per kWh |
| `volume_wh` | int64 | `volumeWh` in Wh |
| `trade_count`, `revision` | int64 | `tradeCount` and `revision`, positive integers |
| `is_closed` | bool | `isClosed`, true for a close or subsequent correction |

These values are whole minor units and Wh. The gateway uses strings for fractional quantities in `src/common/validation.ts`. For these integer fields, map to JSON numbers only after checking safe integer range, as in `api-gateway/src/features/wallet/mapper.ts`. Apply the same check before Redis JSON encoding. Fail and alert on unsafe values instead of rounding. Do not pass raw protobuf JSON or JavaScript `bigint` to a socket.

Add a gateway client under `src/transport/grpc/clients/` and handlers, schemas, mapper and provider under `src/features/market/`. Register the feature alongside IoT in `src/app.ts`. Use required auth, `authenticated-read` rate limiting and a bounded gRPC deadline.

```http
GET /api/v1/market/candles?interval=5m&from=2026-12-20T10:15:00Z&to=2026-12-20T10:20:00Z&limit=72
Authorization: Bearer <access-token>
```

Require `interval`. Both bounds are optional UTC timestamps on the candle start, `from` inclusive and `to` exclusive. Reject `from >= to` when both are supplied. Proposed `limit` is 1–500, default 72 to match the current chart. Return the [newest page in ascending order](05-timescaledb-historical-storage.md). Omit `nextTo` on the last page.

```json
{
  "candles": [
    {
      "interval": "5m",
      "openTime": "2026-12-20T10:15:00Z",
      "closeTime": "2026-12-20T10:20:00Z",
      "open": 4600, "high": 4800, "low": 4500, "close": 4500,
      "volumeWh": 3700, "tradeCount": 3,
      "isClosed": true, "revision": 4
    }
  ]
}
```

Use gateway validation errors for unsupported intervals or bad ranges. Return `{"candles":[]}` only for a successful empty query. Surface upstream failure through the existing gateway error mapper. Never substitute generated candles on error.

## Existing socket, proposed topic

Follow `api-gateway/docs/websocket-protocol.md` and `src/websocket/{schemas,protocol}.ts`. Obtain a single-use ticket with authenticated `POST /api/v1/ws/ticket`. Upgrade at `/api/v1/ws?ticket=<ticket>` within 30 seconds. Keep existing origin checks, heartbeat and reauthentication. The browser shares one socket across features.

```json
{"type":"subscribe","id":"chart-1","topic":"market.candles.5m"}
```

```json
{"type":"subscribed","id":"chart-1","topic":"market.candles.5m","version":1,"timestamp":"2026-12-20T10:20:30.000Z"}
```

```json
{
  "type": "event",
  "topic": "market.candles.5m",
  "event": "candle",
  "version": 1,
  "timestamp": "2026-12-20T10:21:00.000Z",
  "payload": {
    "interval": "5m",
    "openTime": "2026-12-20T10:15:00Z",
    "closeTime": "2026-12-20T10:20:00Z",
    "open": 4600, "high": 4900, "low": 4500, "close": 4500,
    "volumeWh": 4000, "tradeCount": 4,
    "isClosed": true, "revision": 5
  }
}
```

```json
{"type":"unsubscribe","id":"chart-2","topic":"market.candles.5m"}
```

The last event corrects the earlier REST result. `version` identifies the gateway protocol. `timestamp` records when the gateway emitted the frame. Only `payload.revision` orders versions of the same window. Subscribe and unsubscribe take an ID and topic, with no extra fields except an optional empty `payload`.

## Provider lifecycle

Implement `TopicProvider` following `src/features/iot/live.ts`. Register through `app.realtime.registerTopicProvider` and clean it up on gateway shutdown.

- `matches` recognizes the market prefix. `authorize` allows signed-in users to view aggregate candles for exactly the six supported suffixes. Return the validated topic itself as the internal key so `topicNameForKey` produces the correct client topic. Reject unknown or disallowed topics with `TOPIC_NOT_ALLOWED`. A failed authorization lookup yields `TOPIC_UNAVAILABLE`.
- `onActive` starts a [shared Redis subscription](04-redis-hot-storage-and-pubsub.md) for the first local listener. `onIdle` tears it down after the last leaves. The gateway's `SubscriptionManager` already handles duplicate requests and disconnects. Cancel pending subscription work on idle and ignore callbacks from a previous subscription.
- Forward valid snapshots with `app.realtime.publish(key, "candle", snapshot)`. Follow the IoT `stream-state` convention with `{"state":"interrupted"}` during loss and `{"state":"live"}` after initial Redis confirmation and recovery. The hooks are synchronous. A `subscribed` response alone cannot guarantee the Redis connection is ready.

## Web integration and race handling

```mermaid
sequenceDiagram
    participant W as Web terminal
    participant G as Gateway
    participant R as Redis
    participant T as Ticker
    W->>G: Subscribe to market.candles.5m
    G->>R: Subscribe on first local listener
    G-->>W: subscribed
    W->>G: GET candles
    G->>T: ListCandles
    R-->>G: Subscription ready
    G-->>W: stream-state live
    R-->>G: Corrected candle revision 5
    G-->>W: candle revision 5
    T-->>G: Earlier snapshot revision 4
    G-->>W: REST page revision 4
    Note over W: Keep revision 5 and refresh after live
```

1. Replace `makeCandles` inside `frontend-web/src/hooks/useTrade.ts`. Map the selected UI timeframe to its API token. Subscribe through `src/lib/realtime/client.ts`. Validate candle payloads separately because `src/lib/realtime/schemas.ts` accepts an unknown event payload.
2. Fetch the visible range on every `subscribed` and `stream-state live`, including reconnect. If a request is running, schedule a follow-up fetch. Refresh periodically and after returning to the tab. Mark the chart stale during interruption. Keep REST usable when live updates fail.
3. Merge incoming events and REST rows by `(interval, openTime)`, keeping the highest revision. Never replace a newer event with a delayed page. Refresh visible older pages too. On timeframe change, unsubscribe, cancel obsolete requests and discard late callbacks.
4. Pass sorted UTC epoch **seconds** from `openTime` to `MarketChart.tsx`. Divide OHLC by 100 and Wh by 1,000 for display. Replace the demo AED label and the older story's RM label with LKR/kWh. Keep demo order book, quote and balance data separate from this chart until those features have their own production feeds.
