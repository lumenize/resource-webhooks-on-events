# An event carries only its timeline and moment, and a client behind that moment catches up

**Status:** Pass 1, drafted 2026-11-20 for Larry's read. B6, Goal 6, DI9, DI10, Q5, Q6 and D2 were added on 2026-11-23, from Lumenize's D15, and Q7 the same day. On 2026-11-27 Larry answered Q1 with (c), now D3: contents go only to a subscriber that asks. On 2026-12-02 he answered Q6, now D4, which settles Q5 too: a set is one subscription, and each of its uri-specifications catches up from its own moment. Q8 and Q9 came from D4 the same day, and the SEP-3415 pin moved to its merge commit. He answered Q9 with (a), now D5. The same day he made a set the client's choice (Goal 6, DI9, D4), and set this file aside again. Lumenize's live-query design goes first, since it may still change, and the working group's next turn to Resource Events is not yet known. The meeting on Friday 2026-12-04 may change that. On 2026-12-10 Larry reversed D1 and D3, following Lumenize: an event names only its moment (D6), and goes only to a subscription that covers a resource the change touched (D7). Q2, Q3 and Q4 went with them. So DI1 to DI8 describe a design no longer wanted, as does everything from § *Objective* through § *Current state* except B6 and Goal 6. They wait for the split. D4 and D5 still hold. So do DI9 and DI10, and Q7 and Q8 stay open. Q10 came the same day, from Lumenize's D6. The same day Larry chose to show clients each timeline's id, now D8, and the file was renamed from `events-carry-the-change.md`, with a new title to match. Until Larry returns to the MCP work this file collects ideas, and it will be split then. It has no phases yet. Neither the proposal nor the code changes until Larry has read it. Each open question is his, with a recommendation.

## Conventions

IDs are numbered in the order items were raised, and never reused, so Q3 is the third question asked, wherever it sits. A gap is an item removed or answered.

- `B` is something in today's code or proposal that stands in the way.
- `DI` is an item of design intent, and `C` a claim a reviewer can check against the code or a cited text.
- `Q` is an open question, and `D` a decision.

This file's `D` and `Q` are its own. A rule or decision of the proposal is always written "the proposal's R11" or "the proposal's D5".

## Objective

⚠️ **D6 reverses this objective (2026-12-10).** An event now carries only its timeline and moment (D8), and every client behind that moment syncs. The text below records the reversed design until the file is split.

**Each `mcp.resource.collection.updated` event to a subscriber that asks for contents carries the change itself (D3): for each resource, its contents or a merge patch from its revision at the event's `previousMoment`. A client caught up to `previousMoment` applies it with no call, and only a client out of step syncs.**

In the proposal's happy path, A's event for Y's close of ticket-3 becomes:

```jsonc
{
  "eventId": "108",
  "name": "mcp.resource.collection.updated",
  "timestamp": "2026-11-03T16:00:00.000Z",
  "data": {
    "uriTemplate": "tickets/{id}",
    "previousMoment": "107",
    "changes": [
      {
        "uri": "tickets/ticket-3",
        "effect": "updated",
        "previousRevision": "101",
        "revision": "108",
        "patch": {               // new: what a catch-up from "107" would send
          "mimeType": "application/merge-patch+json",
          "text": "{\"status\":\"closed\"}"
        }
      }
    ]
  }
}
```

Step 4 then makes no call at all:

| | Caught up to | Holds ticket-3 at | Does | Then caught up to |
|---|---|---|---|---|
| Y, the writer | `"107"` | `"108"`, its own write | nothing, since it holds the change | `"108"` |
| X | `"107"` | `"101"` | applies the patch, which starts at `"101"` | `"108"` |

Today X syncs from `"107"` in step 4, and A builds that same patch for X's sync alone.

## Context

Larry decided this on 2026-11-20, while designing live queries for Lumenize (`../lumenize/tasks/archive/nebula-query-upgrade.md`, built 2026-11-25). There, a query's push carries a merge patch of its result, computed once from the commit and shared by every subscriber, and a reconnecting client catches up from its marker. Lumenize follows this proposal's `previousMoment` rule rather than rely on its WebSocket's order, because an MCP interface over HTTP is coming. He weighed the proposal's D5, events without contents, and judged its extra round trip the smaller cost. The bigger one is that every subscriber's sync makes the server compute a delta and answer a request, for a change it could have computed once.

