# SnapshotTestKit

An owned, test-only visual regression Swift package for iOS 16+ ecosystems (**ShowBook**, **MyTV**, and **Motivation Daily**). Renders SwiftUI views in a scene-hosted window, normalizes captures to deterministic RGBA pixels, and compares against reviewed PNG baselines with zero third-party snapshot dependencies.

![Platform](https://img.shields.io/badge/Platform-iOS%2016.0%2B%20%7C%20macOS%2014.0%2B-blue)
![Swift](https://img.shields.io/badge/Swift-6.0%2B-orange)
![Toolchain](https://img.shields.io/badge/Xcode-27.1-purple)
![CI](https://img.shields.io/badge/CI-Passing-brightgreen)
![SwiftLint](https://img.shields.io/badge/SwiftLint-0.65.1%20Strict-green)
![Version](https://img.shields.io/badge/Release-v1.1.0-blueviolet)
![Test Target Only](https://img.shields.io/badge/Link%20Policy-Test%20Target%20Only-success)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 1. Executive Summary & Purpose

`SnapshotTestKit` eliminates external snapshot-framework churn while enforcing strict visual parity across Light, Dark, and Accessibility Dynamic Type variants on CI and local simulators.

### Key Engineering Objectives
- **Zero Third-Party Snapshot Engine**: Self-contained RGBA pixel normalization and diffing in pure Swift + `CoreGraphics` / `UIKit`.
- **Strict Test-Target-Only Isolation**: Enforced by `verify-snapshot-boundary.py` in every host app so `SnapshotTestKit` is never linked into Debug or Release application binaries.
- **Deterministic Recording Guardrails**: Missing baselines fail immediately; recording requires explicit `TEST_RUNNER_SNAPSHOT_RECORD=1` locally, fails the test for manual visual review, and is strictly forbidden in `CI` (including `TEST_RUNNER_CI`).

---

## 2. Architecture & Pixel-Comparison Flow

```mermaid
flowchart TD
    Test["Host XCTest (*SnapshotTests)"] --> API["Snapshot.assert / SnapshotAssert.assertVariants"]
    API --> Host["Scene-Hosted UIWindow (414x896, scale 1)"]
    Host --> Norm["RGBA Pixel Normalization"]
    Norm --> Policy{"Baseline Exists?"}
    Policy -->|No + Record Allowed| Write["Write PNG & Fail for Review"]
    Policy -->|No + CI / Default| FailMissing["Fail: Missing Baseline"]
    Policy -->|Yes| Diff["Pixel-by-Pixel RGBA Compare"]
    Diff -->|Match| Pass["Pass"]
    Diff -->|Mismatch| Attach["Attach Ref, Actual & Diff to .xcresult"]
```

---

## 3. Dependency Graph & Consumer Matrix

| Direction | Package / Project | Responsibility |
| :--- | :--- | :--- |
| **Upstream Dependencies** | *None* | Pure Apple SDK (`Foundation`, `CoreGraphics`, `SwiftUI`, `UIKit` on iOS). |
| **Downstream Consumers** | **ShowBook** (`ShowBookTests`) | Verifies Discover, Search, BookDetails, and Developer screens across tri-mode variants. |
| | **MyTV** (`myTVSnapshotTests`) | Verifies 78 tri-mode baselines across `iPhone 11`, `iPhone Duo`, and `iPad`. |
| | **Motivation Daily** (`MotivationDailySnapshotTests`) | Verifies 45 baselines across Quote Cards, Share Studio, and Favorites. |

---

## 4. API Contracts & Usage

```swift
import SnapshotTestKit

// Primary SwiftUI assertion (defaults: iPhone 11 414x896, scale 1, en, light)
try await Snapshot.assert(view, named: "screen-light")

// Multi-variant assertion (light, dark, accessibility Dynamic Type)
try await SnapshotAssert.assertVariants(
    view,
    named: "component-card",
    precision: 0.995
)
```

### Baseline & Recording Policy
- Baselines live beside test sources in `__Snapshots__/iOS-MAJOR.MINOR/`.
- Set `TEST_RUNNER_SNAPSHOT_RECORD=1` on local `xcodebuild` runs to record new baselines, inspect the generated PNGs, and re-run without the flag.
- Simulator runtime, device model (`iPhone 11`), locale, and Xcode version (`27.1`) must remain pinned for deterministic pixel matches.

---

## 5. Verification & Testing

```bash
export DEVELOPER_DIR="/Applications/Xcode 27.1.app/Contents/Developer"
bash Scripts/lint.sh
swift test --scratch-path /tmp/SnapshotTestKitBuild -Xswiftc -strict-concurrency=complete
```

- `Scripts/lint.sh`: `0` violations across `18` Swift files.
- `swift test`: `8/8` pixel-comparison tests passing under Swift 6 strict concurrency; `UIKit` scene-hosted rendering is verified by all 3 host snapshot lanes.

---

## 6. End-to-End Ecosystem Connectivity

```mermaid
flowchart LR
    STK["SnapshotTestKit (v1.1.0)"] -.->|Test Target Only| MyTV["myTVSnapshotTests"]
    STK -.->|Test Target Only| ShowBook["ShowBookTests"]
    STK -.->|Test Target Only| MD["MotivationDailySnapshotTests"]
```
