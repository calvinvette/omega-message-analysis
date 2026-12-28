# Message Analysis progress

## 2026-12-28 · Mixed-channel fixture design

- **Complete** — The [atlas](docs/CODE_ATLAS.md) maps import, participant authorization, playback, movement and the optional Court Research handoff.
- **In progress** — Designing a synthetic conversation with conflicting revisions, a repeated clock hour, equal instants and one unknown time. The importer and solution package remain planned.
- **Dependencies** — Confirm supported input formats, offline evidence handling and the authorized Core link contract. Independent playback must work without a court installation.
- **Next** — Add the fictional export, implement repeat-import assertions and use a fake clock to test the exact interval boundaries.

**Lesson for contributors** — Keep the original offset and stable record ID. A display tie-breaker cannot establish which real-world event occurred first.
