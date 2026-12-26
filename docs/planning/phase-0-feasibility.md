# Phase 0 feasibility

The documentation, examples and repository layout define the work. The following experiments need separate execution approval under the current assignment.

1. Inventory the actual macOS build and setup. Establish the [hardware test matrix](../testing/hardware-test-plan.md); start with passive USB and raw input checks.
2. Evaluate Godot arm64 launch and export, compare documented renderer paths using a representative minimal fixture and capture [performance](../testing/performance-test-plan.md).
3. Compare VehicleBody3D and a custom rigid body in isolated experiments with shared acceptance evidence. Evaluate stability, tire force visibility and contact quality.
4. Evaluate native input only for missing channels. Investigate published output APIs and run active tests only with the [force safety gates](../hardware/force-feedback.md).
5. Record trace links and platform versions. Review proposed ADRs, confirm feasible paths, license strategy and Phase 1 scope. Record each inability to meet requirements with owner-approved disposition.

Exit with reproducible records for engine/export and initial timing, G29 input and distinct FFB outcome, physics candidate and remaining risk. Re-scope with the owner if a wheel, performance or feel gate remains unmet. Phase 0 excludes a playable scene, progression or public build.
