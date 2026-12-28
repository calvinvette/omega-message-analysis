# Message Analysis test plan

The current checks are documentation review, Mermaid rendering and `git diff --check`. This repository has no executable suite or Makefile. The [build plan](superpowers/plans/2026-12-20-omega-message-analysis.md) proposes `make test-standalone` and `make test-linked`.

| Area | Fixture | Expected result |
| --- | --- | --- |
| Import | Repeated export and conflicting source revision | Same totals on repeat, conflicting bytes retained for review |
| Participant | Two namesakes and a saved filter with revoked mapping | Only the verified principal's permitted items, none after revocation |
| Time | Repeated local hour, equal UTC instants and missing times | Stable order, explicit ties and untimed list, half-open range |
| Replay | Fake clock, seek, speed change, step and pause | All views agree on selection, no duplicate events or wrap at end |
| Movement | Observed position, gap and inferred route | Clear labels, missing data stays missing, readable static alternative |
| Linked view | Expiry, wrong workspace, removed peer or mobile resume after revocation | No protected preview and no loss of local state |

Run synthetic fixtures without the peer first. Repeat both installation orders and compare a linked timeline with the same manual filter. Inspect generic logs and progress events for accidental message bodies, attachment URLs or locations. Preserve only sanitized results for review.
