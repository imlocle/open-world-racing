# Debugging and telemetry

Use a bounded local trace with tick, monotonic time, fixture/build/settings metadata, normalized device input, engine and wheel speeds, contact/load/slip, forces, chassis velocity, and timing. Add separate sampled summaries for frame pacing, encountered rules and race settlement IDs. Attribute state changes to rule, tick and stable content ID. Make raw input diagnostics opt-in and redact local identifiers. Offer explicit export of local logs once implemented. Sample low-rate profiling separately from full-fidelity short physics capture and measure trace overhead.

Attach initial state, inputs, exact fixture and seed to regression reports. Put trace metadata beside physics results. Follow [physics validation](../physics/vehicle-validation.md).
