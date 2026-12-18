# The prototype takes SEP-3415's types from the Events extension's published schema

**Status:** Pass 1, drafted 2026-12-17 for Larry's read. It waits on nothing, and goes before `events-carry-only-the-moment.md`'s catch-up, since that file's D10 moves the event to poll mode, whose types this task brings. It has no phases yet. Q1 and Q2 are Larry's, each with a recommendation.

## Conventions

IDs are numbered in the order items were raised, and never reused, so Q2 is the second question asked, wherever it sits. A gap is an item removed or answered.

- `B` is something in today's code that stands in the way.
- `DI` is an item of design intent, and `C` a claim a reviewer can check against the code or a cited text.
- `Q` is an open question, and `D` a decision.

## Objective

**The prototype's Events types are the Events extension's own `schema/beta/schema.ts`, copied in unchanged, and the extension's types extend them.**

## Context

The prototype hand-wrote the parts of SEP-3415 it uses, in `src/events-types.ts`, because the SEP shipped no TypeScript. The Events extension now publishes its types. [ext-events#38](https://github.com/modelcontextprotocol/ext-events/pull/38), by Akshit, merged on 2026-12-11 (merge commit 537c03d) and closed issue #28. It added `schema/beta/schema.ts`, `schema.json` generated from it with the core generator, and `spec.types.ts`, a copy of the core 2026-07-28 types that `schema.ts` imports. Its CI validates the specification's 21 JSON examples against those types.

A hand-kept copy of another extension's types is what this repo's CLAUDE.md rules out for the core spec: one schema, from the TypeScript the spec publishes, and no second copy. So the Events copy goes the same way the core copy went, and the extension's types extend the published ones, which is what a reader in the working group would compare them against.

- **B1.** `src/events-types.ts` restates SEP-3415 from its prose at commit b08e4f9, and its header says the SEP "ships no TypeScript". `README.md` says the same.
- **B2.** Its names differ from the published ones: `EventsSubscribeRequestParams` against `SubscribeEventsRequestParams`, `EventsListResult` against `ListEventsResult`, `WebhookDeliveryStatus` against `DeliveryStatus`, and `VerificationEnvelope` against `WebhookVerificationEnvelope`. Six source files and two test files import them.
- **B3.** Its shapes are looser than the published ones, so requests the published schema refuses pass validation today (C2).

## Goals

1. **One copy of Events' types, the published one.** Today the prototype's copy drifts from the published text without anyone noticing: it lacks #27's `title`, which merged on 2026-12-08.
2. **The extension's types read as an extension of Events'.** Today `extension-types.ts` imports from a file of the prototype's own, so a reader can't tell which parts are Events' and which are the extension's.
3. **A request the Events schema refuses is refused here too.** Today the prototype accepts a `delivery` with no `mode`, and an `events/list` entry with no `description` (B3).

## Relationships

- **Gates `events-carry-only-the-moment.md`'s catch-up.** Its D10 sends the event by poll mode, and `PollEventsRequest` and `PollEventsResult` come with the published schema, so that work writes no Events types of its own.
- **Gated by nothing.** The published schema is at Beta, as the Events text the proposal pins is.

## Current state

Built already:

- **`src/events-types.ts`**, left behind. Every type in it has a published counterpart, except `EVENTS_EXTENSION`, the extension's identifier, which the published schema doesn't define (DI3).
- **`src/events-types.schema.json`**, left behind, replaced by the published `schema.json`.
- **`src/vendor/mcp-spec/2026-07-28/`**, carried over unchanged. It is the core spec's `schema.ts` at commit dae694f6. The Events schema's `spec.types.ts` copies the same revision at commit 2bbace5 (C1).
- **`scripts/generate-schemas.mjs`**, adapted: it drops the `events-types` pair, and keeps generating `resource-types` and `extension-types`.
- **`src/server-role/validation.ts`**, adapted: `REQUEST_DEFINITIONS` reads the Events methods from the published `schema.json`. It finds request definitions by their `method` constant and a required `id`, which the published file's `SubscribeEventsRequest` and its siblings have (C3).
- **`src/extension-types.ts`**, adapted: it imports `WebhookDelivery` and `DeliveryStatus` from the published schema.
- **Callers and tests**, adapted to the published names (B2) and its required fields.

## Design intent

- **DI1. The published files are copied in unchanged, at a pinned commit, and listed in `ATTRIBUTIONS.md`,** as the core spec's are. They live in `src/vendor/ext-events/<commit>/`, beside `src/vendor/mcp-spec/`. Q1 asks whether `spec.types.ts` comes with them.
- **DI2. The pin is the merge commit on ext-events' main, 537c03d**, the commit after which the published schema and the specification text are checked together. The proposal pins the Events text at c77b843, which is older. The text changed between them only by #27, which adds the optional `title`, and #32, which adds links (C4).
- **DI3. The identifier `io.modelcontextprotocol/events` moves into `extension-types.ts`**, beside `RESOURCE_EVENTS_EXTENSION`, since the published schema names it only in a comment.
- **DI4. The prototype validates what it receives against the published schema, as strictly as that schema says.** Where the published schema is stricter than the prototype's copy, the prototype changes, and its tests send what the schema requires. Where it is looser, the prototype keeps its own checks in code, as it does today for an `http:` callback URL on `events/unsubscribe`.
- **C1.** Events' `spec.types.ts` and the prototype's core copy declare the same types. They differ only in comments, such as the `#_meta` anchors and the `InvalidParamsError` examples. Checked on 2026-12-17 by comparing both with comments stripped.
- **C2.** These are the published schema's requirements that the prototype's copy lacks: `WebhookDelivery.mode` is required; `url` must match `^https://` and `secret` must match `^whsec_[A-Za-z0-9+/]{32,86}={0,2}$`; `EventType.description` is required; `SubscribeEventsResult.cursor` and `truncated` are required; `DeliveryStatus.lastError` is required, though it may be `null`.
- **C3.** Every Events request the prototype serves, `events/list`, `events/subscribe` and `events/unsubscribe`, has a definition in the published `schema.json` with a `method` constant and a required `id`.
- **C4.** `specification/beta/events/events.mdx` changed between c77b843 and 537c03d only by #27 and #32.
- **C5.** `typescript-json-schema`, run on `extension-types.ts` with its imports from the published schema, writes each referenced definition once, with no renamed duplicates such as `RequestParams_1`. This matters only if Q1 brings in a second copy of the core types.

## Constraints

- **This repo's CLAUDE.md:** the spec's `schema.ts` is the only schema, runtime validation comes from TypeScript types, and nothing is kept as a second copy by hand. Pushing publishes, so nothing is pushed until Larry asks.
- **`calibration.md` § 4:** C1 and C4 hold at today's commits, so the pin is what keeps them true, and a later move of the pin checks them again.

## Beyond this task

- ⚠️ Design consideration: when ext-events changes `schema/beta/schema.ts`, the pin moves in one step with the text the proposal cites, and the prototype's tests say what the change broke. The daily check reports such commits.
- ⚠️ Design consideration: the Filesystems strawman publishes no TypeScript, so `extension-types.ts` keeps its own copy of the resource operations. If that working group publishes a schema, its types go the same way.

## Open questions

- **Q1. How does the vendored `schema.ts` find the core types it imports from `./spec.types.js`?**
  - (a) Copy `spec.types.ts` in beside it, unchanged. The prototype then holds two copies of the core 2026-07-28 types, from two commits, that declare the same types (C1). Every vendored file stays byte-for-byte as published. The cost is C5, and a reader who wonders why there are two.
  - (b) Copy `schema.ts` with its one import line rewritten to the prototype's core copy. There is one copy of the core types, and one edited line in a vendored file, which `ATTRIBUTIONS.md` notes.
  - Recommendation: (a), if C5 holds, since "copied unchanged" is a property a reviewer checks with `diff` and doesn't have to trust. Otherwise (b).
- **Q2. Do the extension's types also go to the working group, beside the proposal?** On 2026-12-17 Larry said the extension should provide types once the Events schema landed.
  - (a) Prototype only. The proposal's § *Reference Implementation* links `extension-types.ts`, which now extends the published schema.
  - (b) A `schema.ts` in the proposal's PR, ext-events#19, that imports from `schema/beta/schema.ts` there. That repo's CI checks the proposal's JSON examples against it, as #38 checks Events'. It is copied from the prototype's `extension-types.ts` at a pinned commit, so the prototype stays its source.
  - Recommendation: (b), since that is where a reviewer of #19 reads, and #38 already built the check it would use. It changes #19, so it lands after this task, as a step of its own.
