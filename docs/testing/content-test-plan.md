# Content test plan

Validate every example against its schema. Once implemented, also validate duplicate IDs, version range resolution, missing/optional deps, cycles, case collisions, out-of-root paths, banned content classes, oversized data and malformed supported assets. Check that a failed stage leaves the last registry active.

Test add, upgrade, remove and restore on saves with active vehicles, pending events and region progress. Verify missing references stay recoverable, unknown versions fail cleanly, and migration/save interruption leaves an intact revision. Use synthetic fixtures and verify budget errors have actionable IDs and field paths. See [content validation](../content/content-validation.md) and [save policy](../architecture/save-system.md).
