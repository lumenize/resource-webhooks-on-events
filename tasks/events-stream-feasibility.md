# Can the prototype push `mcp.resource.collection.updated` over `events/stream`?

**Status:** Findings, drafted 2026-12-11 for Larry's read. Nothing is built. It comes from Akshit's review of PR #19, which noted that the prototype sends only webhooks, so push and its reconnect rule go untested. Larry read it the same day and made the decisions in § *Decisions*.

## Conventions

IDs are numbered in the order items were raised, and never reused, so Q2 is the second question asked. A gap is an item removed or answered. `Q` is an open question, and `D` a decision.

## Objective

Find out what SEP-3415's push delivery, `events/stream`, would cost the prototype on Cloudflare, and whether it is worth building. Push is a long-lived request. The server answers it with `notifications/events/event` messages as SSE frames, and sends a heartbeat at least every 30 seconds. A client whose stream ends opens a new `events/stream`.

## The short answer

It is worth building, and it costs less than we feared, if the Worker holds the stream rather than the Durable Object. That is how the Agents SDK does it.

- **Timeouts.** The Cloudflare edge closes a stream that sends nothing for about 5 minutes. SEP-3415's heartbeat, every 30 seconds at most, keeps it open, so this costs nothing extra.
- **Billing.** A Worker that holds a stream open is billed for CPU time, not for the time it waits. A Durable Object that holds one is billed for every second, but one that talks to the Worker over a hibernatable WebSocket sleeps between events.
- **Drops.** Every stream drops sometimes, as every WebSocket does. On Cloudflare, runtime updates and deploys end them too. The answer is a client that reconnects on its own and syncs, which the prototype builds (D3).
- **The extra hop.** A Worker in front of the object adds a hop. An earlier Lumenize experiment found a hop through Workers RPC costly, but this one uses no RPC, so it is to be measured (D4).

The sections that follow give the sources for each claim, then the design for the prototype, then what the hop might cost.

## What Cloudflare does to a stream held open

