---
connie-title: Market Ticker Slow Client Handling and Backpressure
---

# Slow clients and backpressure

When one browser falls behind, the gateway can disconnect it and the browser can recover the chart through REST. Losing a trade upstream would change the price or volume for every user. Apply different policies at those two boundaries.

## Existing gateway behavior

Reuse `api-gateway/src/policies/websocket.ts`, `src/websocket/connection.ts` and `src/websocket/subscriptions.ts`. The current limits apply across all topics on the connection.

| Current default | Effect |
|---|---|
| 5 connections per user per gateway instance | An additional connection on that instance is refused. |
| 20 subscriptions per connection | Additional topics receive `TOO_MANY_SUBSCRIPTIONS`. Repeating an existing subscription is idempotent. |
| 16 KiB incoming message limit | Oversize input closes with `1009`. Five invalid messages close with `1008`. |
| 30-second heartbeat | The gateway terminates an unresponsive connection. |
| 1 MiB `maxBufferedBytes` | Before a send, `ClientConnection.send` checks the socket's current `bufferedAmount`. Above the threshold it closes that connection with `1008` and reason `Slow consumer`. |

The threshold is checked before sending, so a frame can push the buffer over it. `enqueue` serializes incoming messages. The gateway currently has no per-client candle queue, dedicated writer or candle coalescer. Start with the existing send path. Avoid adding a second unbounded buffer.

## Where updates may be combined

Assume the five-minute window starting at 10:15 has revisions 1, 2 and 3 while Redis is unavailable. The ticker still processes three trades and persists all three identities. Its pending live row can now request just revision 3, containing the full 3,700 Wh. Applying only the third trade would have produced 1,200 Wh.

| Boundary | Permitted response to pressure |
|---|---|
| Kafka to ticker | Bound polling and in-flight work. Let lag grow when storage stalls. Preserve every unprocessed record for retry. |
| Ticker to Redis | Replace pending snapshots only for the same interval and window start. Keep the newest revision. |
| Ticker to archival Kafka | Preserve every closed revision and correction until acknowledged. Retry independently. |
| Gateway to browser | Use normal fanout and the existing slow-consumer policy. Recover missing snapshots by fetching the visible range. |

A close at 10:20 for the 10:15 window and the first update for the 10:20 window have different keys. Neither replaces the other. A 15-minute candle beginning at 10:15 also has its own key. If profiling later justifies gateway coalescing, bound it by bytes, age and key count and preserve protocol acknowledgements and other features' events.

## Recovery and load test

`frontend-web/src/lib/realtime/client.ts` backs off on `1008` and obtains a fresh ticket on reconnect. It reconnects immediately on `4001` for reauthentication. Use the [normal resync flow](06-api-gateway-websocket-fanout.md) after either path. A socket close affects every topic on that socket, so restore the user's other subscriptions too.

Exercise a slow socket and a healthy socket on the same gateway while a second replica serves another client. Force buffered bytes above the threshold during a window rollover. Verify that only the slow socket closes, the others see both windows, local Redis subscriptions are cleaned up correctly and trade counts match the database. Measure gateway memory and event-loop delay alongside close reasons. Code `1008` alone also covers invalid messages.
