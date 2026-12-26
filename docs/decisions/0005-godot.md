# ADR 0005 - Godot engine candidate

- Status: Proposed
- Date: 2026-12-26

## Context

Need an arm64 editor, 3D rendering, diagnostics and potential native integration.

## Decision or proposal

Evaluate Godot 4.8 standard with gameplay in GDScript and conditional C++ GDExtension.

## Alternatives considered

Consider a C++ application or commercial engine if Godot misses required outcomes.

## Consequences

Makes native modules optional and uses existing scene tooling.

## Limitations

Renderer, performance and device integration need physical evidence.

## Validation requirements

Compare renderer timings, exports, input paths and physics probes before pinning.

## Related documentation

[Godot engine candidate specification](../research/engine-evaluation.md)
