# Tire model

For each grounded wheel resolve contact patch relative velocities u (forward) and v (right), normal load Fz, radius r and angular speed ω. A bounded longitudinal slip ratio is κ = (rω − u)/max(|u|, |rω|, ε). Define slip angle α = atan2(v, max(|u|, ε)) and make lateral force oppose v. Use a low-speed regime with a smooth transition and a bounded holding/stopping response. ε in m/s is a tunable numerical threshold. Test reversing and launch around zero.

Use authored pure-slip curves Fₓ(κ, Fz) and Fᵧ(α, Fz) with a peak and progressive falloff. Enforce combined grip by scaling to a friction ellipse, (Fₓ/Fₓmax)² + (Fᵧ/Fᵧmax)² ≤ 1. Zero grip or zero load yields zero tangential force. Couple spin using J_w dω/dt = T_drive − T_brake_signed − rFₓ. Guard brake lock around zero. A simple load-sensitive capacity uses μ(Fz) × Fz with a bounded coefficient declining with load. Friction depends on surface and compound. Use widths and pressure only through supported calibrated effects such as stiffness or operating grip bounds. Defer temperature and wear.

| Candidate | Use | Evidence needed |
| --- | --- | --- |
| Authored friction curves | Efficient first pass and accessible tuning | Repeatable handling and combined-slip transitions |
| Brush model | Coupled deformation and saturation | Benefits under braking/turning with manageable tuning |
| Empirical fit such as Magic Formula | Rich calibrated behavior | Rights to and coverage of suitable tire measurements |

Log slip, normal load, contact state and requested versus limited forces. Compare steady cornering, threshold braking, low-speed handling and breakaway.
