---
id: SPEC-omega-message-analysis
companions: []
sources: []
---

# Message Analysis specification

## Why

An analyst needs to follow a conversation across channels without losing source evidence, confusing participants or depending on Court Research. The solution owns communications import, interpretation and access decisions for its records. HostUI supplies the reusable views.

## Capabilities

| ID | Intent | Success |
|---|---|---|
| MSG-1 | Import an authorized conversation. | Each item retains source, source ID, original timestamp and offset when available, normalized time, participants, channel and evidence reference. Reimporting the same input does not duplicate it. Conflicting versions and unknown timestamps remain visible for review. |
| MSG-2 | Follow the right participants. | Two people sharing a display name remain distinct. A verified participant selection filters list, timeline, calendar and graph consistently. A revoked participant reference cannot reveal data through a stored filter. |
| MSG-3 | Inspect the sequence of events. | Play, pause, return to start, seek, change speed and step to the next message across interleaved channels. Equal timestamps use a stable tie-breaker without claiming an unobserved sequence. Unknown times are listed outside timed replay. |
| MSG-4 | Compare events and movement. | Link one or more participants to permitted location observations. A missing location produces a gap. An inferred route or incident marker remains distinguishable from observed messages and recorded locations. |
| MSG-5 | Work independently or with Court Research. | Advertise `messages.timeline.open.v1`. Resolve a verified reference and interval under current permissions. Offer `court.cases.open.v1` only when compatible and permitted. Either peer can unload without corrupting local filters or imports. |

## Constraints

Follow the [shared contract](https://github.com/calvinvette/omega-platform/blob/main/docs/specs/spec-omega-platform/contracts.md). Use half-open UTC ranges while preserving original offsets and labeling ambiguous local times. Store raw messages, attachments and precise locations within the owning evidence boundary. No content in lifecycle events, generic telemetry or external notifications. Verify workspace, participant mapping and source permission at resolution and read time.

## Non-goals

No dependency on a court account, automatic cross-workspace joins, identity inference from display names, or representation of an inferred route as a recorded fact.

## Success signal

Run a synthetic mixed-channel import twice. A participant-filtered replay includes the range start, excludes the end, handles repeated local times, stops at the last message and shows unknowns separately. The result is identical when Court Research is absent. An expired cross-solution reference returns no preview.

## Open details

Select first production import formats and decide whether raw evidence may be cached offline. The initial demonstration can use a synthetic JSON export with no device access.
