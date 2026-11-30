# Trick or Treat Rush

Portrait 2D endless runner. The runner moves up the road on its own (the world scrolls toward it). Swipe left
or right to change lane, one lane per swipe. Every road stripe you pass scores 1 (distance), and candy scores 10.
Tombstones and ghosts cost a life. Three lives, and the run ends at zero. Tap after game over to restart.

## Downloads / Try the game

Demo artifacts are staged for the forthcoming [`v0.1.0-kiroween-demo`](https://github.com/suyogs1/monstera/releases/tag/v0.1.0-kiroween-demo) GitHub Release (links resolve once the release is published):

| Platform | Artifact | Build type & compatibility |
|---|---|---|
| Android | [`trick-or-treat-rush-android.apk`](https://github.com/suyogs1/monstera/releases/download/v0.1.0-kiroween-demo/trick-or-treat-rush-android.apk) | **Debug/testing APK** (debug-signed `assembleDebug`, no release signing config; Android 8.0+ / API 26+, `targetSdk 36`) |
| iOS (macOS Simulator) | [`trick-or-treat-rush-ios-simulator.zip`](https://github.com/suyogs1/monstera/releases/download/v0.1.0-kiroween-demo/trick-or-treat-rush-ios-simulator.zip) | **iOS Simulator `.app` bundle** (`arm64` simulator slice; requires Apple Silicon macOS + Xcode + iOS Simulator) |
| Checksums & Manifest | [`SHA256SUMS.txt`](https://github.com/suyogs1/monstera/releases/download/v0.1.0-kiroween-demo/SHA256SUMS.txt) · [`build-manifest.json`](https://github.com/suyogs1/monstera/releases/download/v0.1.0-kiroween-demo/build-manifest.json) | SHA-256 checksums, source commit, build targets, and generation date |

**iOS Simulator launch instructions (macOS):**

```bash
unzip trick-or-treat-rush-ios-simulator.zip
xcrun simctl boot "iPhone 16"   # or any available iPhone simulator
xcrun simctl install booted TrickOrTreatRush.app
xcrun simctl launch booted app.monstera.trickortreatrush
```

> **Note:** An iPhone-installable `.ipa` is **not** currently provided because Apple signing credentials and provisioning profiles are unavailable in this repository. The simulator `.app.zip` runs only in the macOS iOS Simulator and cannot be installed on a physical iPhone.

Difficulty rises on a fixed schedule:

- From 2 s: one tombstone every 1.5 s, rotating lanes.
- From 30 s: fast ghosts as well.
- From 60 s: tombstones twice as often.

Spawners in one group share an interval and differ in `startTick` (their phase), so at most one tombstone and
one ghost are ever in the runner's row together. A free lane always exists, and
`tools/monstera/tests/test_trick_or_treat.py` checks this for the first 200 s.

`monstera.spec.json` is the single source of truth (spec v5, SHA-256 `145eccfb5a18356f6635ca681122883a79915db6791016838a5b4f947d6e4ebd`). It embeds a 4x4 128x128 sprite atlas (512x512 PNG) with animated sprites for `runner` (frames `[0, 1, 2, 3]`, 8 ticks/frame) and `ghost` (frames `[6, 7, 8, 9]`, 15 ticks/frame), plus static sprites for `tombstone` and `candy`. `android/`, `ios/`, `MONSTERA-MANIFEST.json` and `.kiro/steering/monstera-generated.md` are generated, so change the spec and run `monstera generate apps/trick-or-treat-rush/monstera.spec.json`. There is no game-specific code in the generator. This game uses `spawners[].startTick` and `input.scheme: "lanes"` (`docs/SPEC-V2-MIGRATION.md`).

## Verification

- **Current v5 conformance:** Oracle, Kotlin JVM, and Swift agree on the 6 golden scenarios in `spec/scenarios/trick-or-treat-rush/`, 101 checkpoints each (`docs/evidence/e1-native-apps/conformance/trick-or-treat-rush.report.json`, workflow #93 [46235320414](https://github.com/suyogs1/monstera/actions/runs/46235320414)). `hand-lane-zero` is checked against hand-computed values.
- **Current v5 Android emulator (`docs/evidence/e1-native-apps/android/trick-or-treat-rush/`):** `assembleDebug` succeeds; on AVD `Pixel_9_Pro_XL` (`e1-a78f251-android-trick-or-treat-rush`), launch, `bundledMatches=true`, `sprites atlas=loaded size=512x512 frames=16`, `runner` frame changes, and `runtime ticks=60` were logged.
- **Current v5 iOS simulator (`docs/evidence/e1-native-apps/ios/trick-or-treat-rush/`):** via GitHub Actions workflow #93 ([46235320414](https://github.com/suyogs1/monstera/actions/runs/46235320414), job `ios-generated`), built for iOS Simulator, `swift test` passed, launched with `bundledMatches=true decodedMatches=true`, `sprites atlas=loaded size=512x512 frames=16`, `runner` frame changes, and `runtime ticks=60`.
- **Historical v3/v4 records:** earlier G3 interaction testing (lane swipes, scoring, game over, restart on Android emulator) and CI simulator evidence are preserved in `docs/evidence/g3-conformance/`, `docs/evidence/g3-android-emulator/trick-or-treat-rush/`, and `docs/evidence/g3-ios-simulator-ci/trick-or-treat-rush/` (run #31, `43198048336`).

## Not tested

- Current v5 touch interaction (lane swipes, restart) on Android emulator or iOS simulator; E1 evidence covers install, launch, sprite atlas loading/animation, and the first 60 runtime ticks in attract mode.
- Physical iOS or Android devices, performance, and haptics.

This is a working native prototype generated from `monstera.spec.json`, not a finished commercial game.
