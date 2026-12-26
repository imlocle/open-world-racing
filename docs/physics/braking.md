# Braking

A hydraulic approximation maps pedal pressure fraction to axle brake torque capacity. If pressure p and geometry are available, clamp force is approximately p × effective clamp area, and T = μ_pad × clamp force × effective radius. Define clamp force across both friction surfaces consistently. Split requested service brake torque across axles using a bounded front bias, then across each axle's wheels.

Brake torque resists signed rotation. Bound stopping impulse near zero and allow static holding without direction oscillation. Lock occurs when available road force cannot sustain rolling under demanded brake torque. ABS modulates commanded torque using filtered slip, hysteresis and minimum operating speed. The handbrake is a separate rear-axle request. Defer fade and temperature until modeled inputs and tests exist. Validate straight stops, split grip, handbrake release, parking on grades and full pedal at low speed.
