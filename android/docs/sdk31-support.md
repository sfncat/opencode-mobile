# SDK 31 Support (sdk31 branch)

Lowers the Android app's floor from API 33 (Android 13) to API 31 (Android 12) so devices
running Android 12/12L can install and use the app. Built and lint-verified on 2026-12-14;
re-synced with `dev` at `a25a2dfc` on 2026-12-19. Merge notes for bringing it back into `dev`
are at the bottom.

## What changed

### SDK levels (`build-logic/src/main/kotlin/OpenCodePlugins.kt`)

| Setting | Before | After |
|---|---|---|
| `MIN_SDK` | 33 | **31** |
| `TARGET_SDK` | 37 | **31** |
| `COMPILE_SDK` | 37.1 | 37.1 (unchanged) |

`compileSdk` cannot go lower: AndroidX dependencies (e.g. `androidx.sqlite:sqlite-android:2.5.0`)
require compiling against API 34 or later. `targetSdk` follows `minSdk` down so the app opts out of
API 32/33-era runtime behaviour changes on those devices; raising it later is independent of `minSdk`.

### API 33+ guards

Code below API 33 is unreachable on 31/32, guarded at each entry point. Every guard keeps the
underlying feature working, usually by taking the older equivalent API; only pure visual effects
are skipped.

**AGSL shaders (visual only — skipped on 31/32):**

| Effect | File |
|---|---|
| Catch Up drift field | `feature/drawer/.../catchup/CatchUpDriftField.kt` |
| Agent activity orb | `feature/session/.../agentactivity/AgentActivityShaders.kt`, `AgentActivityOrb.kt` |
| Resonance onboarding field | `feature/settings/.../onboarding/ResonanceField.kt`, `ResonanceFieldRenderer.kt` |
| Connection scope | `feature/settings/.../connection/ConnectionScope.kt` |
| Agent message reveal light | `feature/transcript/.../user/AgentMessageReveal.kt` |
| Dot scope (dictation meter) | `feature/voice/.../DotScopeView.kt` |
| Living orb (voice call) | `feature/voice/.../LivingOrbView.kt` |

Each shader became a nullable lazy property (`SDK_INT >= TIRAMISU ?: null`) and its draw path
returns early when null. Class-level `@SuppressLint("NewApi", "InlinedApi")` marks the shader
machinery whose entry guards lint can't see through.

**Features with equivalent fallbacks:**

- **Speech recognition** (`DictationClient.kt`): `checkRecognitionSupport` answers null below 33
  (dictation falls back to trying the current locale); the audio-source pipe extras
  (`EXTRA_AUDIO_SOURCE*`, `EXTRA_SEGMENTED_SESSION`) are omitted, so the recognizer uses the mic
  directly; `triggerModelDownload` is skipped on 31/32 (no API exists there); new AudioManager call
  modes are excluded from call detection. Dictation still works on 31/32, just without the
  support-check and pipe features.
- **Haptics** (`HapticsClient.kt`, `VoiceHapticEngine.kt`): `VibrationAttributes` is dropped —
  the same waveform/effect plays through the plain `vibrate` overloads.
- **Per-app language** (`AppLanguageClient.kt`): below 33 the client is a no-op that follows the
  system language; the language picker shows nothing to switch.
- **Predictive back** (media viewer, reply/user-bubble selection, comment panel, agent menu):
  the `OnBackInvokedDispatcher` registration is skipped; Android 12 ends those states on Back
  itself, so behaviour is the same minus the swipe animation.
- **Notification permission** (`NotificationPermissionActivity.kt`): below 33 notifications are
  granted by default, so the dialog is skipped and answered granted.
- **Receivers** (`AgentFilePictureInPicture.kt`, `LinkPreviewClient.kt`, `LiveUpdateSystem.kt`,
  `SessionVoiceLabTriggers.kt`): pre-33 receivers are exported/private by default, so the
  two-argument `registerReceiver` is used behind a suppression.
- **Photo picker** (`ComposerFileImport.kt`): `ACTION_PICK_IMAGES` needs 33; older devices get
  `ACTION_GET_CONTENT`.
- **Misc**: `InputStream.readNBytes` → manual buffer read; `URLDecoder`/`URLEncoder` → the
  deprecated String-charset overloads; `Geocoder` → the deprecated synchronous overload;
  `PackageInfoFlags` → the deprecated int-flag `getPackageInfo`; new `AudioManager` modes via
  `setOfNotNull`.

## Verification

- `./gradlew lintDebug` passes on every module (`lint.abortOnError = true`): 0 error-severity
  issues across all 12 lint reports after the 2026-12-19 sync.
- `./gradlew :app:assembleDebug` produces `app/build/outputs/apk/debug/app-debug.apk`.
- Unit tests after the 2026-12-19 sync: 7 failing tests, all reproduced on a clean `dev`
  checkout at `a25a2dfc` on the same Windows machine, so none come from this branch:
  `DiagnosticsJournalTests`, `DiagnosticsPrivacyTests`, `TraceUploadsTests` (journal
  rotation/handoff), `NewSessionDraftTests` (expects `/Users`, gets `\Users` from
  `Path.normalize`), `SharedImageEncoderTests`, and two `VoiceCallLogLiveTests` (file
  protection/flush timing). They pass on `dev`'s macOS CI.

## Merge notes (back into `dev`)

1. This branch is based on `dev` at `acb37b6`; the 2026-12-19 sync merged `dev` at `a25a2dfc`
   into it. Two conflicts, both mechanical: `HapticsClient.kt` (dev's `tracer`/`touch` fields
   against the API-33 guard in `playGrain` — kept dev's `tracer`, kept the guard, dropped the
   now-unused `touch`) and `ComposerFileImport.kt` (imports only — unioned). Every guard line
   from `6a50a4b` was checked to still be present after the merge. Before merging into `dev`,
   rebase onto current `dev` again — later `dev` commits touching the same files
   (shader/voice/settings modules) will conflict.
2. Raising `MIN_SDK` back to 33 would let every guard be deleted; if that's ever done, delete the
   guards in reverse of the table above and drop the `@SuppressLint`s.
3. `TARGET_SDK` can be raised independently (e.g. back to 37) without touching `minSdk`; do that
   separately so Play Store targetSdk policy stays current.
4. The six shader classes have class-level `@SuppressLint("NewApi", "InlinedApi")`; if the guards
   are removed, remove those annotations too.
