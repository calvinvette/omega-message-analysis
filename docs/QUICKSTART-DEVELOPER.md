# Review the mixed conversation fixture

Use Git and a Markdown viewer. The design exercise needs no device access, provider account, server or application secrets.

```sh
git status --short --branch
git log -1 --oneline
git diff --check
```

Read [MSG-1 through MSG-5](../SPEC.md) and the [module map](CODE_ATLAS.md). Draft the proposed `fixtures/conversations/mixed.json` with fictional text, email, voicemail and calls. Include two people with the same display name and the following timestamp cases.

| Original value | Expected handling |
| --- | --- |
| `2026-11-01T01:15:00-04:00` | Preserve offset and place at 05:15 UTC |
| `2026-11-01T01:15:00-05:00` | Same clock reading, different instant at 06:15 UTC |
| `2026-11-01T06:15:00Z` | Tie with the previous instant, use stable ID for display |
| Missing | Keep visible outside timed replay |

For `[05:15, 06:15)` UTC on this date, only the first timed example qualifies. Reimport the fixture and compare counts. If equal local times collapse, check that the original offset survives normalization. The [plan](superpowers/plans/2026-12-20-omega-message-analysis.md) proposes the adapter, tests and controls. No local build or mock server exists yet.
