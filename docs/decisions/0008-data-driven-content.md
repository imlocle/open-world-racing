# ADR 0008 - Data-driven content

- Status: Proposed
- Date: 2026-12-26

## Context

Contributors need to extend the game without changing core systems.

## Decision or proposal

Validate declarative versioned definitions and package manifests into typed registries. Assess JSON and trusted Resources by boundary.

## Alternatives considered

Runtime scripts offer flexibility with broader maintenance and security cost; compiled definitions burden contributors.

## Consequences

Stable IDs support ownership, dependency and save migration.

## Limitations

Example schemas are preliminary and semantic validation remains to be built.

## Validation requirements

Review official and optional fixtures and prove rollback on invalid package.

## Related documentation

[Data-driven content specification](../content/content-specification.md)
