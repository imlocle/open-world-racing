# open-world-racing

An offline, single-player street racing game in planning. Build a modest used car, learn a fictional desert city's roads, meet other drivers, and earn new opportunities through racing and exploration. Driving feel, wheel support, and meaningful mechanical changes lead development.

The repository contains the Phase 0 design, feasibility plans, and illustrative content specifications. There is no playable build. The initial target is an Apple Silicon MacBook Air M2 with 16 GB unified memory, using a Logitech G29, DualSense, or keyboard. Engine selection and device support are pending. The project intends to become open source. [License selection](docs/community/licensing-and-assets.md) is pending.

## Start here

1. [Game design](docs/design/game-design-document.md)
2. [Phase 0 gates](docs/planning/phase-0-feasibility.md) and [G29 feasibility](docs/research/g29-feasibility.md)
3. [Architecture](docs/architecture/system-overview.md) and [decision records](docs/decisions/README.md)
4. [Roadmap](ROADMAP.md) and [public MVP](docs/planning/mvp.md)
5. [Documentation index](docs/README.md) and [contribution guide](CONTRIBUTING.md)

## Repository layout

| Path | Role |
| --- | --- |
| [docs/](docs/README.md) | Design, engineering, research, tests, planning, and decisions |
| [game/](game/) | Reserved Godot project root if approved. Source, scenes, resources, official content, runtime assets, addons, and engine tests have separate directories. |
| [native/](native/) | Optional native extension source |
| [source_assets/](source_assets/) | Editable originals, outside Godot import scope |
| [schemas/](schemas/) and [examples/](examples/README.md) | Content contracts and illustrative packages, outside runtime discovery |
| [tools/](tools/) and [tests/](tests/) | Development tooling and engine-independent checks |
| [.github/](.github/) | Review and reporting templates |

Add source subsystems as their first code lands. Keep game content definitions under `game/content/`, loading logic under `game/src/content/`, and shipped art under `game/assets/`.

## Immediate priorities

Work through the Phase 0 acceptance gates for engine and rendering, independent G29 inputs and safe steering torque, and a baseline vehicle physics comparison. The proposed toolchain is Godot 4.8 with GDScript and optional C++ GDExtension, Blender and glTF/GLB, Git and GitHub, local saves, and JSON or trusted Godot Resources for structured data. Build and hardware results are pending.