- **A Worker has no wall-clock limit on an HTTP request.** It runs while the client stays connected, and may stream a response body the whole time ([Workers limits](https://developers.cloudflare.com/workers/platform/limits/#duration)).
- **A Worker is billed for CPU time, not wall-clock time.** Time spent waiting on I/O is not counted ([CPU limits changelog, 2025-03-25](https://developers.cloudflare.com/changelog/post/2025-03-25-higher-cpu-limits/)). A Worker that idles between frames costs a request and a few milliseconds of CPU for each frame.
- **The edge closes a stream that is idle for about 5 minutes.** This figure comes from the Agents SDK's docs, which call it "the roughly 5-minute Cloudflare edge idle-stream watchdog" ([McpAgent, Stream resumability](https://developers.cloudflare.com/agents/model-context-protocol/apis/agent-api/#stream-resumability)). The Workers limits page does not list it.
- **A runtime update ends every stream, after a grace period.** Requests and connections on the old runtime get up to 20 minutes, then they are terminated ([Workers limits, Runtime updates](https://developers.cloudflare.com/workers/platform/limits/#runtime-updates)).
- **A deploy resets a Durable Object that is still awake.** It may keep its old code for up to 300 seconds while it waits to hibernate. One that does not hibernate in that time is reset, and its connections close ([deferred code updates, 2026-10-30](https://developers.cloudflare.com/changelog/post/2026-10-30-durable-objects-deferred-code-updates/)).
- **A Durable Object is billed for wall-clock time while it can't hibernate.** It stays active "while a request, RPC call, response stream, WebSocket, or pending I/O is in flight" ([Durable Objects limits](https://developers.cloudflare.com/durable-objects/platform/limits/)). So a Durable Object that writes an SSE response itself is billed for as long as the stream is open ([Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/)).
- **Only a WebSocket accepted with `acceptWebSocket()` lets a Durable Object hibernate.** Its connection stays open while the object is out of memory, and a message wakes the object ([WebSockets](https://developers.cloudflare.com/durable-objects/best-practices/websockets/)). An SSE response has no such API.

Duration is billed at 128 MB for each object, and shared by every request active on it at once. One object kept awake for 30 days costs 2,592,000 seconds × 0.125 GB, about 324,000 GB-s. The paid plan includes 400,000 GB-s a month, and charges $12.50 for each million beyond that. The prototype runs one Server object, so streams held by that object would cost at most about $4 a month above the allowance. A production server with an object for each tenant pays that for each tenant with a stream open.

## How the Agents SDK holds streams open

Its better support is a workaround in the SDK, not a change to the platform. The source is `packages/agents/src/mcp/server/utils.ts` in [cloudflare/agents](https://github.com/cloudflare/agents), read on 2026-12-11.

1. The Worker takes the client's request and answers it with an SSE response.
2. The Worker opens a WebSocket to the `McpAgent` Durable Object. It carries the original method and body in the headers `cf-mcp-method` and `cf-mcp-message`, since the upgrade must be a GET.
3. The object accepts that WebSocket as hibernatable, so it sleeps between messages.
4. The Worker writes each message from the WebSocket to the SSE response as a frame.
5. The Worker writes a `: keepalive` comment every 25 seconds (`sse-keepalive.ts`), which beats the edge's idle watchdog.

For a long-lived GET stream, the SDK can instead let the watchdog close the stream. The client then reconnects with `Last-Event-ID`, and `DurableObjectEventStore` replays what it missed.

The platform did change around streams in 2026, but none of the changes makes an SSE response hibernatable:

- Outbound connections now keep a Durable Object alive, for up to 15 minutes each ([2026-06-19](https://developers.cloudflare.com/changelog/post/2026-06-19-outbound-connections-keep-dos-alive/)).
- The grace period for runtime updates grew from 30 seconds to 20 minutes ([Workers limits, Runtime updates](https://developers.cloudflare.com/workers/platform/limits/#runtime-updates)).
- Durable Objects defer code updates by default (above).

Cloudflare is also moving away from held streams. `McpAgent` is now deprecated and feature-frozen, and its replacement, `createMcpHandler`, is stateless. Since the 2026-07-28 MCP spec, Cloudflare's own MCP servers run each request on a fresh stateless server ([2026-07-28 changelog](https://developers.cloudflare.com/changelog/post/2026-07-28-cloudflare-mcp-servers-mcp-2026-07-28/)).

## Where `events/stream` would go in the prototype

Today the edge (`src/edge.ts`) sends `POST /mcp` to the Server object, A. A answers `events/poll` and `events/stream` with `Unsupported` in `refuseMode()` (`src/server-role/events.ts`). `src/mcp-http.ts` answers every request with JSON. `stage()` in the same file builds one event per covering subscription, from the rows `subscriptions.named()` returns, and every row has a webhook URL.

The repo already has the pattern the Agents SDK uses, pointed the other way. The Gateway object, B, accepts each client's socket with `acceptWebSocket()` and tags it (`src/gateway.ts:138`). It keeps the socket's state in an attachment. B also answers `ping` without waking, through `setWebSocketAutoResponse`.

It could be built either of these ways:

- **(a) A writes the SSE response itself.** This is the smaller change. A stays awake while any stream is open. For the prototype's one Server object, that is at most the $4 a month worked out above. A sends the heartbeat on a timer, which would keep it awake anyway.
- **(b) The edge Worker holds the stream, and A talks to it over a hibernatable WebSocket.** This is what the Agents SDK does. The edge answers `events/stream` with SSE and opens a WebSocket to A. A accepts it with `acceptWebSocket()`, and keeps the subscription in its attachment. The edge writes the heartbeat. Its `cursor` is always null for this event type, so the edge needs nothing from A to write it. A sleeps between events.

Either way, these follow:

1. **A push subscription lasts as long as its request**, as SEP-3415 says, so it gets no row in `subscriptions`. `stage()` also has to build an event for each open stream that covers a change. In (b) each stream is a socket, and `ctx.getWebSockets()` lists them after hibernation.
2. **Each stream needs a durable `previousMoment`**, because R10 has each event name the moment of the one before it. In (b) it lives in the socket's attachment, and A rewrites it on each send. The first event names the timeline's latest moment when the stream opened, as it does for a webhook subscription.
3. **A stream sends what `stage()` built as soon as the write commits.** It needs no queue and no `merge()`, since nothing waits for a retry. A crash between the commit and the send loses that event, and the next event's `previousMoment` shows the client the gap (R11).
4. **The stream opens with `notifications/events/active`.** Every notification carries the `events/stream` request's id in `_meta["io.modelcontextprotocol/subscriptionId"]`.
5. **The client needs an SSE reader that reconnects on its own.** `src/client/mcp-client.ts` already sends `Accept: application/json, text/event-stream`, but reads every response as JSON. When a stream ends, the client opens a new one and syncs (D3, Q6).
6. **The lane tests run the Worker and both objects in one isolate**, under `@cloudflare/vitest-plugin`. They need a test that reads frames from a stream, and one that ends a stream and checks that the client syncs. The test at `test/lane/events.test.ts:520` changes to expect `Unsupported` for `events/poll` only.

## What the extra hop might cost

`experiments/gateway-vs-hosted/RESULTS.md` in Lumenize measured a hop like this one on 2026-10-04. In its gateway arm, each client's socket was held by a Gateway object of its own, which called the target object over Workers RPC. In its hosted arm, the target object held every client's socket itself. The hop cost this:

- **Latency.** It added 7 to 18 ms to a single call's p50.
- **Throughput.** For light calls, the hosted arm's ceiling was 1.7 to 2.6 times higher.
- **Broadcast.** Each extra subscriber cost about 1.1 ms through Gateways, and about 0.08 ms hosted, because each subscriber cost the broadcaster one RPC. At 1,000 subscribers, hosted was about 10 times faster.

The bridge differs from that gateway arm in the place that cost the most. There is no Gateway object and no RPC. The object pushes each event with `ws.send` on a socket a Worker holds, which is what the hosted arm did for each subscriber. So the cost of each extra stream may be close to the hosted arm's. What a Worker adds is a hop from the object to the client's edge.

The bridge might also help with resets. In that experiment, a hosting object running 30 ms events back to back was reset, and every socket on it closed. Behind a bridge, a Worker could open a new WebSocket to the object without ending the client's stream. Any event lost between the two shows up in the next event's `previousMoment`. This is a guess until it is measured.

The measurement compares (a) and (b) on a deployed experiment Worker, driven as `gateway-vs-hosted` was:

- the time from a write to the frame reaching the client, with one stream open;
- the cost of each extra stream when one write goes to 10, 100 and 1,000 streams;
- how many streams one Worker isolate and one object carry before calls fail. Cloudflare allows 32,768 hibernatable WebSockets on one object;
- what a client sees when the object resets.

## Decisions

| ID | Decision | Rejected alternative — why |
|---|---|---|
| D1 | The bridge becomes a generic package, which works on its own or inside Lumenize Mesh (Larry, 2026-12-11). Its code is extracted from the Agents SDK, which is MIT-licensed, with credit. Its main design question is how to make a call across the bridge behave like Workers RPC without using Workers RPC. `@lumenize/structured-clone` carries the values. | Code of the prototype's own, which would give the Cloudflare community nothing to reuse. |
| D3 | The prototype builds that client (Larry, 2026-12-11). Drops happen on every platform, so they are no reason to call push short of production. | Treating Cloudflare's drops as a defect of the platform. |
| D4 | Measure the hop before relying on it (Larry, 2026-12-11), as § *What the extra hop might cost* lays out. | Assuming the hop costs what the Gateway's did. That hop went through Workers RPC, and this one does not. |
| D5 | The reply to Akshit offers to explore push with a client that reconnects, and to measure the hop (Larry, 2026-12-11). | The earlier draft, which said a stream on Cloudflare is billed for every minute it stays open. That holds only when the object holds the stream. |
| D6 | The package does not depend on `@lumenize/rpc`, but may borrow its code, above all its generic method calls (Larry, 2026-12-11, was Q3). `@lumenize/rpc` makes proxy calls to a Durable Object over a WebSocket (`websocket-rpc-transport.ts`, `lumenize-rpc-do.ts`). | Building on `@lumenize/rpc`. It has no security of any kind, and it runs all the way to the client. It is deprecated, except as a layer inside `@lumenize/testing`, and was the learning that led to Mesh. |
| D7 | The package needs lifecycle hooks for authentication and access control, at least in its docs (Larry, 2026-12-11). They run at the edge, as `routeDORequest`'s `onBeforeConnect` and `onBeforeRequest` do (`packages/routing/src/route-do-request.ts` in Lumenize). That may be enough, so the work may be docs and an upgrade to `routeDORequest`. | A package with no hooks, which is what made `@lumenize/rpc` unsafe to put in front of a client. |

## Recommendation

Build (b), on the package of D1. The billing objection then goes away for any number of objects. B already uses the hibernatable socket it needs, and neither the Gateway nor the page changes.

The earlier estimate of 2 to 4 days covered the prototype alone. The package adds design work that D6, D7 and Q4 shape, so it has no estimate yet. Measure the hop (D4) before the package's design settles, since the numbers may change it.

## Open questions

- **Q1. Is the 5-minute idle watchdog real for a plain Worker, or specific to the path `McpAgent` takes?** Only the Agents SDK's docs state it. The heartbeat makes the question moot for push, but the proposal shouldn't cite the figure.
- **Q2. Should `events/poll` stay refused?** The reply promises a SHOULD NOT for servers, and the prototype already refuses it, so nothing changes there.
- **Q4. How does this repo take the package in?** Its CLAUDE.md says it depends on no Lumenize package, and copies in Lumenize code with an attribution instead. So the prototype either copies the package in, as it does the routing files, or that rule changes.
- **Q5. Where does the package's own task file live?** The package belongs to Lumenize, so its design and the hop measurement would go in Lumenize's `tasks/` and `experiments/`.
- **Q6. Does the stream that reconnects on its own belong to MCP, or to the generic package?** Larry leans to MCP (2026-12-11). What a client does after a reconnect, such as a sync from its stored `nextFrom`, is MCP's business, which argues the same way. A generic package could still offer the reconnect itself and leave the catch-up to its caller.
- **Q7. Does a stream need a hook of its own, such as `onBeforeStream`?** A client opens a stream with a POST, which `routeDORequest` hands to `onBeforeRequest`. The Worker then opens its WebSocket to the object by itself, so `onBeforeConnect` never sees that upgrade. A stream needs its own hook only if it must be checked differently from an ordinary request, for example again on each reconnect.
