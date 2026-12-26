# Testing strategy

Phase 0 documentation checks cover links, syntax, schema fixtures and repository hygiene. Subsequent tests should include small engine-independent calculations and domain transactions, Godot headless wiring and persistence, deterministic-or-tolerance test scenarios, hardware checks, and packaged offline smoke testing. Use fixture IDs, build hash, configuration, seed and input traces. Store short reproducible artifacts with rights and privacy reviewed.

| Area | Plan |
| --- | --- |
| Wheel and controllers | [Hardware tests](hardware-test-plan.md) |
| Handling and math | [Physics tests](physics-test-plan.md) |
| Frame pacing and budgets | [Performance tests](performance-test-plan.md) |
| Packages and saves | [Content tests](content-test-plan.md) |

A test plan remains unexecuted until evidence is captured. Document skipped checks and when each is required.
