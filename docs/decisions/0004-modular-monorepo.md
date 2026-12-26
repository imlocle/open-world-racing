# ADR 0004 - Modular monorepo

- Status: Accepted
- Date: 2026-12-26

## Context

One application needs cohesive domain boundaries and reviewable content tooling.

## Decision or proposal

Use a single repository with explicit game, content, native, sources and tests boundaries.

## Alternatives considered

Multiple repositories would complicate coordination; a flat tree would obscure asset and test ownership.

## Consequences

Keep logical modules in one local process and use scoped composition.

## Limitations

Add module directories when code lands; validate actual coupling later.

## Validation requirements

Review dependencies and demonstrate the engine imports only the intended tree.

## Related documentation

[Modular monorepo specification](../architecture/module-boundaries.md)
