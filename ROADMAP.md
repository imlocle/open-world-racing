# Development roadmap

Phases advance on evidence. [Open questions](docs/planning/open-questions.md) track decisions and [public MVP](docs/planning/mvp.md) sets the first release scope.

```mermaid
flowchart LR
  A[0 Feasibility] --> B[1 Driving]
  B --> C[2 Simulation]
  C --> D[3 Garage]
  B --> E[4 District]
  C --> E
  D --> F[5 Racing and career]
  E --> F
  F --> G[6 Community alpha]
  G --> H[7 Expansion]
```

| Phase | Objective and scope | Dependencies | Technical deliverables | Acceptance and exit | Risks and non-goals |
| --- | --- | --- | --- | --- | --- |
| 0. Technical feasibility | Identify engine, wheel input/torque, rendering and simulation options | Repository foundation and access to target equipment | [Gate reports and ADR review](docs/planning/phase-0-feasibility.md) | Reproducible results and explicit owner decisions on failed gates | Motor safety, incomplete axes and performance. Excludes gameplay. |
| 1. Driving prototype | Make one original starter car satisfying on a compact course | Phase 0 disposition | [Driving milestone](docs/planning/phase-1-driving-prototype.md), wheel calibration and telemetry | Repeatable drive on target hardware, tolerable basics, reviewed wheel status | Low-speed handling and device latency. Excludes traffic and career. |
| 2. Vehicle simulation | Make mechanical differences measurable | Satisfying Phase 1 driving | Engine curves, gear ratios, drivetrain variants, tires, suspension, basic tuning and validation fixtures | Compare configurations, repeat handling scenarios and meet tick budget | Tuning and tire data gaps. Excludes advanced damage, wear and heat. |
| 3. Garage and customization | Persist distinct vehicles and install viable parts | Stable initial physical parameters and content IDs | Local saves, garage, parts resolver, tuning, simple cosmetic changes | Independent instances round-trip, incompatible parts rejected, save recovery tested | Broken configs and migrations. Excludes extensive catalogs and shops. |
| 4. Open-world prototype | Explore one readable district | Driving acceptance and usable vehicle physics | Road graph, traffic, garage anchor, lighting, basic load and route tools | Repeatable district trips and load tests on M2 | Thermal headroom, junction behavior. Excludes multiple cities and citywide streaming unless justified. |
| 5. Racing and career | Complete the first substantial loop | Garage and district | Opponents, events, spontaneous sprint, currency, reputation, introductory meets and local progress | First-time and loss-recovery playtests complete a viable offline loop | Repetition, duplicate rewards and AI difficulty. Excludes bespoke tournament systems. |
| 6. Community alpha | Enable external players and limited contributors | Public MVP quality, stable content contracts, approved licenses and contributor tooling | Validation tools, sample guidance, desktop build, optional packages where safe, feedback intake | Fresh contributor can add and validate data, offline install and save tested, feedback can be triaged | Package abuse and contributor workload. Excludes executable mods. |
| 7. Expansion | Extend the approved foundation | Community alpha evidence and maintainable tooling | Additional cities, vehicles, disciplines and culture, improved simulation, additional desktop feasibility | Independent package/load and regression results for each expansion | Scope and compatibility. Multiplayer and official consoles are separate feasibility decisions. |

Phases 0 feasibility checks are open. The repository foundation establishes their scope and expected evidence.
