# World streaming

Load the first district as one authored scene with explicit spawn and sector metadata. Measure memory, frame pacing and I/O before streaming. If needed, partition by road-connected sectors and keep a resident coarse road graph, package index, spawn ledger and career state.

Preload route-adjacent sectors from a lookahead informed by speed and junctions. Use hysteresis so border crossings do not thrash. Stage assets and then attach collision/visuals within a measured main-thread budget. A race pins relevant sectors through completion. Preserve stable sector and road IDs across loads. Test boundary seams, failed loads, revisits and high-speed traversal. Separate city packages use a safe hub transition. See [open world design](../design/open-world.md).
