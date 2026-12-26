# Agent guide

## Purpose and status

Build an original offline street racing game around believable, enjoyable driving, wheel support, and mechanical customization. Exploration, organic challenges, reputation, and automotive culture follow a satisfying starter-car experience. This is Phase 0. The tree contains specifications and examples. ROADMAP and design docs describe intent. Inspect source and tests for implemented behavior. Record verified results with environment and evidence.

## Read before changes

1. [README](README.md) and [documentation index](docs/README.md) for layout and ownership.
2. [Roadmap](ROADMAP.md), [Phase 0](docs/planning/phase-0-feasibility.md), and [ADRs](docs/decisions/README.md) for scope and decision status.
3. Read the applicable architecture, design or research document and its validation plan. Inspect affected source, configs, manifests, tests, and live Git status. Preserve unrelated work.

## Scope and architecture

- Use a modular local application with a composition root, explicit dependencies, and Godot-native patterns where appropriate. Follow [boundaries](docs/architecture/module-boundaries.md). Keep simulation independent of UI, platform adapters, and career.
- macOS Apple Silicon is the initial target. Godot 4, GDScript, optional C++ GDExtension, Blender and glTF are proposals. Add dependencies only with a demonstrated need, version pin, license review, and build impact assessment.
- Keep game code in `game/src`, trusted content in `game/content`, runtime visuals/audio in `game/assets`, editable sources in `source_assets`, and optional extension sources in `native`. Use `game/tests` for engine-dependent tests and `tests` for engine-independent checks. Reserve `schemas` and `examples` for specs and fixtures.
- Keep changes small, testable and in scope. Explain architectural changes in ADRs. Preserve compatibility where practical and document migrations and breaking changes. Update the authoritative documentation when behavior changes.

## Engineering and validation

- Use typed GDScript with snake_case files and members and PascalCase classes. Use namespaced content IDs and unit suffixes in serialized physical values. Follow [coding standards](docs/engineering/coding-standards.md).
- Use SI internally and the documented axes and signs. Keep physics on a fixed tick independent of render rate. Explain numerical cutoffs, solver assumptions and balance changes. Validate against versioned reproducible fixtures. Keep unrelated refactors free of balance changes.
- Profile representative scenes on the M2. Capture resolution, renderer, thermals, frame times and memory. See [performance](docs/engineering/performance.md).
- Separate input from steering torque. Require real hardware evidence for G29 support. Keep effects off until safety gates pass. Treat disconnect, focus loss and stale commands as shutdown conditions.
- Validate external data, bound resources and confine file paths. Keep credentials, private logs, confidential SDK files and proprietary data out of Git.
- Track original and AI-assisted asset provenance, author, tool, generation date, usage terms, licenses and attribution. Exclude copyrighted game assets, unlicensed branded vehicles and protected commercial music. Ask the maintainer to review unclear rights before accepting material.

## Git and definition of done

Inspect status, preserve user changes, and obtain authorization before committing, pushing, deploying or destructive operations. Check relevant links, schemas, tests and final diff. Report commands actually run, results, and unexecuted checks. Mark roadmap items complete only with evidence. Distinguish planned, experimental, implemented and verified work. Keep reproducible failures and hardware test metadata free of personal identifiers.
