# ADR 0006 - Vehicle simulation strategy

- Status: Proposed
- Date: 2026-12-26

## Context

Simcade handling needs measurable mechanical differences and tire behavior.

## Decision or proposal

Compare VehicleBody3D to a custom raycast controller on an engine rigid body; stage shape casts behind observed contact issues.

## Alternatives considered

Consider upstream Jolt vehicle constraints or Project Chrono after assessing ownership and integration costs.

## Consequences

Explicit wheel forces provide telemetry and tune control at the cost of solver responsibility.

## Limitations

Accuracy, substeps and parameters remain open.

## Validation requirements

Exercise baseline, braking, curb behavior, slip and sustained physics budget.

## Related documentation

[Vehicle simulation strategy specification](../research/vehicle-physics-evaluation.md)
