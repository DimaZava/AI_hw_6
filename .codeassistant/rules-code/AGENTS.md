# Project Coding Rules (Non-Obvious Only)

- Always use `build.sh` for building and testing, not direct Xcode or SwiftPM commands.
- The `Realm` target source files are manually listed in Package.swift; adding new .mm files requires updating the list.
- Swift code in `RealmSwift` must bridge through Objective‑C via `RLMSwiftSupport`; avoid direct C++ calls.
- Duplicate imports of `Realm` and `Realm.Private` are intentional due to submodule usage; do not "fix" them.
- Many SwiftLint rules are disabled (force_cast, force_try, etc.) because the codebase uses unsafe patterns for performance; follow existing patterns.
- Objective‑C++ files (.mm) must include appropriate headers from `include/` and follow the naming convention `RLM*`.
- When adding new properties to Realm objects, ensure they are added to both Objective‑C and Swift property mapping (see `RLMProperty.mm` and `Property.swift`).
- The `RealmCore` dependency is a binary XCFramework; its version is pinned in `dependencies.list`. Do not change unless updating core.
- The `verify` command should be run before submitting changes to ensure all validation passes.
- Generated documentation goes in `./output_docs/` with descriptive filenames (e.g., `schema_analysis.md`).