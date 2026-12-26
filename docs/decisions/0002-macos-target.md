# ADR 0002 - macOS initial target

- Status: Accepted
- Date: 2026-12-26

## Context

The intended development machine is an Apple Silicon M2 laptop with 16 GB unified memory.

## Decision or proposal

Use native arm64 macOS for the first evaluation and 1080p external testing.

## Alternatives considered

Windows first might broaden wheel options but would shift away from the primary development hardware.

## Consequences

Prioritizes portable device adapters and thermal profiling on the actual machine.

## Limitations

Wheel and renderer behavior remains unverified.

## Validation requirements

Record exact macOS build, engine, display and test matrix.

## Related documentation

[macOS initial target specification](../hardware/macos-compatibility.md)
