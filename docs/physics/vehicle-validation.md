# Vehicle validation

Use a baseline fixture with authored mass, gearing, torque, tires and aero. Start with analytical anchors for gears, turning radius and resistance. Label authored target ranges as design targets. Use measured comparison data with recorded conditions and rights when claiming physical correspondence. Compare driver feel using repeatable prompts and at least keyboard/controller and wheel when available.

| Maneuver | Observable evidence |
| --- | --- |
| Standing acceleration and top speed | Time-to-speed, gear changes, wheel slip, power balance, limiter or drag equilibrium |
| Threshold braking | Fixed entry speed and stop distance, bias, per-wheel lock or ABS, split-friction yaw |
| Steady gears | Axle torque and wheel speed against ratios and efficiency |
| Low speed turning | Minimum radius versus simple wheelbase/steer geometry, reverse, parking and stop behavior |
| Skidpad | Radius, steer demand vs lateral acceleration, saturation and load sensitivity |
| Slalom and straight stability | Response delay, yaw oscillation, tracking on smooth and uneven roads |
| Load transfer | Per-axle/side load sum and changes under acceleration, braking and cornering |
| Combined slip and drift | Force envelope, steer/throttle response, transition and repeatable recovery |
| Render-rate variation | Speed, path and event timing tolerance at identical tick/input trace |

Define tolerances per fixture before comparison. Keep versions, tests and baselines with [the physics test plan](../testing/physics-test-plan.md).
