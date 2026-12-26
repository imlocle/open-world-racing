# Vehicle simulation

Target configurable simcade handling: readable grip loss, meaningful weight transfer and component differences. Use one rigid chassis per nearby simulated vehicle and per-wheel contact, rotational state, suspension and tire forces. Apply wheel forces at contact locations to produce chassis moments. Keep visual wheels, cockpit and effects driven by snapshots. Assist settings explicitly control ABS, traction assistance, automatic shifting and steering filtering.

## Conventions

Right-handed vehicle frame: +X right, +Y up, -Z forward. Resolve velocity in a wheel frame with local scalar forward and right components. Record angular vectors with the right-hand rule. Define scalar steer positive to the right, independent of the sign of Godot yaw. Wheel speed is positive for forward rolling. Forces are N, torques N·m, distances m, time s, angles rad, mass kg, pressure Pa and internal angular speed rad/s. Convert RPM with ω = RPM × 2π/60 and km/h with v = speed/3.6 at boundaries. Document display horsepower standard in engine data.

## Timing and collision

Start with a proposed 60 Hz physics tick and interpolated rendering. Compare 120 Hz and bounded tire/drivetrain substeps only when traces expose instability or excessive input delay. Hold the input sample over the tick. Substeps inside one engine tick do not advance the engine collision solver; avoid treating repeated contact queries against an unchanged chassis as solver substeps. Average substep forces or integrate impulses consistently and apply once. Keep rendering at 30/60/uncapped for cross-rate checks. Log clamps and missed ticks. Establish tolerance-based reproducibility for each engine/platform build.

Separate chassis collision layers from wheel queries and exclude the owning body. Use authored collision geometry, tagged surfaces, contact normals and relative point speed for moving ground. Reject wall contacts outside a permitted normal cone. Consider continuous collision detection for fast chassis impacts and use curb, seam, landing and thin-collider tests. Skip tire force when airborne. Avoid double-applying friction or weight-transfer forces.

See [alternatives](../research/vehicle-physics-evaluation.md) and [validation](vehicle-validation.md).
