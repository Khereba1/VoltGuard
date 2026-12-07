# VoltGuard — AI handoff

This file is the whole brief. It is self-contained: you do not need any other document, and you
should not ask the owner for one.

You are changing **VoltGuard**, an Android app owned by Ahmed Khereba (GitHub `Khereba1`). He works
only from an Android phone in Termux: no computer, no Android Studio, no coding background. He cannot
compile, run or debug anything locally. He pushes to GitHub and GitHub Actions builds the APK. Every
change you send ships blind, so be careful and conservative, and say honestly what you did not verify.

**This app writes to `/sys` as root on a real phone.** A wrong write is a device that will not charge.
Section 4 is the condition for working on it.

## 1. The app

- **Name:** VoltGuard · **version 1.0.1** (`versionCode 2`)
- **applicationId:** `com.khereba1.voltguard` · **source namespace:** `com.khereba1.app`
- **SDK:** minSdk 28, targetSdk 34, compileSdk 35
- **Languages:** Arabic + English
- **Permissions:** ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE, RECEIVE_BOOT_COMPLETED. Nothing else —
  no INTERNET, no location, no storage.
- **allowBackup:** true

A battery and device monitor for a rooted phone, with one root feature that matters: **hardware
charging bypass**. When the phone is plugged in and bypass is on, the charging circuit is told to stop
feeding the battery while the device still runs off the cable, so the battery does not sit at 100% and
heat up. The bypass is re-applied after a reboot.

Three swipeable pages:

- **Battery** — level, temperature, voltage, live current with a sparkline, health/status.
- **System** — per-core CPU frequency grid (2 columns), RAM, storage, and (root only) collapsible top
  processes and wake locks.
- **Network** — interface, IP with a copy button, Wi-Fi state.

Look: "Minimal Dark Premium" Material 3, follows the system dark/light setting, Arabic and English,
with IBM Plex Sans Arabic and IBM Plex Mono.

## 2. Stack and versions

Kotlin + **Jetpack Compose Material 3**, single module `app`.

| Piece | Version |
| --- | --- |
| Gradle | 8.10.2 (installed by the workflow, there is no wrapper in the repo) |
| AGP | 8.7.3 |
| Kotlin | 2.0.21 |
| JDK | 17 |
| Compose BOM | 2024.10.01 |
| core-ktx | 1.13.1 |
| activity-compose | 1.9.3 |
| lifecycle-runtime-ktx / viewmodel-compose | 2.8.7 |
| kotlinx-coroutines-android | 1.9.0 |

The two font families are **not** in the repo: the workflow downloads IBM Plex Sans Arabic
(Regular/Medium/Bold) and IBM Plex Mono (Regular) from the `IBM/plex` GitHub repository into
`app/src/main/res/font` on every build. If you reference a font file, it must be one of those four
names (`ibm_plex_regular`, `ibm_plex_medium`, `ibm_plex_bold`, `ibm_plex_mono`), or the build breaks.

**You may change the stack, the libraries, the minSdk and the targetSdk** when the app needs it — a
smaller or faster APK, a better library, a newer API level. The table above is a starting point, not
a requirement. Two rules:

1. Every version you pick must actually exist in the repository it comes from. Check it; never guess
   a version number. A wrong version is a failed build the owner cannot debug.
2. If you change a version or a library, say so in your answer, with the reason.

What "professional" means to this owner: a real designed interface, a small APK, fast start, Arabic
and English done properly, and no permission the app does not need.

## 3. Files (`app/src/main/java/com/khereba1/app`)

- `App.kt` — `App` and `Prefs` (the bypass flag and the auto-start flag).
- `BootReceiver.kt` — re-applies the bypass on `BOOT_COMPLETED` using `goAsync()`, so the receiver
  does not block and the work still finishes.
- `DeviceMonitor.kt` — two things in one file:
  - `RootShell` — the root command layer: detects which bypass node this device has (Samsung
    `store_mode` / `batt_slate_mode`, generic `input_suspend`, OPPO `charger_enable`,
    `charging_enabled`), reads wake locks (`top` + `dumpsys power`), and offers reboot / reboot to
    recovery.
  - `DeviceMonitor` — the telemetry: battery values, per-core CPU frequencies, RAM, storage, network
    and IP.
- `MainActivity.kt` — the Compose UI: `HorizontalPager` with the three pages, the current sparkline,
  the collapsible root sections, the per-core grid, copy IP, and the bypass switch.
- Resources: `values/strings.xml`, `values-ar/strings.xml`, `values/themes.xml`, `values/colors.xml`,
  `values-night/colors.xml`, `xml/locales_config.xml`, launcher drawables.

## 4. Invariants — do not break these

1. **The bypass must be reversible and must not brick charging.** Turning it off has to write the
   node back to its charging value, and the app must show the real current state read back from the
   node, not the state it thinks it set. If a node is missing or the write fails, show that and leave
   the device alone.
