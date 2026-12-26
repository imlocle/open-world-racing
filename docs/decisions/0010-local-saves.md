# ADR 0010 - Local save persistence

- Status: Proposed
- Date: 2026-12-26

## Context

Offline career and garage need durable, recoverable local state.

## Decision or proposal

Use versioned local atomic snapshot files with backup and separate settings.

## Alternatives considered

SQLite could suit more complex queries later; engine object serialization would bind saves to scene layouts.

## Consequences

Schema migrations and stable IDs preserve ownership across revisions.

## Limitations

Atomic replacement and durability require platform testing.

## Validation requirements

Exercise interruption, concurrency, backup, versioning and package reinstatement.

## Related documentation

[Local save persistence specification](../architecture/save-system.md)
