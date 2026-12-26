# Input architecture

Use device adapters for wheel, DualSense and keyboard. Discover on start and hot-plug. Identify model and capability signature, and disambiguate instances locally when possible. Avoid using volatile enumeration indexes as profile keys. Map raw elements to one active driving source and separately bind menu actions. Reassign on explicit user choice. Capture steering, independent throttle/brake/clutch, up/down paddles, H-pattern gear and neutral, wheel buttons and reset. Report unsupported channels without inventing values.

| Calibration | Policy |
| --- | --- |
| Steering | Measure left, neutral and right independently. Apply inversion, centered dead zone and bounded sensitivity. Normalize to [-1, 1]. Map through physical wheel lock and a documented steering ratio to road-wheel angle. |
| Pedals | Measure released and pressed endpoints individually, then apply dead zones and a bounded response curve. Normalize to [0, 1]. Check throttle and brake concurrently. |
| Buttons and shifter | Capture edge and held state. Validate neutral and per-gear gates. Ignore contradictory gear requests and offer paddle/automatic alternatives. |
| Profiles | Persist calibration, device signature, mapping and version. Allow reset or copy. Prompt if the capability signature changes. |

Sample one normalized frame per fixed tick, including age and edges. Ramp keyboard commands while preserving brake responsiveness. On disconnect or focus change clear stale controls and pause safely. Reconnection requires fresh samples and explicit reactivation. A diagnostic view later shows raw, normalized and calibrated values, timing, dropouts and capability source. Keep [force feedback](force-feedback.md) independent of input.
