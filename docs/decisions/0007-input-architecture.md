# ADR 0007 - Hardware-independent input

- Status: Proposed
- Date: 2026-12-26

## Context

Wheel, gamepad and keyboard have different physical inputs and capabilities.

## Decision or proposal

Feed normalized per-tick controls through device adapters; treat torque capability separately.

## Alternatives considered

Binding each device in vehicle code duplicates calibration and complicates safe failure.

## Consequences

Vehicle tests can drive the same controls without physical peripherals.

## Limitations

Raw wheel coverage and native adapter needs are unknown.

## Validation requirements

Run simultaneous axes, mapping, disconnection and export across target devices.

## Related documentation

[Hardware-independent input specification](../hardware/input-architecture.md)
