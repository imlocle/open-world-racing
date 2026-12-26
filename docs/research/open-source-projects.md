# Upstream project research

Reviewed 2026-12-26. These are architectural references. Recheck the exact revision and shipped dependencies or assets if incorporation is proposed.

| Project and reviewed scope | Upstream license evidence | Architectural lesson |
| --- | --- | --- |
| Godot 4.x | High. MIT engine; bundled third-party notices also matter. [Godot licensing](https://godotengine.org/license/) | Reuse engine scene tooling and a narrow extension boundary. |
| Speed Dreams 2.0 | High for cited release. Upstream identifies GPLv2-or-later in its release notes. Treat asset rights independently. [Upstream release](https://www.speed-dreams.org/release-20-en.html) | Separate race configuration, simulation and bot behavior. |
| TORCS current upstream website | High for published breakdown. GPLv2 distribution with per-file later-version grants and separate artwork terms. [Upstream provenance](https://torcs.sourceforge.net/licenses/) | Treat bot commands as a defined interface and batch repeatable scenarios. |
| Rigs of Rods source repository | High for upstream GPLv3-or-later statement. [Repository](https://github.com/RigsOfRods/rigs-of-rods) | Configured vehicles can support specialist communities. Soft-body damage would expand the initial solver budget. |
| VDrift source repository | High for upstream GPL v3 statement. [Repository](https://github.com/VDrift/vdrift) | Keep tire behavior and driver aids independently tunable. |
| Project Chrono current source | High for BSD-3-Clause. [Upstream license](https://projectchrono.org/license-chrono.txt), [repository](https://github.com/projectchrono/chrono) | Rich vehicle models and test rigs can guide offline reference scenarios. A co-simulation path would need contact and performance work. |
| Jolt Physics current source | High for MIT statement. [Repository](https://github.com/jrouwe/JoltPhysics) | Evaluate rigid-body and vehicle constraint concepts. Godot's integrated solver is distinct from using upstream vehicle APIs directly. |

Use concepts and public docs for evaluation. This repository incorporates no third-party implementation.
