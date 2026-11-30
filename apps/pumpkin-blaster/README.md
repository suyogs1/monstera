# Pumpkin Blaster

Landscape 2D arcade shooter. Drag to move the ship and tap to fire. Pumpkins (+10), bats (+25) and embers
(cannot be shot) come from the right, and every one that reaches the ship costs a life. Five lives. Reach
1000 points to win. Tap after the game ends to restart.

## Downloads / Try the game

Demo artifacts are staged for the forthcoming [`v0.1.0-kiroween-demo`](https://github.com/suyogs1/monstera/releases/tag/v0.1.0-kiroween-demo) GitHub Release (links resolve once the release is published):

| Platform | Artifact | Build type & compatibility |
|---|---|---|
| Android | [`pumpkin-blaster-android.apk`](https://github.com/suyogs1/monstera/releases/download/v0.1.0-kiroween-demo/pumpkin-blaster-android.apk) | **Debug/testing APK** (debug-signed `assembleDebug`, no release signing config; Android 8.0+ / API 26+, `targetSdk 36`) |
| iOS (macOS Simulator) | [`pumpkin-blaster-ios-simulator.zip`](https://github.com/suyogs1/monstera/releases/download/v0.1.0-kiroween-demo/pumpkin-blaster-ios-simulator.zip) | **iOS Simulator `.app` bundle** (`arm64` simulator slice; requires Apple Silicon macOS + Xcode + iOS Simulator) |
| Checksums & Manifest | [`SHA256SUMS.txt`](https://github.com/suyogs1/monstera/releases/download/v0.1.0-kiroween-demo/SHA256SUMS.txt) · [`build-manifest.json`](https://github.com/suyogs1/monstera/releases/download/v0.1.0-kiroween-demo/build-manifest.json) | SHA-256 checksums, source commit, build targets, and generation date |

**iOS Simulator launch instructions (macOS):**

```bash
unzip pumpkin-blaster-ios-simulator.zip
xcrun simctl boot "iPhone 16"   # or any available iPhone simulator
xcrun simctl install booted PumpkinBlaster.app
xcrun simctl launch booted app.monstera.pumpkinblaster
```

> **Note:** An iPhone-installable `.ipa` is **not** currently provided because Apple signing credentials and provisioning profiles are unavailable in this repository. The simulator `.app.zip` runs only in the macOS iOS Simulator and cannot be installed on a physical iPhone.

`monstera.spec.json` is the single source of truth (spec v5, SHA-256 `54148c564650de89cfaa255a7a80a34136d753b72dcb1740cc94e5ceb6f69530`). It embeds a 4x4 128x128 sprite atlas (512x512 PNG) with animated sprites for `pumpkin` (frames `[2, 3, 4, 5]`, 8 ticks/frame) and `bat` (frames `[6, 7, 8, 9]`, 8 ticks/frame), plus static sprites for `player`, `bullet`, `ember`, and `star`. `android/`, `ios/`, `MONSTERA-MANIFEST.json` and `.kiro/steering/monstera-generated.md` are generated, so change the spec and run `monstera generate apps/pumpkin-blaster/monstera.spec.json`.

## Verification

- **Current v5 conformance:** Oracle, Kotlin JVM, and Swift agree on the 5 golden scenarios in `spec/scenarios/pumpkin-blaster/`, 101 checkpoints each (`docs/evidence/e1-native-apps/conformance/pumpkin-blaster.report.json`, workflow #93 [46235320414](https://github.com/suyogs1/monstera/actions/runs/46235320414)).
- **Current v5 Android emulator (`docs/evidence/e1-native-apps/android/pumpkin-blaster/`):** `assembleDebug` succeeds; on AVD `Pixel_9_Pro_XL` (`e1-a78f251-android-pumpkin-blaster`), launch, `bundledMatches=true`, `sprites atlas=loaded size=512x512 frames=16`, `pumpkin` and `bat` frame changes, and `runtime ticks=60` were logged.
- **Current v5 iOS simulator (`docs/evidence/e1-native-apps/ios/pumpkin-blaster/`):** via GitHub Actions workflow #93 ([46235320414](https://github.com/suyogs1/monstera/actions/runs/46235320414), job `ios-generated`), built for iOS Simulator, `swift test` passed, launched with `bundledMatches=true decodedMatches=true`, `sprites atlas=loaded size=512x512 frames=16`, `pumpkin` and `bat` frame changes, and `runtime ticks=60`.
- **Historical v3/v4 records:** earlier G3 interaction testing (firing, scoring, game over, restart on Android emulator) and CI simulator evidence are preserved in `docs/evidence/g3-conformance/`, `docs/evidence/g3-android-emulator/pumpkin-blaster/`, and `docs/evidence/g3-ios-simulator-ci/pumpkin-blaster/` (run #31, `43198048336`).

## Not tested

- Current v5 touch interaction (firing, ship dragging, restart) on Android emulator or iOS simulator; E1 evidence covers install, launch, sprite atlas loading/animation, and the first 60 runtime ticks in attract mode.
- Physical iOS or Android devices, performance, and haptics.

This is a working native prototype generated from `monstera.spec.json`, not a finished commercial game.
