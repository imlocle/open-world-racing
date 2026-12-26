# ADR 0001 - Desktop-first development

- Status: Accepted
- Date: 2026-12-26

## Context

Keep feasibility and initial play on desktop, with the smallest practical target matrix.

## Decision or proposal

Prioritize a desktop build and defer console and Raspberry Pi work. Treat Windows and Linux as future evaluation targets.

## Alternatives considered

Console-first or broad simultaneous delivery would impose more device, platform and packaging work.

## Consequences

The first probe can focus on controllability and build quality.

## Limitations

Desktop support varies by OS, CPU, renderer and input stack.

## Validation requirements

Verify a packaged macOS build and add explicit gates before expanding.

## Related documentation

[Desktop-first development specification](../planning/non-goals.md)
