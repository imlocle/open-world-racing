# Development environment

Record the macOS build, hardware, architecture, OS deployment target, current renderer and exact engine/asset tool revisions in each feasibility report. Start with Godot 4.8 standard arm64 for evaluation, matching export templates and Git. Evaluate Blender and glTF/GLB for editable to runtime asset transfer. Use GDScript for the first probes if Godot passes. Add Xcode or Command Line Tools, a build tool and matching godot-cpp only for an approved native spike. Pin after tests. See [engine evaluation](../research/engine-evaluation.md).

When the game exists, open `game/` as the Godot project, keeping editable originals, docs and tooling outside the import boundary. This checkout currently needs a Markdown viewer and optional local schema tools. See [development gates](../planning/phase-0-feasibility.md).
