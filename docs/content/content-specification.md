# Content specification

Proposed v1 uses declarative JSON at the external boundary. Trusted editor resources may back official assets or typed runtime definitions. IDs use `namespace:kind/local-id` with lowercase ASCII letters, digits and hyphens. Publish immutable content IDs and additive fields or migrations. Set schema version independently from definition version and package version. Use SemVer-style versions for content; the examples use numeric X.Y.Z with an inclusive minimum and exclusive maximum for compatibility. Avoid package name reuse across owners.

A package manifest describes identity, author, provenance, license and attribution, compatible game revisions, required and optional package dependencies, package-relative owned assets and definition entries. Asset IDs resolve through the owning package or a declared dependency. Package ranges resolve to one version per ID in the first design. Official and optional packages share structural and semantic checks.

| Contract | Example |
| --- | --- |
| [Vehicle](../../schemas/vehicle.schema.json) | [Veyr Nilo starter car](../../examples/vehicle/veyr-nilo.json) |
| [Part](../../schemas/part.schema.json) | [Serein intake](../../examples/part/serein-intake.json) |
| [Event](../../schemas/event.schema.json) | [Yard sprint](../../examples/event/yard-sprint.json) |
| [City manifest](../../schemas/city.schema.json) | [Luma Basin](../../examples/city/luma-basin.json) |

Examples are illustrative individual records, outside runtime discovery. Their symbolic asset IDs and route IDs declare future artifacts. Draft 7 JSON Schemas cover shape and local bounds. Cross-package resolution, graph cycles, geometric relationships, rights and cost budgets need [semantic validation](content-validation.md).
