# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus peer-to-peer **Wi-Fi App Link** control between your Android devices.

- **Latest Android APK (`v0.0.1.006`):** [`PocketWristControl-direct-v0.0.1.006.apk`](apk/PocketWristControl-direct-v0.0.1.006.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)
- **Source Code Repository:** [foxstrodon-prog/PhoneWatchControl](https://github.com/foxstrodon-prog/PhoneWatchControl)

---

## What's New in Version 0.0.1.006 (Build #6)

### Task-Swipe-Proof Wi-Fi Host & Zero-Accidental-Disconnect Persistent Mode
- **Background & Recents Survival on Phone Hosts:** `Receive Wi-Fi Control (Host Mode)` is now persisted (`wifiHostEnabled`) and anchored to a `START_STICKY` foreground service, a `WIFI_MODE_FULL_LOW_LATENCY` `WifiLock`, and `RemoteControlAccessibilityService`. You can freely switch apps or swipe Pocket Control away from Recents to control other phone apps without severing the Wi-Fi link.
- **Intentional-Only Disconnect Contract:** Swiping away, pressing Back/Home, or letting the screen sleep never kills a persistent session. Disconnect cleanly (`Packet.Bye`) from the notification shade **Disconnect** action, the Phone Lobby **Disconnect Controller** button, or the Watch Pause Menu (**Disconnect & Exit** / **Switch Device**).
- **Heartbeat & Seamless Auto-Reconnect:** Added 5s/12s TCP `Ping`/`Pong` keep-alives and automatic exponential backoff reconnection (`400ms`–`3s`) with a subtle `"Reconnecting to <Host>…"` pill—never kicking you out of the trackpad or re-prompting for a PIN on momentary Wi-Fi drops.

### 2-Minute Sleep Default & Smooth AMOLED Sleep Transition
- **2-Minute Inactivity Timeout:** Lowered the default idle sleep timeout from 5 minutes to **2 minutes** (`1 min`, `2 min`, `5 min`, `10 min`, `30 min`, `Never`), configurable from both Lobby Settings and the in-session Pause Menu.
- **Brightness-Flash Fix:** Fixed the `idleExpired` brightness override bug that briefly flashed the screen to full brightness right as idle sleep engaged; the display now stays dimmed over a pure `#000000` sleep canvas, releases held keys/buttons, clears `FLAG_KEEP_SCREEN_ON`, and wakes cleanly on tap without dropping your session.

### Wear OS Wi-Fi Discovery & Unified Linked Devices Memory
- **Forced Wear Wi-Fi Transport (`WifiNetworkHelper`):** Acquires `TRANSPORT_WIFI` directly on Wear OS watches so Wi-Fi App Link works reliably even when Bluetooth tethering/BLE is active, and displays your local Wi-Fi IP(s) right on the Lobby screen.
- **Linked Devices Memory & Deduplication:** Automatically merges mDNS, UDP, and Manual IP endpoints under each device's canonical `wifiDeviceId`, showing **Linked Devices** (`● Online` / `○ Last seen at <IP>` + **Unlink**) above **Other Nearby Devices**, plus subnet-assisted Manual IP entry and Wear Data Layer Wi-Fi endpoint sync (`direct` flavor).

### PC-Free Wireless Debugging Phone-to-Watch Installer (`direct` Flavor)
- **Install & Update Your Watch Without a Computer:** When a paired Wear OS watch does not yet have Wrist Control installed, tap **Install to Watch (Wireless Debugging)** directly in the Phone app. Uses native TLS 1.3 + `SPAKE2` (`Ed25519` + AES-128-GCM) pairing, ADB Sync transfer with live progress, `pm install -r -g`, `appops` `REQUEST_INSTALL_PACKAGES` grant, and auto-launch.
- **Play Store Purity Preserved:** All Wireless Debugging pairing, ADB installer code, and Conscrypt TLS dependencies are strictly isolated to `app/src/direct/`; the `store` flavor remains 100% free of `REQUEST_INSTALL_PACKAGES`, updater logic, Wearable relay, and ADB tooling.

---

## Recent Patch History

### Version 0.0.1.005 (Build #5)
- **Idle-First Lobby, 10 Custom Keyboard Themes, IME Backspace Fix & Wi-Fi App Link:** Removed background Bluetooth auto-registration/renaming, added audio/peripheral filtering, remapped system keyboard IME action to Backspace with a docked companion strip, added 10 custom keyboard themes + 0-nit Stealth Sleep, and introduced Android-to-Android Wi-Fi App Link.

### Version 0.0.1.004 (Build #4)
- **Dual-Repo Direct Auto-Updater & Hardened Watch Relay:** Added `ETag` conditional update checks (`HTTP 304`), `/releases` fallback, SHA-256 certificate verification before `PackageInstaller`, and an adaptive Patch Notes & Update Progress modal.

### Version 0.0.1.003 (Build #3)
- **Watch Caps Lock, Natural Scroll & Media Keys:** Added a Caps Lock key on the watch keyboard, enabled natural scrolling by default, rewrote the HID media consumer descriptor, added notification shade pinning on phones, and added Wearable relay discovery fallback.

---

## Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [`PocketWristControl-direct-v0.0.1.006.apk`](apk/PocketWristControl-direct-v0.0.1.006.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer ADB)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone and tap **Install to Watch (Wireless Debugging)** on the Watch Relay card to pair with the 6-digit PIN and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.006.apk`.)*
3. For future updates, install the newer `direct` APK on your phone and tap **Send this app** on the **Update your watch** card.