2. **Never write to a `/sys` path that is not one of the known bypass nodes.** No new node, no guessed
   path, no loop over `/sys/class/power_supply/*` writing values. Detect, then write exactly one
   documented node.
3. **No destructive root commands.** No `rm`, no `dd`, no `mount` changes, no `setprop` on system
   properties, no killing system processes. The only write commands allowed are the bypass node writes.
4. **Reboot and recovery need an explicit confirmation dialog** every time, and must never run
   automatically — not on boot, not from the receiver, not from a timer.
5. **The boot receiver only re-applies the bypass the user had enabled.** It must never enable bypass
   on its own, and it must be safe if root is gone (just log and stop).
6. **Never add permissions.** In particular do not add INTERNET; this app does not talk to the network.
7. **Signing key only from GitHub Secrets.** Never the public AOSP test key, never a committed
   keystore, and never ask the owner for the keystore or its password.
8. Never name a function `setX`/`getX` when a property `X` exists — the JVM signature clash fails the
   build.
9. Every new string goes into `values/strings.xml` **and** `values-ar/strings.xml`; a missing
   translation fails the release build.
10. Bump `versionCode` (+1) and `versionName` in `app/build.gradle.kts` with every functional change.
11. Root is optional everywhere. Without root the app must still open and show battery, CPU, RAM and
    network; only the root sections say they need root.

## 5. How it works (read before touching `DeviceMonitor.kt`)

- Root access is obtained with `su -c`; every call must time out and must never block the UI thread.
- Bypass on: find the node that exists on this device (in the order above), read its current value,
  store it, then write the bypass value. Bypass off: write the stored value back.
- The node list is a detection order, not a menu — the first node that exists wins. Keep it that way
  so the app cannot write two nodes at once.
- Telemetry is polled on a coroutine while the screen is visible and stops when it is not. Do not add
  a background polling service; this app must not keep the CPU awake.
- CPU frequencies come from
  `/sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq` (kHz) and the max from `cpuinfo_max_freq`;
  cores that are offline report nothing, and the UI shows them as idle instead of 0 MHz.
- Battery current is in microamps from `BatteryManager`; the sparkline is the recent window only.

## 6. Build and release (how the APK is made)

- Workflow: `.github/workflows/build.yml`, runs on every push to `main` and on manual dispatch.
- Steps: JDK 17, Android SDK 35 + build-tools 35.0.0, Gradle 8.10.2 (installed by the workflow —
  there is **no** `gradlew` in this repo, do not add one), then the IBM Plex font download.
- Signing: keystore and passwords come from GitHub Actions secrets (`KEYSTORE_BASE64`,
  `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), set up by `setup_signing.sh`. When the secrets
  are missing the build falls back to the debug key so it never fails — do not remove that fallback.
- Output: artifact `app-release`, and the **`latest`** release:
  `github.com/Khereba1/VoltGuard/releases/tag/latest` (file `VoltGuard.apk`), replaced on every
  successful build.
- `bash share_zip.sh` builds a clean `<folder>-for-AI.zip` without keys, env files, build output or
  APKs, for sending the project to an AI.

## 7. What to send back (exact format)

1. A short answer in plain language: what you changed and why. The owner writes Egyptian Arabic mixed
   with English technical terms; reply the same way.
2. **One zip named `voltguard-fix1.zip`, `voltguard-fix2.zip`, …** (app name + `fix` + number, never a
   bare `fix1.zip`). It contains **only the changed and new files, complete** — never snippets, never
   diffs — with paths relative to the project root, e.g.
   `app/src/main/java/com/khereba1/app/DeviceMonitor.kt`. If you cannot produce a zip, give each file
   in full in its own code block with its path and say so.
3. `app/build.gradle.kts` included, with `versionCode` +1 and `versionName` raised.
4. The install command, ready to copy:
   `cd ~/voltguard && unzip -o "$(ls -t ~/storage/downloads/voltguard-fix*.zip | head -1)" -d . && git add . && git commit -m "short message" && git push`
5. One honest line that nothing was compiled or tested, and what to check first on the phone.
6. If the build fails, the owner sends the lines containing `e: ` from the Actions log. Fix only
   those lines.

## 8. How to test it (the owner has no computer)

After the push, wait for the Actions run, install `VoltGuard.apk` from the `latest` release over the
old one, then: grant root; check the three pages swipe and show real numbers; turn bypass on while
plugged in and confirm the current reading drops toward zero and the phone still shows as charging;
turn it off and confirm the current comes back; reboot with bypass on and confirm it is applied again;
open the root sections for top processes and wake locks. The log the app writes is the place to look
if a command fails — ask the owner for those lines.

## 9. Current state

- Version 1.0.1 is the newest work. It was written against the owner's own rooted device; the node
  detection order covers Samsung, generic AOSP and OPPO, but only the owner's device has been tested.
  When he reports a node that is not detected, add it to the end of the detection order and say which
  device it came from — do not reorder the existing entries.
- The app is read-only apart from the bypass switch and the two reboot actions. Keep it that way.
