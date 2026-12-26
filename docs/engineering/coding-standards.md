# Coding standards

Use typed GDScript inputs, outputs and domain representations. Use snake_case for files, members and signals, PascalCase for types and uppercase constants. Native code follows its selected formatter and explicit ownership. Prefer scoped nodes for lifecycle, pure calculations for vehicle math, and explicit use-case methods for gameplay mutations. Handle failure with structured context and recovery where possible.

Use stable namespaced content IDs and suffix serialized physical fields with units. Store engine/physics assumptions alongside named tuning constants. Keep scene resource references inside presentation unless a game-facing definition requires an asset ID. Use [physics conventions](../physics/vehicle-simulation.md) and [tests](../testing/testing-strategy.md). Record compatibility changes in the changelog and migrations where needed.
