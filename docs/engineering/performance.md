# Performance targets

Proposed on M2 MacBook Air with 16 GB unified memory at 1920×1080. Aim for 60 FPS (16.7 ms/frame) with a 30 FPS profile (33.3 ms/frame) if the preferred profile misses. Keep the physics tick independent and check sustained tick delivery. Track median, p95 and p99 frame time, stalls, physics CPU, working set, unified memory pressure, asset I/O and thermal state. Exact subsystem and memory caps are to be set from the first export traces.

Compare renderer profiles with consistent cameras, content, lights and resolution. Run cold and warm passes for shader compilation and asset loads. Compare built-in and external screens and extend runs to see thermal drift. Establish measured limits on visibility and draw distance, traffic fleet size/LOD, shadow lights, texture resolution, model detail, and sector streaming work. Trade down far detail before changing road or cockpit readability. See [test plan](../testing/performance-test-plan.md).
