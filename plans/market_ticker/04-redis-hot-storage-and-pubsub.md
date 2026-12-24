---
connie-title: Market Ticker Redis Hot Storage and Pub/Sub
---

# Recent candles and Redis Pub/Sub

Redis holds a bounded set of recent snapshots for fast display. The proposed live publisher reads committed changes from `market_data`. It never consumes raw trade events or increments volume in Redis. That lets a cache flush, a duplicate notification or a reconnect recover without changing a candle.

## Proposed names and payloads

| Purpose | Five-minute example | Contents |
|---|---|---|
| Recent windows | `market-ticker:{5m}:starts` | Sorted set of window start times scored by UTC epoch seconds |
| Cached snapshots | `market-ticker:{5m}:candles` | Hash from the same epoch-second string to a full candle |
| Internal Pub/Sub | `market-ticker:{5m}:updates` | One complete snapshot per published revision |
| Client topic | `market.candles.5m` | Gateway maps the allowed interval to the internal channel |

Each interval has its own pair of cache keys. Both cached and published snapshots use the [same JSON fields](03-candle-aggregation.md). Closing the example window produces revision 4.

```json
{
  "interval": "5m",
  "openTime": "2026-12-20T10:15:00Z",
  "closeTime": "2026-12-20T10:20:00Z",
  "open": 4600, "high": 4800, "low": 4500, "close": 4500,
  "volumeWh": 3700, "tradeCount": 3,
  "isClosed": true, "revision": 4
}
```

The latest candle is the one with the greatest `openTime`, even if it closed hours ago. Show its original time. A late correction has a higher revision **for its own window**. It cannot move the latest pointer backwards.

## Publishing a committed change

1. Claim a bounded batch from `market_data.live_pending`. Read the current row for each pending key. Several unserved open revisions may collapse into the newest full state.
2. Check field ranges and encode the payload before sending it. In a Redis script, compare the cached revision for that start, update the hash and sorted set together, then trim both to the newest `HOT_CANDLE_COUNT` windows. Always publish after updating state. Reject older revisions. An equal, identical retry may publish again. Alert on different data at the same revision.
3. If a corrected window is older than the retained cache, still publish its change. Do not evict a newer window for it. Clients merge snapshots by time and revision.
4. Clear the pending row only if its revision still matches the work just sent. A newer update arriving during publication must remain pending. On a timeout, retry from committed state. A Redis acknowledgement says nothing about which WebSocket clients received the message.

Keep the Redis operation bounded. The two keys share an interval hash tag. Avoid scanning unrelated keys on the shared instance. Use one active publisher initially to simplify ordering and rebuilding.

## Bootstrap and outages

At startup and after loss of cache state, load the newest configured number of rows per interval from TimescaleDB, including open rows. Serialize the rebuild with the publisher, refresh both structures and then drain changes that accumulated while loading. Rebuilding cache alone must never emit archival messages or increment revisions.

If Redis is unavailable, continue committing trades while database capacity permits. Track pending age, retry with backoff and mark live delivery degraded. Once state is current again, signal a refresh to gateways even if no new trade arrives. Clients can request history through the gateway and ticker gRPC while the live feed is down. New WebSocket tickets also depend on Redis.

## Gateway subscriptions

Follow the [gateway protocol](06-api-gateway-websocket-fanout.md). Use a dedicated subscriber connection separate from the gateway's normal Redis commands and ticket storage. Each replica maintains its own subscriptions.

| Local change | Action on that instance |
|---|---|
| A subscribes to `market.candles.5m` | Start the five-minute upstream. After Redis confirms subscription, optionally publish the latest cached candle to local listeners, then announce `live`. |
| B subscribes to the same topic | Reuse the channel. B loads its chart over REST after acknowledgement. |
| A also watches `market.candles.15m` | Start one independent upstream for 15 minutes. |
| A disconnects | Release the 15-minute channel. B keeps the five-minute one active. |
| B disconnects | Unsubscribe from the five-minute channel and cancel retries. |

Validate the interval against the channel and validate every payload before fanout. On connection loss announce `interrupted`. Restore only active channels, then announce `live` so clients refetch. Subscribe to the matching refresh channel, such as `market-ticker:{5m}:refresh`, alongside the updates channel. On a publisher recovery signal, emit `live` again to trigger a refetch. A periodic REST refresh also repairs a missed last message when no later update exposes the gap.
