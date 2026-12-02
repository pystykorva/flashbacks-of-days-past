# Flashbacks of Days Past

An iPhone diary for the brief flashbacks of past years, childhood, school and so on that one gets every now and then. The user writes a memory down and the app tries to infer roughly when it happened, based on what it knows about the user and their other memories. Built as a native iOS app with Swift and SwiftUI.

The primary home of development is GitLab (https://gitlab.com/pystykorvadev/flashbacks-of-days-past). GitHub is only a mirror; issues and merge requests belong on GitLab.

## For AI agents

### Stack

- Swift 5.9, SwiftUI, iOS 16+ (macOS 13+ for the package so tests run on a Mac)
- Swift Package Manager for the library, [XcodeGen](https://github.com/yonaskolb/XcodeGen) for the Xcode app project
- No third-party runtime dependencies

### Layout

- `Sources/Flashbacks` - app code (library target `Flashbacks`, SwiftUI views and logic). Put new features here.
- `Tests/FlashbacksTests` - unit tests (XCTest)
- `App` - thin iOS app entry point (`@main`); keep it minimal
- `Package.swift` - package definition
- `project.yml` - XcodeGen spec; the generated `*.xcodeproj` is git-ignored, never commit it

### Commands

    swift build                 # build the library
    swift test                  # run unit tests (must pass before committing)
    brew install xcodegen
    xcodegen generate           # generate FlashbacksApp.xcodeproj

### Workflow

- Work happens on GitLab: issues, branches named `ai/issue-<n>-<id>`, merge requests into `main`. Use the `glab` CLI. Never push to `main` directly.
- Mention the issue number (e.g. `#5`) in commit messages.
- Add or update unit tests for logic changes; keep UI-free logic in `Sources/Flashbacks` so it is testable with `swift test`.
- Do not commit build output (`.build/`, `.swiftpm/`, `xcuserdata/`).

### Known state

- The app is a skeleton; features are not implemented yet.
- The previous React Native / Expo code was removed. `.gitlab-ci.yml` still contains the old Node-based job and is outdated; do not rely on it.
