# Message Analysis installation design

No image, server, package manifest, hosted endpoint or production pipeline ships with this design checkpoint. The [plan](superpowers/plans/2026-12-20-omega-message-analysis.md) targets an independently installed solution with HostUI web and mobile views.

## Proposed deployment sequence

1. Provision an isolated test workspace, fictional export and scoped storage. Retain PostgreSQL versions and the matching RustFS evidence together. Keep source credentials and precise locations out of build inputs.
2. Connect to Core policy and progress contracts. Restrict communications to private services or verified TLS endpoints. Authorize participant and source lookups in the owning service. Publish only sanitized status.
3. Approve the exact package digest and grant `messages.timeline.open.v1`. Confirm local playback with Court Research absent. Add the optional peer and repeat the [linked checks](TESTING_PLAN.md).
4. Resolve production source formats and offline evidence policy before enabling real imports or mobile caches. Verify that a resumed client checks permissions before displaying a previously open view.

For rollback, pause imports, keep version and source associations intact, retire the affected lease and confirm the prior package understands retained data. Recheck duplicate imports, access revocation and playback after restoration.
