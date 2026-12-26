# Physics test plan

1. Establish a flat dry fixture, grade, wet or low-grip surface, curb, slalom and constant-radius pad. Record effective grade, surface coefficients and collision geometry revision.
2. Set exact vehicle, fuel/load assumption, tune, assists, weather, start position, input trace and fixed tick configuration. Declare target ranges and why.
3. Run analytical tests for gear ratios and sign, static axle loads, steady aero and combined tire forces. Run the maneuver matrix in [vehicle validation](../physics/vehicle-validation.md) with repeat passes and consistent reset.
4. Compare per-tick normalized input and trace metrics at 30, 60 and uncapped render frames. Repeat at candidate physics tick frequencies, recording solver and substeps. Set tolerances from precision and design needs.
5. Include full stop, reverse, airborne, contact seam, split-grip braking and reset clears. Verify finite state and bounded forces. Record profiler overhead and dropped ticks.

Store comparable result summaries including baseline delta and whether a change is intended.
