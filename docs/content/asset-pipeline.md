# Asset pipeline

Proposed workflow: record author and rights at intake, maintain editable Blender originals in `source_assets/`, export compatible glTF 2.0/GLB into `game/assets/`, and inspect import settings, scale, pivots, normals, collision hulls, materials, LOD and texture memory in the intended engine. Keep source-license and provenance alongside an inventory. Assign stable asset IDs independently of file paths. Establish texture, LOD and collision budgets through measured examples. Preserve stable Godot UID and import-setting sidecars while ignoring generated caches.

Blender documents GLB packing mesh and image data in one binary. Test material and coordinate conversion and keep the Blender revision/export preset alongside source. Documentation accessed 2026-12-26, high confidence for format support; engine import parity is unverified. [Blender manual](https://docs.blender.org/manual/en/latest/addons/import_export/scene_gltf2.html)
