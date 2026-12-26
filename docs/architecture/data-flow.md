# Data flow

```mermaid
flowchart TD
  Hardware --> Adapter --> Calibration --> Controls[Tick controls]
  Controls --> Sim[Vehicle physics]
  Parts[Base definition plus installed parts] --> Resolver --> Sim
  Sim --> Display[Interpolated visuals and audio]
  Sim --> Mixer[Force mixer and safety gates] --> Wheel[Optional native wheel output]
  Sim --> Results[Race result]
  Results --> Progress[Career transaction]
  Progress --> Eligibility[Encounter eligibility]
  Progress --> Snapshot[Versioned save snapshot]
  Mods[Community packages] --> Validate[Validate and stage]
  Official[Official definitions] --> Validate
  Validate --> Registry[Immutable definitions]
  Registry --> Instances[Runtime instances]
  Instances --> Snapshot
  Snapshot --> Commit[Atomic local save]
```

A recorded input frame includes tick, normalized controls and button edges. Simulation publishes completed-step snapshots. A tune or install creates a new resolved configuration at a safe boundary. A race ID identifies a single reward transaction. Saves contain stable definition and instance IDs, never scene paths as identity. Published registries change only at a safe session boundary.
