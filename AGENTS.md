# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Build & Test Commands (Non-Obvious)
- Primary build tool is `build.sh`, not SwiftPM or Xcode directly. Use `sh build.sh <command>`.
- `sh build.sh test` runs all iOS and macOS framework tests, but there are many platform-specific variants (e.g., `test-ios-static`, `test-ios-dynamic`, `test-ios-swift`).
- SwiftPM tests only work for macOS via `sh build.sh test-swiftpm`. Do not rely on `swift test` for other platforms.
- The `verify` command runs comprehensive validation (docs, cocoapods, swiftpm, xcframework, swiftlint, spm-ios, watchos) in both Debug and Release.

## Code Style (Non-Obvious)
- SwiftLint is configured but many rules are disabled: `force_cast`, `force_try`, `line_length`, `file_length`, `function_body_length`, `type_body_length`, `trailing_comma`, `vertical_whitespace`, etc.
- Duplicate imports are allowed because of unusual submodule usage (see .swiftlint.yml comment).
- Identifier name length restrictions are disabled (`min_length: 0`).
- Objective‑C code follows a separate style guide (refer to the wiki).

## Architecture & Dependencies
- Realm Swift is a wrapper over the Objective‑C binding (`Realm`), which itself wraps the C++ `realm‑core` library.
- The `Realm` target is Objective‑C++ (.mm files) and includes a large set of manually listed source files in Package.swift.
- The `RealmSwift` target depends on `Realm` and is pure Swift.
- Building requires a specific version of `realm‑core` defined in `dependencies.list` and Package.swift.

## Testing Structure
- Objective‑C tests are in `Realm/Tests/` (`.m`/`.mm` files).
- Swift tests are in `RealmSwift/Tests/`.
- There are also SwiftUI UI tests (`test-ios-swiftui`).
- Tests are run via xcodebuild schemes, not via SwiftPM for iOS/tvOS/watchOS.

## Environment Variables
- `REALM_CORE_VERSION` can be set to `current` to use a local core build.
- `REALM_XCODE_VERSION`, `REALM_XCODE_OLDEST_VERSION`, `REALM_XCODE_LATEST_VERSION` control which Xcode version is used.
- `CONFIGURATION` defaults to `Release`; can be `Debug` or `Static`.
- `LINKAGE` can be `Static` for static frameworks.

## AI Assistant Rules
- Refer to `.rules` for project‑specific analysis guidelines (Swift 6+, modern iOS SDKs, comparison to official Realm).
- Generated documentation should be saved to `./output_docs/` with appropriate filenames.