# Engine and drivetrain

## Engine

Author displacement in m³, full-load torque knots as RPM and N·m, idle and limiter thresholds, inertia in kg·m², throttle time constant and engine-braking curve. Displacement is descriptive and can constrain compatible parts. Interpolate torque between knots and bound extrapolation. Use power P = Tω in W, kW = P/1000, and mechanical hp ≈ P/745.7. Horsepower is a derived curve. In a simple free-engine step, J dω/dt = T_combustion − T_losses − T_clutch. Include an idle controller, smoothed pedal input, overrun losses and limiter hysteresis. Treat launch/stall and automatic idle assistance as explicit behavior.

Start naturally aspirated. For forced induction later, distinguish gauge pressure from absolute intake pressure. Turbo boost can approach a bounded RPM/load target with a first-order lag. A supercharger can use a speed-dependent target and crankshaft parasitic loss. Fit torque versus boost with authored data and avoid counting boost again if provided torque curves already include it. Modifications can change curves, inertia, response or usable speed range.

## Torque path and gear selection

For a locked clutch, ideal gearbox output speed follows ω_wheel ≈ ω_engine/(g × f), where g is signed gear ratio and f positive final drive. Under forward motoring, axle torque ≈ T_clutch × g × f × η for efficiency η between zero and one. Handle reverse sign, neutral torque zero, and backdrive loss deliberately so the model cannot create power. During slip, limit clutch torque by engagement and capacity and oppose speed mismatch. Staged shifts reduce torque, disengage, select, and re-engage. Automatic shift logic uses throttle/speed thresholds and hysteresis. Sequential paddles and H-pattern commands share guards against over-rev and impossible transitions.

FWD and RWD route power to one axle. An open differential equalizes torque across its output while allowing different wheel speeds. Grip at a low-traction wheel limits useful transferable propulsion. Start with a limited-slip model that adds bounded coupling opposing wheel-speed difference, then test with split-grip and wheel lift. AWD adds an explicit front/rear split and later center coupling. Wheel inertia and tire forces close the loop. Log input torque, delivered wheel torque, brake torque, losses and engine/wheel speeds. Verify gear sign, neutral/reverse, shift recovery and power balance.
