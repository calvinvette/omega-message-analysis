# Message Analysis Implementation Plan

> Use Superpowers executing-plans or subagent-driven-development. Validate each increment with synthetic conversations.

**Goal** · Import, filter and replay a conversation without Court Research, then open the same authorized view from a court record.

**Architecture** · A solution-owned import adapter preserves source data and resolves participant references. HostUI renders linked views. Core supplies policy checks, progress and short-lived cross-solution references.

**Tech stack** · Core v1, PostgreSQL, RustFS, Kafka-backed Hub and shared HostUI views, including Capacitor clients.

**Spec** · [Message Analysis](../../../SPEC.md) and [shared contracts](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md).

## Global constraints

Use `[from, to)` UTC ranges and preserve original offsets. Do not infer identity from names. Message content, precise location and attachment URLs stay outside the Hub and generic logs. Paths and test commands are proposals.

## Review focus

Test repeated local hours, duplicate imports, equal instants, identical participant names and a link revoked while the client is suspended.

## 1. Ingest and normalize · MSG-1, MSG-2

- [ ] Create `fixtures/conversations/mixed.json` with text, email, voicemail and call records. Include two distinct people with the same display name, two representations of the same instant, a missing timestamp and a repeated local hour with different offsets. Add `tests/import/` for repeat imports and conflicting revisions.
- [ ] Implement `src/import/` with stable source and record identifiers, version hashes, original timestamp, normalized UTC instant, channel, workspace and protected evidence reference. Preserve a conflict for review. Publish import and attachment progress without bodies. Confirm duplicate import changes no totals and errors retain a retry path.
- [ ] Add `src/participants/` and `tests/participants/`. Authorize each lookup. Filter by a verified reference, revoke the association and reload the saved view. Expect no rows from the namesake or another workspace. Commit the importer separately from client integration.

## 2. Replay and synchronized views · MSG-3, MSG-4

- [ ] Build `src/replay/` and `tests/replay/` with a fake clock. Sort known times by instant and stable source ID, label ties and keep unknowns outside playback. Include the exact start, exclude the exact end and test stepping to the final item without wrapping.
- [ ] Add `src/views/conversation/` using shared worklist, graph, calendar and timeline controls. Verify seek, rewind, fast-forward, return to start, rate changes and forward-to-next-message keep selection synchronized without replaying events twice.
- [ ] Add `src/views/movement/` tests with an observed location, a gap and an inferred segment. Verify permission loss removes positions and recovery does not invent travel through the gap. Provide a readable non-animated alternative. Commit after browser and touch checks.

## 3. Independent delivery and linked views · MSG-5

- [ ] Declare `messages.timeline.open.v1` and optional `court.cases.open.v1` in `package/manifest.json`. Test approval, asynchronous load, lease loss and unload. `make test-standalone` must pass with no peer endpoint, court account or court data.
- [ ] Add `src/links/` and `tests/links/` for both directions. Resolve only after current authorization and a verified mapping. Compare the resolved view with the same manual filter. Deny cross-workspace, expired or replayed references after role loss. Resume a suspended mobile client after revocation and confirm no stale preview appears.
- [ ] Run `make test-linked` with both installation orders and an interrupted peer update. Keep the local conversation open if the peer disappears. Submit sanitized results and version compatibility for human release review.
