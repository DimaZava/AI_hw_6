# Project Documentation Rules (Non-Obvious Only)

- The `Realm` directory contains Objective‑C++ bindings, not the Swift API (which is in `RealmSwift`).
- The `include/` folder holds public C++ headers for internal use; they are not meant for direct consumption.
- Swift API documentation is generated from source comments; see `docs/` for output.
- The `.rules` file provides AI‑specific analysis guidelines (Swift 6+, modern iOS SDKs, comparison to official Realm).
- Generated documentation should be saved to `./output_docs/` with descriptive filenames (e.g., `schema_analysis.md`).
- The `contrib/` directory contains internal development notes (e.g., `ReleaseProcess.md`, `UpgradingXcode.md`).
- The `dependencies.list` file pins the exact version of `realm‑core`; do not edit manually unless updating core.
- The `verify` command validates documentation generation; run it before submitting doc changes.
- SwiftUI examples are in `examples/ios/swift/SwiftUI/`; they are separate from the core framework.
- The `plugin/` directory contains LLDB Python scripts for debugging Realm objects.