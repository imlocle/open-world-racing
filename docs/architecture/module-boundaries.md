# Module boundaries

| Owner | Inputs | Outputs |
| --- | --- | --- |
| Platform and input | OS controls and profiles | Device capabilities and normalized input frames |
| Vehicle simulation | Vehicle parameters, controls, surface contact and step size | Chassis motion and per-wheel state |
| World and traffic | Authored road graph, sector budgets, interests | Loaded scene, collision geometry and nearby agents |
| Gameplay | Validated definitions, domain commands and world observations | Results, rewards, relationships and requests |
| Content | Local files, validators, package dependencies | Immutable registries and diagnostics |
| Persistence | Versioned state snapshots | Validated load candidates and durable revisions |
| Presentation and audio | Interpolated snapshots and events | Camera, visuals, menus and sound |
| Diagnostics | Bounded structured samples | Local traces and test evidence |

The session scene coordinates dependencies. Simulation may use Godot vectors and rigid-body facilities. Its physical parameter calculations can stay independent of nodes. Content and persistence map disk representations into domain state. Presentation issues explicit commands through use-case boundaries. Avoid a global event bus. Use scoped signals for local presentation notifications and direct calls for ordered state changes. A platform adapter implements optional wheel output behind a capability contract.
