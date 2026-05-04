# Project Debug Rules (Non-Obvious Only)

- Use `sh build.sh test-ios-static` etc. to run tests on specific platforms; `swift test` only works for macOS.
- Debug builds require `CONFIGURATION=Debug` environment variable; default is `Release`.
- The `RealmCore` binary is built separately; to use a local core build set `REALM_CORE_VERSION=current`.
- Xcode build logs are stored in `build/DerivedData`; use `xcodebuild -IDECustomDerivedDataLocation=build/DerivedData` for consistency.
- Interprocess tests (`InterprocessTests.m`) require special setup; they may fail in CI environments.
- Encryption tests require a valid encryption key; see `EncryptionTests.mm` for patterns.
- SwiftUI UI tests are separate and require a simulator; run via `sh build.sh test-ios-swiftui`.
- When debugging Objective‑C++ code, note that many symbols are C++ mangled; use `lldb` with appropriate breakpoints.
- The `verify` command can catch integration issues before committing; run it locally.
- WatchOS and tvOS builds require specific Xcode versions; check `REALM_XCODE_VERSION` variables.