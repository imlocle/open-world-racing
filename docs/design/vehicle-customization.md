# Vehicle customization

| Slot group | Candidate parts and adjustments |
| --- | --- |
| Engine | Intake, exhaust, headers, camshafts, pistons, connecting rods, heads, ECU, fuel system, turbo, supercharger, intercooler, swap |
| Drivetrain | Clutch, flywheel, ratios, gearbox, final drive, differential |
| Handling | Tires, wheels, springs, dampers, coilovers, anti-roll bars, alignment, chassis reinforcement |
| Braking | Pads, rotors, calipers, bias |
| Mass and aero | Weight reduction, body materials, spoilers, splitters, diffusers, packages |
| Visual | Paint, wheels, body kits, bumpers, skirts, hoods, spoilers, lighting, tint, decals, plates, interior, steering wheels, seats, gauges, ride height |

A part defines a stable ID/version, name, manufacturer, category, integer price, compatibility, installation prerequisites, physical properties and effects, asset IDs, dependencies, conflicts and allowed tune ranges. Shared physical and visual parts use one install record. Ride-height changes update travel and geometry as well as presentation.

Resolve the factory baseline and slot replacements, then apply declared adjustments once in a stable order. Assign each exclusive parameter one owner, and document the operation and units for additive or multiplicative effects. Validate the whole candidate graph for cycles, missing dependencies, fitment, duplicate slot occupancy, conflicting effects, and bounds. Rebuild from base after removals. Preview gains, losses and cost. Commit the inventory, cash and configuration together. Optional performance ratings summarize eligibility. Start with tires, gearing and an intake or equivalent change that each alters a measurable property.
