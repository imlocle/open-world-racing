# Game loop and update ordering

1. Poll devices or consume buffered events, folding calibration and source selection into the next simulation input.
2. On the fixed tick, sample active controls and contact, tick AI and forces, then capture completed state. Hold or interpolate commands consistently across substeps.
3. Advance race rules on simulation time. Queue discrete gameplay transactions at safe boundaries. Accumulate encounter evaluation on its own lower cadence.
4. Interpolate chassis visuals between completed snapshots and render UI/audio. Wheel output consumes fresh snapshots and independently applies safety gates.
5. Schedule package I/O or save writes off the tick when profiling warrants it. Hand immutable data to workers and publish completion on the main thread.

Pause freezes game time and disarms force output. Recovery and scene changes clear stale input edges and interpolation history. See [simulation timing](../physics/vehicle-simulation.md) and [save commit](save-system.md).
