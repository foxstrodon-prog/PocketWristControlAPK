# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—with zero software required on the host.

- **Latest Android APK (`v0.0.1.004`):** [`PocketWristControl-direct-v0.0.1.004.apk`](apk/PocketWristControl-direct-v0.0.1.004.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)
- **Source Code Repository:** [foxstrodon-prog/PhoneWatchControl](https://github.com/foxstrodon-prog/PhoneWatchControl)

---

## What's New in Version 0.0.1.004 (Build #4)

### Dual-Repo Direct Auto-Updater & Hardened Watch Relay
- **Dedicated Public APK Channel (`foxstrodon-prog/PocketWristControlAPK`):** `direct` builds now check this public release repository on startup using `If-None-Match` ETag conditional caching (`HTTP 304`) to stay fast and avoid GitHub API rate limits, with automatic `/releases` fallback (skipping drafts) and clear rate-limit error messages (`HTTP 403`/`429`).
- **SHA-256 Certificate & Package Guard:** Downloaded and phone-relayed `.apk` files are verified against `com.foxstrodon.wristcontrol` and the installed app's SHA-256 signing certificate before invoking `PackageInstaller`, with automatic startup cleanup of corrupt, mismatched, or already-installed `.apk` files.
- **Adaptive Update Banner & Patch Notes Modal:** Added a sleek **Update Available / Progress** banner on the Lobby screen and a rotary-friendly **Patch Notes & Download Progress** dialog across round/square Wear OS watches, phones, and the Pause Menu.

---

## Recent Patch History

### Version 0.0.1.003 (Build #3)
- **Watch Caps Lock, Natural Scroll & Media Keys:** Added a Caps Lock key on the watch keyboard, enabled natural scrolling by default, rewrote the HID media consumer descriptor, added notification shade pinning on phones, and added Wearable relay discovery fallback.

### Version 0.0.1.002 (Build #2)
- **Phone-to-Watch Update Relay:** Added the Wearable Data Layer relay (`direct` flavor) so a phone can send its signed APK directly to a paired Wear OS watch for silent in-place `PackageInstaller` updates (`appops` `REQUEST_INSTALL_PACKAGES`).

### Version 0.0.1.001 (Build #1)
- **Initial Test Release:** Full-screen trackpad (tap, drag, right-click, two-axis scroll), custom peephole keyboard + system keyboard mode, voice typing, media keys, rotary crown/bezel scrolling, and persistent keep-alive mode.

---

## Installation & Watch Update Relay

### Phone (`Pocket Control`)
1. Download [`PocketWristControl-direct-v0.0.1.004.apk`](apk/PocketWristControl-direct-v0.0.1.004.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates (`v0.0.1.005+`) appear automatically on the home screen banner or under **Menu → Check for updates**.

### Watch (`Wrist Control` — First-Time ADB Setup)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch.
2. Install once from a computer:
   ```bash
   adb pair <ip>:<pairing-port>
   adb connect <ip>:<port>
   adb install -r PocketWristControl-direct-v0.0.1.004.apk
   adb shell appops set com.foxstrodon.wristcontrol REQUEST_INSTALL_PACKAGES allow
   ```
3. For future updates, install the newer `direct` APK on your phone, open **Pocket Control**, and tap **Send this app** on the **Update your watch** card.
