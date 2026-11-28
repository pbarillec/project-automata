# AUT-REL-001 — Production Identity & Signed AAB Verification

Status: **PASS** (2026-11-28). A real release Android App Bundle was built with the final package id and the Automata upload key, using the AUT-073 pipeline unchanged, and verified. No code, build-script, gameplay, economy or UI changes were needed or made; this record is the only file change.

## Owner decisions applied

- Final Android package id: `com.pbarillec.projectautomata`, supplied through `AUTOMATA_PACKAGE_NAME` (AUT-073 injection path; the tracked default in `cocos_android_release_build.json` / `release_support.js` stays the baseline placeholder and is overridden at build time).
- Play Games / leaderboard deferred; release process = local signed AAB + manual Play internal-testing upload (not done here).
- Signing inputs from the environment only (`RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`); keystore lives outside the repository. No secret was printed, logged, persisted or committed.

## Build

Command: `node tools/ci/build_android.js --release --apk --require-signing --gradle-offline` (= `npm run android:release -- --apk --require-signing --gradle-offline`), from commit `e9b0d91d` (main), clean tree. Cocos generation + Gradle `bundleRelease`/`assembleRelease` succeeded (`BUILD SUCCESSFUL in 1m 38s`). Gradle identity line: `applicationId=com.pbarillec.projectautomata versionCode=205 versionName=0.1.0 releaseSigning=configured`. `BuildInfoData.ts` was stamped during the build and restored afterwards (tree clean).

| Field | Value |
|---|---|
| Package id | `com.pbarillec.projectautomata` |
| versionName | `0.1.0` (`AUTOMATA_GAME_VERSION`) |
| versionCode | `205` (git commit count at `e9b0d91d`; recorded in `temp/release/version_ledger.json`) |
| AAB | `temp/release/ProjectAutomata-0.1.0-205-signed.aab` (32,033,883 bytes) |
| AAB SHA-256 | `6338FC00A1C0993B8FE72D56826564379191495EB2809F90DCC4C49FB7C50F2C` |
| APK (side artifact, same key) | `temp/release/ProjectAutomata-0.1.0-205-signed.apk`, SHA-256 `9281E44628354C8EF3F0A1DE0DE9D1DAE0EDDB8E9FCEEBB8377FC44E95FC7B21` |
| Upload certificate SHA-256 | `A2:9E:A0:19:24:E1:87:19:50:73:DB:CB:45:39:63:15:4A:C7:D2:D0:5C:9F:24:F4:F6:74:00:0E:4D:6F:3C:EA` |

Artifacts are in gitignored `temp/`; copy the AAB somewhere durable before any cleanup. Any later upload must use versionCode > 205.

## Acceptance evidence

| Criterion | Result | Evidence |
|---|---|---|
| Package id exactly `com.pbarillec.projectautomata` | PASS | `release_checks` `package_id` (AAB proto manifest) and `apk_package_id` (aapt2); generated `APPLICATION_ID` checked by the build script |
| Non-debuggable | PASS | `not_debuggable` / `apk_not_debuggable`; Cocos `cc/env` `DEBUG` compiled to `!1` in `base/assets/src/chunks/bundle.js` |
| versionName / versionCode recorded | PASS | `version_name` 0.1.0, `version_code` 205 (AAB + APK) |
| Signed with the Automata upload key, not Cocos debug | PASS | `keytool -printcert -jarfile` on the AAB = cert SHA-256 above = `keytool -list` of alias `automata-upload` (PrivateKeyEntry) in the upload keystore; Cocos `debug.keystore` cert is `44:7E:4D:41:…:5B:83` (different); `jarsigner -verify` → `jar verified.`; APK `apksigner verify` PASS with the same digest |
| ARM64 16 KB | PASS | `native_16kb`: `libcocos.so` (only native lib), every LOAD segment ≥ 16 KB; `abis` = arm64-v8a only |
| Manifest + permission audit | PASS | targetSdk 36, minSdk 23, no cleartext; `permissions`: 11 declared, all on the AUT-R-073-01 allow-list |
| R8 / native bridge keeps | PASS | `r8_bridge_kept`: `AutomataPlatformBridge` + 19 JNI entry points unrenamed (mapping bundled in the AAB); Ads/Billing/Consent controllers unrenamed |
| No debug resources, local endpoints, keys, test/sample ids | PASS | `no_local_endpoints`, `no_debug_or_secret_files`, `admob_ids` (not-configured) PASS; supplementary decompressed scan of all 268 AAB entries — see below |
| Secrets never written to tracked files/logs/docs | PASS | Build log, `release_checks.json`, ledger and generated `gradle.properties` scanned for both password values: 0 hits; `git grep` for both values: 0 hits; tree clean after build |
| `npm run check` | PASS | `GATE PASS` — config, ads, billing, 1589 tests / 0 fail, pacing |

Overall `release_checks`: **PASS** (WARN/INFO only, listed below).

### Supplementary content scan (decompressed AAB entries)

The built-in `debug_flag_off` check is still the known placeholder, so every AAB entry (dex included) was scanned:

- No `androidbaseline` string, no debug keystore reference, no private key block.
- `ca-app-pub-3940256099942544` (Google sample ids) in `classes.dex`: the `SAMPLE_*` constants of `AutomataAdsController`, used only when the app is `FLAG_DEBUGGABLE` (the release is not). No ADMOB_* meta-data is set.
- `setTestDeviceIds` / `addTestDeviceHashedId` / `isTestDevice`: Google Mobile Ads 25.4.0 and UMP 4.0.0 API surface per the R8 mapping; the app never calls them.
- `127.0.0.1` in `classes2.dex`: a literal inside a third-party SDK string table, not game assets (the game-asset endpoint scan is clean).
- `debug_command.json` / `debug_ads.json` in `main/index.js`: constant declarations only. Every reader is guarded by `DEBUG === true` plus device diagnostics, and `DEBUG` is `false` in this build.

### Non-failing findings

- WARN `ads_mode`: ADMOB_* not supplied → rewarded ads hidden (x2 / Extended Overclock not offered). This is expected because AdMob production setup is out of scope.
- INFO `ad_id_permission`: AD_ID declared → the Play Advertising ID declaration and Data Safety answers must match (owner).
- INFO `allow_backup`: `allowBackup=true` (baseline; product/privacy decision).
- `jarsigner`: no timestamp on the signature (normal for upload keys) and "signed in JarFile but not in JarInputStream" notes (normal for AAB entry order); verification result is `jar verified.`
- Cocos log noise (non-fatal): offline Cocos service info query timeout, a core-js polyfill webpack warning and a `build-script` worker SIGTERM debug line after the script build completed.

## Not done here / owner actions

- No Play Console action, AdMob production setup, Founder Pack product setup or Play Games work (out of scope).
- Device install/launch of this release build was not done.
- Owner, before or at the first internal-testing upload: Play Console app under `com.pbarillec.projectautomata` with Play App Signing enrolment, using this upload certificate; production AdMob ids + UMP; `founder_pack` product; privacy policy / Data Safety / AD_ID declaration; `allowBackup` decision. Then upload this AAB manually and install via the opt-in link.
