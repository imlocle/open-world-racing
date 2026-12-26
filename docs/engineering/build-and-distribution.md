# Build and distribution

Once an engine is selected, pin editor and export templates, document a reproducible command, and test the bundle on a clean macOS target with offline first run. Verify architecture slices, native library loading, signing/notarization as needed, display setup, persistence and input. Future desktop targets should have independent export verification. Defer console feasibility to a separate review.

CI sequence: documentation links and schema examples once tools are agreed; semantic content validation when rules exist; engine-independent tests and headless Godot tests once a project exists; native build jobs for approved targets if a native extension exists; export smoke tests and manual physical device verification before release. Build checks must report engine/render/device limits. Keep credentials in scoped release tooling and never check them in.
