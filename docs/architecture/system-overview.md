# Architecture overview

One desktop process owns local play, content and persistence. Godot is the proposed host for scene lifecycle, rigid bodies, rendering, audio and tools. Gameplay coordinators instantiate scoped services and pass explicit dependencies. Start with a test environment and a single vehicle. Add modules when features require them.

```mermaid
flowchart LR
  Shell[Session composition] --> Input[Input adapters]
  Shell --> Rules[Gameplay rules]
  Shell --> Sim[Vehicle simulation]
  Shell --> World[World and traffic]
  Rules --> Model[Definitions and domain state]
  World --> Model
  Sim --> Model
  Shell --> Storage[Local storage]
  Shell --> View[Presentation and audio]
```

See [boundaries](module-boundaries.md), [flows](data-flow.md), and [decisions](../decisions/README.md). There is no application runtime yet.
