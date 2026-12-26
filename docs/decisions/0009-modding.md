# ADR 0009 - Community modding

- Status: Proposed
- Date: 2026-12-26

## Context

The project aims to support official and separately distributed community content.

## Decision or proposal

Keep initial packages data-only and require an explicit player enable step.

## Alternatives considered

Executable mods offer more flexibility and require a substantially wider trust model.

## Consequences

Use shared validation with documented contributor workflow.

## Limitations

Support is gated on content stability, provenance and resource bounds.

## Validation requirements

Verify package isolation, version conflicts, migrations and missing content recovery.

## Related documentation

[Community modding specification](../community/modding.md)
