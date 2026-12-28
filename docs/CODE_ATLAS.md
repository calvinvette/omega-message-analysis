# Message Analysis code atlas

**Design checkpoint · 28 December 2026**

Message Analysis will import and review authorized communications independently of Court Research. This checkout contains a [specification](../SPEC.md), [phased plan](superpowers/plans/2026-12-20-omega-message-analysis.md), [overview](../README.md) and developer guides. The proposed service and package have yet to be built. The HostUI demonstration uses synthetic data.

## Ownership and data flow

The solution retains original messages, precise locations and evidence references. PostgreSQL and RustFS are the planned data stores. Core checks authorization and carries progress through its Kafka-backed Hub. HostUI supplies shared views for web and Capacitor clients.

![Proposed import, storage, policy and presentation boundaries](diagrams/architecture.png)

[Architecture source](diagrams/architecture.mmd)

| Proposed path | Responsibility |
| --- | --- |
| `src/import/` | Stable source IDs, hashes, original timestamps, offsets, normalized instants and version conflicts |
| `src/participants/` | Verified mappings and authorized selection across views |
| `src/replay/` | One clock with deterministic ordering, seek, speed and step controls |
| `src/views/conversation/` | Shared selection across list, calendar, graph and timeline |
| `src/views/movement/` | Observations, gaps and clearly labeled inferences with a readable static alternative |
| `src/links/`, `package/manifest.json` | Register `messages.timeline.open.v1` and discover permitted case actions |

![Planned modules sharing selection and a playback cursor](diagrams/modules.png)

[Module source](diagrams/modules.mmd)

## Three paths to review

**Import a conversation twice.** An identical item reuses its version. Changed bytes under a known source ID remain available for review. Generic progress events omit content and attachment URLs.

![Identity and version checks during import](diagrams/import.png)

[Import sequence source](diagrams/import.mmd)

**Follow one participant.** A verified reference selects the person. A UTC range includes its start and excludes its end. Stable source IDs resolve display ties without implying which event occurred first. Leave unknown times outside timed playback.

![Cursor and observation handling during replay](diagrams/replay.png)

[Replay sequence source](diagrams/replay.mmd)

**Open a case.** Require the optional `court.cases.open.v1` action and recheck both grants. Inbound timeline links should yield the same result as the equivalent manual filter. Keep the conversation usable if the peer disappears.

![Case handoff and denial after permission loss](diagrams/linked-case.png)

[Case sequence source](diagrams/linked-case.mmd)

## Contribute

Run `git diff --check`, then use the [developer exercise](QUICKSTART-DEVELOPER.md) and [test plan](TESTING_PLAN.md) to review fixture behavior. See [deployment](DEPLOYMENT.md) for release boundaries and [progress](../PROGRESS.md) for decisions still open.