What stands in the way:

- **B1. The proposal's D5 argues from a design that no longer exists.** It ends: "Deliveries that carry each change's contents or a patch would need a `fromVersion` to order them, and a resubscribe that drops the deliveries still queued." `previousMoment`, added on 2026-11-11 as the proposal's D29, is that ordering. A resubscribe needs no drop once a client ignores an event whose moment it is already past (DI3).
- **B2. Every subscriber but the writer syncs on each change.** The proposal's R11 sends a client that lacks a change to sync, and `Copies.event` does. Each of those syncs runs `Collections`' `#catchUp`, which scans the timeline from that client's `from`, and in `#change` reads each changed resource's row at `from` and diffs it, one request at a time.
- **B3. Access and security rest on events carrying nothing.** The proposal's R25 opens: "Access is checked on reads, which carry contents, and MAY be checked on events, which carry only uris and revisions (R10)." § *Security Implications* says a misdelivered event reveals "never what a resource holds", and D27 makes an event's check a MAY "since an event carries no contents".
- **B4. SEP-3415 asks for minimal payloads, and the proposal quotes that in its own support.** SEP-3415's § *Payload minimality*, at its merge commit `8a18b4b`, says servers "SHOULD keep event payloads minimal", "not the full content", to reduce PII in "event infrastructure (logs, queues, buffers)" and limit the injection surface. The proposal's § *SEP-3415's open question 2* cites that sentence as pointing its way.
- **B6. One change reaches a client with two subscriptions as two events** (added 2026-11-23, from Lumenize's D15). The proposal's R10 sends one event to each subscription, and its § *Timelines and moments* already says separate catch-ups on tickets and notes can leave a client holding a ticket closed and its note open. With no contents in an event that gap opens only between two syncs. Once an event carries the change, it opens on every change that touches both: the client applies the ticket's event and shows a closed ticket beside an open note until the note's event arrives.
- **B5. Coalescing has no contents to compose today.** `Events.merge` folds an undelivered event into the next, each uri once, from the older entry's `previousRevision` to the newer's `revision`. `Deliveries.enqueue` merges into a POST still in flight, so a write whose event is queued while the previous POST is out already coalesces, not only an event behind a failing endpoint.

The sections that follow say what the change must achieve, what exists and what becomes of it, the contract the phases will be written to, and the questions that are Larry's.

## Goals

1. **A client in step that asked for contents takes a change with no call.** Today only the writer does, and only for what it sent: in the shared layout, closing a ticket closes its note, and the writer syncs for the note ("R9: takes its own write from the reply…", in `test/lane/copies.test.ts`).
2. **The server computes each change once, however many subscribe.** Today each subscriber's sync computes its own patch for the same change (B2).
3. **A lost, repeated, late or misordered event still does no harm.** Today that holds because an event carries nothing to misapply. After this, it holds because a client applies an event only when `previousMoment` <= the moment it is caught up to < the event's moment.
4. **A moment of any size still reaches every subscriber.** One transaction that imports 10,000 resources of 1 KB each is a 10 MB moment, and its event has to stay deliverable.
5. **The proposal stays one the working group can accept.** What changes in its security argument is said plainly, and it keeps SEP-3415's payload minimality by default (D3).
6. **A client that wants several collections to move together can make them.** It names them as one set (D4), and it may be behind the server, but it never shows two of the set's collections at different moments (Larry, 2026-11-23). A set is the client's choice, not the extension's: a client that syncs each collection on its own keeps today's behavior (Larry, 2026-12-02). Today a client can keep them together only by syncing one uri-specification that covers them all.

## Relationships

- **Revises:** the proposal, `proposals/XXXX-resource-events.md` on the `resource-webhooks-on-events` branch of `../experimental-ext-triggers-events`, which is [PR #19](https://github.com/modelcontextprotocol/experimental-ext-triggers-events/pull/19). Its working copy was clean on 2026-11-20.
- **Builds on:** `tasks/archive/sync-method.md`, which added `previousMoment`.
- **Kept in step with:** Lumenize's live queries, built from `../lumenize/tasks/archive/nebula-query-upgrade.md`. Its D15 sends a browser tab one message per commit for all its live queries. Its catch-up names each query that is behind with its own moment, in one request. DI9 and DI10 are those in this proposal's terms.
- **Touches a premise of:** `tasks/cloudflare-video.md`, whose DI5 keeps "Events without contents" among the trade-offs that cut explains. They stay the default (D3), so that cut needs a line on asking for contents, not a rewrite.
- **Asks for a reread of:** the row in `tasks/backlog.md` for the reference implementation in an official SDK. Its store "runs a hook once a write commits, which sends the event (R10)", and that hook would now need each resource's previous contents.

## Current state

Built already:

- **The event** (`Events.stage`, `#body` and `merge`, in `src/server-role/events.ts`). `stage` runs inside the write's transaction, takes each written resource's change-set entry, and builds one event for each covering subscription, reading and advancing its `lastEventMoment`. `#body` leaves `changes` out past `eventBodyLimit`. **Adapted:** each entry carries contents or a patch (DI1, DI2), `#body` leaves contents out before it leaves `changes` out (DI4), and `merge` follows Q2.
- **The write** (`ServerRole`'s `#write`). It hands `stage` a `Change` of path, entry and `writtenAt` for each written row. **Adapted:** each `Change` also carries the row's contents and those of the row it superseded (C2).
- **The catch-up's choice between contents and a patch** (`Collections`' `#change`). It sends a merge patch from the contents at `previousRevision` when the catch-up lists merge patches and the patch is no longer than the contents, and contents otherwise. **Adapted:** the choice moves into one function that `#change` and `stage` both call, so an event's entry and a catch-up's are built alike.
- **The subscription's `lastEventMoment`** (`Subscriptions.advance`). **Carried unchanged.** The subscriber's ask for contents is stored beside it (D3), and Q4 may store patch formats there too.
- **The wire type** (`CollectionUpdatedData`, in `src/extension-types.ts`), whose `changes` are `ChangeSetEntry[]`. **Adapted:** they become `CollectionChange[]`, a catch-up's entry type, and the generated JSON Schema and the `payloadSchema` A lists in `events/list` follow.
- **The delivery queue** (`Deliveries`). **Carried unchanged,** since the merge it calls is the host's.
- **The client's event rule** (`Copies.event`, in `src/client/copies.ts`). It moves the client with no call only when it holds every entry, and syncs otherwise. **Adapted** to DI3. `#apply`, which a sync's changes go through, already skips an entry its copy is at or past, takes a tombstone or contents, and patches only from `previousRevision`, so an event's entries go through it too.
- **Gateway B** (`src/gateway.ts`, `src/gateway-role/`). It verifies each delivery and passes the body down as it came. **Carried unchanged.**
- **The demo page** (`demo/src/demo.ts`). In step 4 of the happy path X syncs, and in "Messages that cross" X syncs on the event that beats its write's reply. **Adapted:** X applies the event with no call in both, and each caption says so (DI8).
- **The tests.** The events' whole-body assertions, in `test/lane/collection-events.test.ts` and step 3 of `test/scenarios/events.ts`, gain each entry's patch. Several client tests reach a sync through an event, such as step 4 of the scenario and "R16: runs one catch-up at a time…" in `test/lane/copies.test.ts`. **Adapted:** each either asserts the apply that now happens, or reaches its sync by a gap, a trigger or an event with no contents (Q3).
- **The rule-coverage check** (`scripts/check-rule-coverage.mjs`). **Carried unchanged,** since no rule's ID changes (DI7) and R25 stays designed, not built (DI6).

Missing:

1. Contents or a patch on each entry of an event, computed once per write.
2. The client's rule for applying an event.
3. A merge that keeps contents, or one that drops them (Q2).
4. The threshold past which an event carries no contents (Q3).
5. The proposal's rewritten sections (DI7).
6. The demo's happy path with no call in step 4.
7. A set: a sync that names a list of uri-specifications, each with its own `from`, kept as one subscription (DI9, DI10).
8. The parameter a subscriber asks for contents with, on a sync that carries a `delivery` (D3). Its name is still to be proposed.

## Design intent

- **DI1. An event to a subscriber that asked for contents carries what a catch-up from its `previousMoment` would bring, up to its moment** (D3). An event to any other subscriber is today's. Each entry in `changes` has a catch-up entry's shape (the proposal's R19): the change-set entry, with the resource's `contents` or a `patch` from its `previousRevision`, and a deletion with neither. An entry MAY carry neither, and a client then reads it as today's entry, a uri and a revision.
  - **C1.** For an event that took in no other, each entry's `previousRevision` is the resource's revision at `previousMoment`. R10 has the event name every change after `previousMoment` that its subscriber may read, and such an event names only its own moment's changes, so no covered resource changed between the two moments.
- **DI2. A server computes each resource's change once per write, and every subscription covering that resource gets an entry built from that one diff.** The diff runs between the row the write superseded and the row it wrote, both of which the write already holds, so it costs no read. Which entries a subscription gets, and whether their contents fit, is decided for each subscription, but nothing is diffed for one. This is where the cost moves. Without contents, each subscriber's sync made the server scan, diff and answer a request. With them, the server diffs once, and only a client out of step syncs.
  - **C2.** `Write.#add` reads the path's newest row, contents included, before it inserts the new one, and returns it as `Written.previous`. So `#write` holds both rows when it calls `stage`.
- **DI3. A client applies an event only when `previousMoment` <= the moment it is caught up to < the event's moment.** The event's moment is the greatest `revision` in its `changes`. On the uri-specification the event names:
  - **`previousMoment` is later than the client's moment.** An event before this one went unaccounted for: it was lost or is late, or the sync it prompted did not apply in full. The client syncs, as the proposal's R11 says today.
  - **The event's moment is at or before the client's moment.** The event is late or repeated, and the client ignores it. This case matters once events carry contents. A client that started over at `"107"` holds no copy of ticket-5, created at `"103"` and deleted at `"106"`, and taking a late event's contents for `"103"` would put ticket-5 back. R15 can't stop that, since there is no copy to compare with.
  - **Between the two.** The client takes each entry that is later than both its moment and its copy (R15): a deletion as a tombstone, `contents` as its copy, and a `patch` only onto a copy at its `previousRevision` (R19). If it took or already held every entry, it is caught up to the event's moment, with no call. This is the writer's case, and now every other client's too.
  - **An entry it can't take brings a sync:** one it lacks that carries neither contents nor a patch, or a patch from a revision it doesn't hold. So does an event with no `changes`.
  - **No `previousMoment`.** The client never moves on such an event, as today.

  X, caught up to `"107"`, receives these in turn:

  | Event | `previousMoment` | Moment | X does | X is caught up to |
  |---|---|---|---|---|
  | Y's close of ticket-3 | `"107"` | `"108"` | applies its patch | `"108"` |
  | the same, delivered again | `"107"` | `"108"` | ignores it | `"108"` |
  | Y's next change, after one X never got | `"109"` | `"110"` | syncs from `"108"` | `"110"` |
- **DI4. Past a size threshold, an event carries no contents, and its subscribers sync.** The 10 MB import's event leaves out every entry's contents, by the threshold Q3 states. Its 10,000 entries alone, at about 100 bytes each, still pass 256 KiB, so it leaves out `changes` too, as R10 already says, and every subscriber, the writer included, syncs from `previousMoment`. That catch-up brings the moment whole, since a catch-up never stops partway through one (R14). Or it answers `momentTooLarge`, and the client starts over with a first read, which pages freely.
- **DI5. A coalesced event still names each uri once, and every change after its `previousMoment`,** so DI1 holds for it too, and the client applies it by DI3 like any other. Q2 asks what its entries carry.
- **DI6. An event carries a resource's contents or patch only to a subscriber that may read it, checked as the event is built.** The proposal's R25 makes that a MUST, as a sync's check is, and naming a resource by uri and revision stays the MAY it is today. A retry sends the body as it was built. SEP-3415's § *Authorization* has the server re-verify permissions periodically, and end a subscription whose subscriber has lost access. D27's sentence on events and § *Security Implications* change with it (DI7). The prototype has one level of access, so it builds no check.
  - **C4.** The proposal's R18 has a server process a sync's `delivery` under SEP-3415's rules for `events/subscribe`, and names the principal as part of a subscription's key. So a server already knows which subscriptions one principal holds.
  - **C3.** `scripts/check-rule-coverage.mjs` leaves out R6 and R25 as designed, not built, and § *Tested, and not yet tested* in the proposal lists "access that differs by principal (R25)" among what is not built.
- **DI7. The proposal is revised in place, and each rule keeps its ID.**
  - **Rewritten:** D5, which keeps events without contents as the default and adds contents for a subscriber that asks, on the basis of B1, DI2 and D3. R10's bullet on `changes` (DI1, DI4) and its bullet on coalescing (Q2). R11, to DI3's cases. R25, and D27's sentence on events (DI6). The Abstract, whose first paragraph says the event carries none of the contents, whose second has any client lacking a change sync, and whose fourth says an event carries no state. § *Specification*'s opening paragraph, which says the same. § *Security Implications*' points on misdelivery and on checking events (DI6, D3).
  - **The happy path's steps 3 and 4.** Step 3 shows the event in § *Objective*, and in step 4 both clients move with no call. R13, whose example is step 4's sync today, moves under a new less common case, "A change too large for its event", built on DI4's import.
  - **Reread and touched where they lean on events carrying nothing:** R9, whose writer "gets them from a sync" for the resources its write changed but it did not send, and now gets them from its own event. R19, to say an event's entries share its shape. § *SEP-3415's open question 2*, whose paragraph says the shared machinery carries "only which resources changed" and quotes payload minimality. The quotation stays, since contents are opt-in (D3), and the paragraph says so. § *Why is this different from task state sync?*. "Messages that cross" and "A writer's own event arrives late", whose clients now take some events with no call. D19 and D29. § *Reference Implementation*'s tested list and count, last.
- **DI8. The demo shows a caught-up client applying an event with no call.** X and Y ask for contents (D3). In step 4 of the happy path X applies the patch, and its wire to A stays empty, as Y's does today. Its caption names the patch. In "Messages that cross", X takes its own change from the event that beats the reply, and Y's deletion from the next event, each with no call. "Missed events" keeps its story, since X still syncs on reconnecting, and so does "A writer's own event arrives late", since X still syncs on a gap.
- **DI9. A client may name a set, and the set is one subscription, so one moment's change sends it one event** (D2, D4 and D6). A sync that carries a `delivery` names the set's uri-specifications in a list, so SEP-3415 keys the set as one subscription. A client that keeps its collections apart sends a sync for each, as today, and each moves on its own. X names `tickets/{id}` and `notes/{id}`, which share the timeline `work`, in one sync.
  - **Timelines stay the server's choice.** A set shares a moment only within a timeline, since moments on two timelines do not compare. Resources that change together already share one (the proposal's R4), so every change that could split a client's copies falls inside one set. Each listed uri-specification names its `timelineId` (D8), so a client groups its set before it subscribes. A server still refuses a list that spans two timelines, and its error groups the list by timeline (D5).
  - **When ticket-9 and its note close at `"108"`, X gets one event, whose `data` is `{ "timelineId": "work", "moment": "108" }`** (D6, D8). X then syncs the set from the moment it holds, and the sync brings both changes or neither. SEP-3415's envelope already says which subscription the event is for, so `data` does not repeat the list.
  - **The event carries no `previousMoment`** (D6). X skips an event at or before the moment it holds, and syncs on any other.
  - **A client holds what arrives while the set is syncing.** The proposal's R16 already holds events for the uri-specification that is syncing. This widens it to the set, so the client is behind the server and still one picture of it.
- **DI10. One sync catches up a set, each uri-specification from its own moment, and all of them stop at one moment** (D4). A client behind on tickets and notes names both, each with its own `from`. A uri-specification it reads for the first time names none. The result brings each one's changes, and all of them end at its `nextFrom`, so the client applies it as one step. A list of one is today's sync. A client that polls sends the same list with no `delivery`, and holds no subscription.
  - **A page still ends at a moment and never splits one** (the proposal's R14). The server reads the timeline once from the earliest `from` named, and stops where it would for one uri-specification.
  - **Until the catch-up passes the latest `from` named, a page can leave the set at different moments.** Say X holds tickets at `"100"` and notes at `"103"`. A page that stops at `"102"` leaves tickets at `"102"` and notes at `"103"`. So the client holds each page, and every event that arrives, and applies them all once `hasMore` is false.

## Constraints

- **This repo's CLAUDE.md:** an independent implementation with no MCP SDK, the spec's `schema.ts` as its only schema, and types written in the spec's style. Nothing is pushed until Larry asks, since both remotes are public.
- **SEP-3415 at its merge commit `8a18b4b`.** Its subscription key, `(principal, delivery.url, name, arguments)`, stays fixed for a subscription's life (D4). Also its body size ("Servers SHOULD keep delivery bodies at or under 256 KiB", and a `413` ends retries for that event), its § *Payload minimality* (D3), and its § *Authorization* on delivery time (DI6).
- **`.claude/rules/testing.md` and `workers.md`** apply to the lanes and the Durable Object code.
- **The proposal's check,** this repo's `scripts/check-proposal.mjs`, passes on the revised file.

## Beyond this task

- **One catch-up shared by every subscriber that syncs from the same moment** (Larry, 2026-12-10). After an event, every client in step on a uri-specification holds the same moment, so a server can build that catch-up once and serve it to each.
  - **A cached catch-up never goes stale.** The proposal's R5 lets no change appear at or before a moment a client has seen, so a catch-up from `"107"` to `"108"` stays true. The cache needs eviction, never invalidation.
  - **Its key is the uri-specification, the `from`, the moment it ends at and the patch formats.** A server that builds it without regard to access filters each copy by its reader's access as it serves it.
  - **A client that asks after the timeline has moved on gets the cached catch-up as its first page.** Say the server holds `"107"` to `"108"` and the timeline is at `"110"`. A client syncing from `"107"` gets that page with `hasMore` true, and then `"108"` to `"110"`, which the server builds and caches in turn. The proposal's R14 already lets a page end at any moment, so no two patches are ever merged.
  - **A set's sync draws on the same cache.** Each of its uri-specifications names its own `from` (D4), so each one's page comes from that uri-specification's cache.
  - ⚠️ Design consideration: nothing here should make a catch-up's result depend on more than its uri-specification, its `from`, its patch formats and its reader's access.
- **The reference implementation in an official SDK** (`tasks/backlog.md`), whose commit hook would build each entry as `stage` does.

## Open questions

- **Q7. Does a media type name a specification's format, as it names a resource's and a patch's (the proposal's D26)?** (Larry, 2026-11-23.) Today a uri-specification is a `uri`, a `uriTemplate`, or later a `uriGlob`, each a key of its own. A typed one would have a patch's shape: `{"mimeType": "text/vnd.mcp.uri-glob", "text": "file:///tickets/**/*.md"}`. That type's name is a placeholder.
  - **(a) A typed specification takes uriGlob's place, and its format covers by uri alone.** `uri` and `uriTemplate` stay keys, since core lists them and `Mcp-Name` carries them (R22). A glob is the first format, and a later one needs no new key. D26 leans on registered types such as `application/merge-patch+json`. Neither a template nor a glob seems to have one, which was not checked, so the extension would mint them.
  - **(b) As (a), and a format may cover by contents,** as a Lumenize query does: `{"mimeType": "application/vnd.lumenize.query+json", "text": "{\"type\":\"ticket\",\"where\":{\"status\":\"open\"}}"}`. This is a new feature, since every rule about coverage today matches on the uri:
    - **A resource enters and leaves without being created or deleted.** Closing ticket-3 takes it out of the open tickets. A change's entry would read `deleted` for one that left and `created` for one that entered, and the server tests the row before the write and the row after.
    - **The server can't tell from two queries whether they cover a resource in common,** which R1 uses to put them on one timeline, or whether a listed one covers an unlisted one (R24).
    - **A query is awkward where a uri sits today:** in `Mcp-Name`, in every event's `data`, and in the subscription's key, which needs a rule for when two queries are the same one.
    - **A server has nowhere to list the formats it takes,** since `resources/templates/list` lists templates.
  - **(c) Every specification is typed,** `uri` and `uriTemplate` included. One shape, but it parts from the keys core uses in `resources/read` and `resources/templates/list`.
  - **(d) Keep the keys,** and add `uriGlob` as the proposal plans.
  - **Recommendation: (a) in the rules, with (b) named as what a format may later do.** A media type gives no interoperability for a query, since a client has to know the server's language. What it gives is reuse: moments, events, catch-ups and sets work for any format, so Lumenize's live queries could use the extension without the extension choosing a query language. The risk in (b) is the working group reading it as GraphQL subscriptions, the kind of weight that sank the first flavor. A list of typed specifications also makes Q8's `Mcp-Name` rule harder, so the two are answered together.
- **Q8. What does `Mcp-Name` carry for a sync that names a list (D4)?** The proposal's R22 has it carry the sync's one `uri` or `uriTemplate`, as `resources/read`'s carries its `uri`. A list of one keeps that. Q7 is answered with this one, since a typed specification makes the header harder still. Its options are not drafted yet: SEP-2243, which defines `Mcp-Name`, is to be reread for whether the header may carry more than one value.
- **Q10. What does a set's sync answer when its principal may not read one of its uri-specifications?** (Larry, 2026-12-10, from Lumenize's D6 in `../lumenize/tasks/a-tab-subscribes-in-batches.md`.) SEP-3415 answers a refusal with one JSON-RPC error, and has "no partial-success model, because each request carries one subscription". D4 makes a set one subscription. So today a `Forbidden` on one uri-specification fails the whole set. Say X's set holds `tickets/{id}` and `notes/{id}`, and X loses access to notes. Every sync of the set then fails, and X stops seeing tickets too.
  - **(a) The refusal is data in the set's one result (recommended).** The result leaves out every resource the principal may not read, since a read checks access (R25). It names each uri-specification it refused, with the error a sync of that uri-specification alone would return. An error about the request itself, such as a list that spans two timelines (D5), stays the one error response. SEP-3415's § *Rationale* objects to "partial-failure result shapes" and "error routing per entry" in a batch of subscriptions. A set is one subscription with one `nextFrom` and one `nextPollMs`, and its result only says what each uri-specification brought. Lumenize's D6 does this for a tab's batch.
  - **(b) The whole set fails, as today.** The client learns which uri-specification failed only by syncing each one alone, and a revoke on one collection stops every collection in the set.

## Decisions

| ID | Decision | Rejected alternative, and why |
|---|---|---|
| D1 | An event carries its change, and a client in step applies it with no call (Larry, 2026-11-20). | Events without contents, the proposal's D5 today: every client but the writer syncs on every change, and the server computes the same patch once for each sync. Building each catch-up once and serving it to every subscriber with the same `from`: still a request from each subscriber for each change, and a cache to invalidate as the timeline moves. **Reversed by D6 (2026-12-10).** |
| D2 | A server groups by subscriber the subscriptions it holds, within a timeline, and timelines stay the server's choice (Larry, 2026-11-23). D4 replaces the server's grouping with a set the client names as one subscription. | One timeline for every server, which would make any two collections comparable and serializes all of a server's writes (the proposal's R5). A uri-specification that covers the collections, the proposal's answer today: a server has to list one, and two collections cut from one type by different filters, as two Lumenize queries are, have none short of the whole type. |
| D3 | An event carries contents or patches only to a subscriber that asks, and a client SHOULD ask only when everything that receives its deliveries may see them (Larry, 2026-11-27, answering Q1). The ask is a parameter on a sync that carries a `delivery`, stored with the subscription. A subscription made by `events/subscribe` can't ask, so its events carry none. The extension meets SEP-3415's § *Payload minimality* by default (B4), and a client that doesn't ask keeps today's cost: it syncs on each change. | Contents for every subscriber, Q1's (a), departing from the SHOULD: on 2026-11-23, in the working group's Discord, NickC (OpenAI) and Sean Kwon described relays that are not trusted with bodies, for hosts behind NAT that sleep, and Peter agreed that one would need end-to-end encryption. The exposure is not theoretical, and a server can't see what receives at a URL, so only the client can judge it. Contents by default with an opt-out, Q1's (b): the default departs from the SHOULD, and the cautious client carries the burden. A signature does not settle it: every SEP-3415 delivery is signed, so a relay that checks the signature refuses a flood, but checking it still lets the relay read the body. **Reversed by D6 (2026-12-10):** no event carries contents, for any subscriber. |
| D4 | A set is one subscription (Larry, 2026-12-02, answering Q6 and so settling Q5). A sync that carries a `delivery` names a list of uri-specifications, each with its own `from`. The server ends every one at the result's `nextFrom`, and a client holds the pages and events that arrive until `hasMore` is false (DI10). A list of one is today's sync. A set is the client's choice: the extension allows one and requires none, and a product such as Lumenize may use only sets (Larry, 2026-12-02). SEP-3415 keys a subscription by `(principal, delivery.url, name, arguments)`, all four fixed for its life, so a client that changes its list unsubscribes and subscribes anew. For a Lumenize page that happens only when its route changes. A modal adds its uri-specifications to the page's set rather than replacing it, so the page stays current behind the modal and closing it needs no catch-up. | The server infers the set from separate subscriptions, Larry's first form: SEP-3415 signs each delivery with one subscription's secret and names it in `X-MCP-Subscription-Id`, so an event for several has neither. A client that polls also holds no subscriptions to infer from. A list whose entries are separate subscriptions, each with its own `from`, `nextFrom` and errors: the batching SEP-3415's § *Rationale* turns down, with a `nextPollMs`, a result shape and an error route for each entry. Each result names its timeline by an id, and the client syncs each to a `to` moment: clients would see timelines, which the proposal keeps the server's, and the server can line the moments up itself. No joint sync, Q6's (c): two collections that no listed uri-specification covers stay apart between syncs, against Goal 6. |
| D5 | A server refuses a list whose uri-specifications lie on more than one timeline, with `InvalidParams` (Larry, 2026-12-02, answering Q9). The error's `data` gives the list in groups, one for each timeline, and names no timeline. The client sends each group as a set of its own, and may keep the grouping for its next list. No client sees a timeline (the proposal's § *Timelines and moments*), so only the server can split the list. A list holding tickets and a person's presence spans two on a server that keeps presence on a timeline of its own. **Amended by D8 (2026-12-10):** clients now see each timeline's `timelineId`, so the error's groups name theirs. | Accept the list, with a `nextFrom` for each timeline: the set has more than one moment, and its events more than one `previousMoment`, which undoes DI9. List each uri-specification's timeline in `resources/templates/list`: a client builds its sets right the first time, but timelines become part of what a server shows, so re-partitioning them changes what clients see. Refuse with no grouping: the client can't tell how to split its list. |
| D6 | An event names only the moment of its change: its `data` is `{ "moment": "108" }` (Larry, 2026-12-10, reversing D1 and D3). D8 adds the timeline's `timelineId`. A client at or past that moment skips the event, and any other client syncs from the moment it holds. Lumenize made the same change for its tabs the same day, in D2 of its `tasks/a-tab-subscribes-in-batches.md`. In the proposal this drops R10's `changes`, R9's rule for a writer's own copy, and D29's `previousMoment`, along with the last-sent moment a server keeps for each subscription. It settles Q2, Q3 and Q4, which asked about contents an event no longer carries. D1's rejected alternative said a shared catch-up needs a cache to invalidate as the timeline moves. It needs none (§ *Beyond this task*). | Contents or patches in the event, D1 and D3: a server builds every patch and checks every reader at each commit. Naming each changed resource and its revision, as R10 does today: a server that fills defaults or normalizes on write leaves the writer's copy different from the revision the reply names. So the writer syncs anyway, and R9's rule for it is wrong for such a server. The moment as `eventId`, with `data` empty: it gives SEP-3415's deduplication field a second job. No moment at all: every retry and duplicate costs a sync. Keeping `previousMoment`: a client that syncs on every event past its moment recovers a lost event at the next one, which is when `previousMoment` would have shown the loss. |
| D7 | An event goes only to a subscription that covers a resource the change touched, as the proposal's R10 has it (Larry, 2026-12-10). Lumenize sends its moment the same way, in DI9 of its `tasks/a-tab-subscribes-in-batches.md`. | An event to every subscription on the timeline: a client syncs for changes it never sees, and each event tells it that something it cannot read has changed. |
| D8 | A client sees each timeline's `timelineId` (Larry, 2026-12-10, option (a)). A server names it beside each uri-specification it lists in `resources/templates/list`, beside `nextFrom` in each sync result, and in each event, whose `data` becomes `{ "timelineId": "work", "moment": "108" }`. A client compares a `timelineId` only for equality, and a server never reuses one for another timeline. So a client groups its set before it subscribes. When its set holds everything it reads on a timeline, as a Lumenize page's does, it keeps one moment for that timeline. A sync result names the `timelineId` for a template the server doesn't list, too (the proposal's R24). For Lumenize the `timelineId` is the host, such as `tenant1.crm.acme.lumenize.dev`. D5's refusal stays, as the check for a client that groups wrongly. In the proposal this replaces the opening of § *Timelines and moments*, which says no client sees a timeline. | Listings and sync results only, with the event at `{ "moment": "108" }`: the client works out each subscription's timeline itself, when the server could hand it over for a few bytes. Timelines unseen, as today: a client learns the grouping only when D5 refuses its list. D5's reason against listing them, that re-partitioning changes what clients see: D5's error already shows the grouping, and the proposal has no rule for re-partitioning, since R1 assigns timelines over every uri-specification a server could ever list. `timeline` as the field's name: a timeline is the server's record of changes, not a string, so the `Id` suffix says the field names one, as SEP-3415's `eventId` does. |
