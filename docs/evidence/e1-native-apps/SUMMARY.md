# Gate E1: native sprite evidence (spec v5, promoted 4x4 atlases)

Source tree: commit **`c591509992a86edfce09f10efaa0e95b833e0427`** (PR #63, branch `promotion/artwork-to-official`, merged to `main` at `a78f251a5c700e377274fd102de552cc7c330b94`). Device Lab and conformance output is copied unchanged. The only change is that the CI conformance file `conformance-<game>.json` is stored as `conformance/<game>.report.json`, so Studio indexes it like other conformance reports. Historical v4 evidence stays in `docs/evidence/m3-native-apps/`.

## Identity

| | Pumpkin Blaster | Trick or Treat Rush |
|---|---|---|
| Canonical spec SHA-256 (`apps/<id>/monstera.spec.json`) | `54148c564650de89cfaa255a7a80a34136d753b72dcb1740cc94e5ceb6f69530` | `145eccfb5a18356f6635ca681122883a79915db6791016838a5b4f947d6e4ebd` |
| Atlas (`game.atlas`) | 4 x 4 frames of 128 x 128, PNG 512 x 512 | 4 x 4 frames of 128 x 128, PNG 512 x 512 |
| Animated kinds (`sprite`) | `pumpkin`: frames `[2, 3, 4, 5]`, 8 ticks each; `bat`: frames `[6, 7, 8, 9]`, 8 ticks each | `runner`: frames `[0, 1, 2, 3]`, 8 ticks each; `ghost`: frames `[6, 7, 8, 9]`, 15 ticks each |

## Runs

| Platform | Where | Run id | Commands |
|---|---|---|---|
| Android | Local Windows host, fresh LF clone of `a78f251` (same source tree as `c591509`); AVD `Pixel_9_Pro_XL` | `e1-a78f251-android-<game>` | `RUN_ID=e1-a78f251-android-<game> DL_APP_DIR=apps/<game>/android DL_APP_PACKAGE=<id> DL_APP_LOG_TAG="MonsteraSpec MonsteraRuntime MonsteraSprites" bash device-lab/android/adapter.sh <op>` for `build install launch screenshot 01-launched screenshot 02-later logs stop report` (Git Bash with `OS=` so the adapter runs `./gradlew`) |
| iOS | GitHub Actions `monstera` run #93 (**46235320414**) on `c591509`, job `ios-generated`, artifact `g1-ios-simulator-46235320414` | `ci-46235320414-<game>` | the job's loop: `device-lab/ios/adapter.sh build`, `swift test` (Runtime, Presentation), `install launch screenshot 01-launched screenshot 02-later logs stop report` |
| Conformance | same run #93 (**46235320414**), job `conformance`, artifact `g2-conformance-46235320414` | n/a | `monstera conformance` (oracle, Kotlin JVM, Swift in container) |

The same `monstera` run #93's other jobs passed on `c591509`: `spec` (with the no-project-branching check), `mcp`, `android-generated` (clean-room regeneration, APK build, JVM unit tests including the sprite frame tests) and `ios-generated`.

## Results

| | Android emulator | iOS simulator |
|---|---|---|
| Device Lab operations (both games) | build, install, launch, two screenshots, logs, stop, report: all `ok` | build, install, launch, two screenshots, logs, stop, report: all `ok` |
| Spec check (both games) | logged hash = canonical, `bundledMatches=true` | logged hash = canonical, `bundledMatches=true decodedMatches=true` |
| Atlas | `sprites atlas=loaded size=512x512 frames=16` (decoded size = spec grid) | same |
| Frame changes, Pumpkin Blaster (tick: frame) | `pumpkin`: 1:2, 8:3, 16:4; `bat`: 1:6, 8:7, 16:8 | `pumpkin`: 5:2, 9:3, 16:4; `bat`: 5:6, 9:7, 16:8 |
| Frame changes, Trick or Treat Rush `runner` | 0:0, 8:1, 16:2, 24:3, 32:0, 40:1 | 0:0, 9:1, 17:2, 24:3, 32:0, 40:1 |
| Runtime | `runtime ticks=60` (both) | `runtime ticks=60` (both) |
| Conformance | `pass` for oracle, Kotlin and Swift on both specs | |

Every logged frame equals `frames[(tick div ticksPerFrame) mod count]` (contract section 10). The frame logs are written by the draw path itself and record frame changes of animated kinds. A logged tick can be later than the change point (9 rather than 8, for example) because a display frame can run several ticks; the rule holds at the tick that was drawn. `studio/src/badge/nativeApps.test.ts` checks every line again.

For Trick or Treat Rush, the v5 spec configures both `runner` and `ghost` as animated sprite kinds. The recorded E1 runs observed and logged `runner` frame changes at launch; `ghost` animation was not independently demonstrated in that E1 capture.

## What this does not show

- The screenshots show attract mode behind the start card. Gameplay, touch input, restart, performance, haptics and physical devices were not tested.
- In Trick or Treat Rush, `ghost` animation is configured in the spec (and covered by frame-rule checks), but was not independently observed or runtime-verified in the E1 launch capture (which covers attract mode at startup).
- **iOS landscape capture.** `xcrun simctl io screenshot` saves the device framebuffer. The job turned the simulator with Device > Rotate Left (the log says "simulator rotated to landscape"), but the Pumpkin Blaster capture still shows the landscape game turned 90 degrees in the portrait framebuffer. The image is stored as captured, not rotated afterwards.
- The two screenshots of a run are about 1 to 2 seconds apart. They are not tied to a tick; the frame log above is the animation proof.
- Lantern Run has no E1 evidence. Its v4 evidence in `m3-native-apps` is stale for its v5 spec, and Studio shows none for it.
