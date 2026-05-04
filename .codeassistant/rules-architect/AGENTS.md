# Project Architecture Rules (Non-Obvious Only)

- Realm Swift is a wrapper over the Objective‑C binding (`Realm`), which itself wraps the C++ `realm‑core` library.
- The `Realm` target is Objective‑C++ (.mm files) and includes a large set of manually listed source files in Package.swift.
- The `RealmSwift` target depends on `Realm` and is pure Swift; any new Swift feature must bridge through Objective‑C.
- The `RealmCore` dependency is a binary XCFramework; its version is pinned in `dependencies.list`. Do not change unless updating core.
- The build system uses a custom `build.sh` script that orchestrates xcodebuild, SwiftPM, and CocoaPods.
- XCFrameworks are built for multiple platforms (iOS, macOS, tvOS, watchOS, visionOS) and configurations (Debug, Release, Static).
- The `verify` command runs comprehensive validation across all platforms and configurations; use it before architectural changes.
- Swift concurrency (async/await) is supported via `RLMAsyncTask`; new async APIs must integrate with this layer.
- The `RLMSwiftSupport` module handles Swift‑to‑Objective‑C bridging; changes there affect both targets.
- The `include/` directory contains public C++ headers used by the Objective‑C++ layer; they are not part of the Swift API.
- The `Realm/Tests/` and `RealmSwift/Tests/` directories are separate; test changes must be mirrored if functionality spans both layers.
- The `examples/` directory contains sample projects for each platform; they are built as part of the `examples` command.
- The `contrib/` directory holds internal documentation about release processes, Xcode upgrades, and signing.