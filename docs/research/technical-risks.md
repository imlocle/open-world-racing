# Technical risks

| Risk | Evidence or mitigation | Gate |
| --- | --- | --- |
| G29 missing axes, clutch or shifter | Compare Godot, Apple framework and native HID by simultaneous controls and connection state | Phase 0 |
| Unsafe or unavailable steering output | Identify supported API and prove bounded fail-safe behavior before arming | Phase 0 decision, before shipping |
| Weak or unstable handling | Compare engine baseline against custom contact through independently repeatable tests | Phases 0–2 |
| M2 thermal slowdown or loading spikes | Capture extended frame-time and memory traces at 1080p | Phases 0, 1 and 4 |
| Unstable content IDs or broken saves | Version migrations, fixture compatibility and missing-package recovery early | Phase 3 onward |
| Malformed community assets | Data-only boundary, bounded processing and rejection tests | Before optional package support |
| Rights and distribution conflicts | Record exact dependency and per-asset rights, approve licenses before releases | Before external intake or builds |
| Too many vehicles or districts | Gate expansion on driving quality, reuse one authored district and routes | Public MVP |
