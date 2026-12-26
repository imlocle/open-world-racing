# Performance test plan

Use a fixed Godot build, OS, resolution, renderer, device mode and telemetry settings. Run one empty/test course scene for Phase 0, then an equivalent heavy case for later phases with night lighting, traffic, reversal at a sector boundary and a high-speed route. Record rendering scale, refresh rate, ambient condition, battery/power state and thermal pressure. Compare built-in and 1080p external TV, cold and warm passes, baseline and lower quality. Use an exported release configuration for budget claims.

Capture frame time percentiles, stalls, physics ticks, CPU/GPU times, memory pressure, asset IO and input responsiveness. Run a proposed 30-minute steady workload and compare early/late segments. Change one budget lever at a time. Set acceptance thresholds and retain comparable traces with [performance targets](../engineering/performance.md).
