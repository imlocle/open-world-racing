# Vehicle physics evaluation

| Path | Strength | Cost or failure mode | Decision |
| --- | --- | --- | --- |
| Godot VehicleBody3D | Short raycast baseline | Limited fit for independently authored tire, drivetrain and telemetry requirements | Experimental comparison |
| Custom rigid body with raycasts | Direct control of contact forces, wheel state and tuning | Single-point sampling can miss or snag on curbs and seams | Proposed first candidate |
| Custom rigid body with shape casts | Wider contact sampling around edges | More query cost, ambiguous multiple contacts and filtering needs | Compare if ray results warrant |
| Native C++ core | Faster targeted math or supported native integration | ABI, builds, debugging and distribution cost | Defer until measured |
| External vehicle library | Mature options for constraints and tires | Solver ownership, mapping, build and license scope | Research alternatives |

Keep the chassis engine-owned initially and run the same brake, skidpad, curb and low-speed tests on both candidates. Record timestep, CPU cost and force observability. Use measured instability, missing behavior, or CPU budget failure to decide. A second physics world adds integration complexity around mutual collisions. See [published engine limits](engine-evaluation.md), [external projects](open-source-projects.md) and [validation](../physics/vehicle-validation.md).
