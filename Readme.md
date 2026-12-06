# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Companion Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.007`):** [PocketWristControl-direct-v0.0.1.007.apk](apk/PocketWristControl-direct-v0.0.1.007.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)
- **Source Code Repository:** [foxstrodon-prog/PhoneWatchControl](https://github.com/foxstrodon-prog/PhoneWatchControl)

---

## 🚀 What's New in Version 0.0.1.007 (Build #7)

🎨 **Unified Brand Icon, Persistent Bidirectional Companion Link & Symmetric Tandem Bluetooth Bridge**
- **Unified Mobile + Watch Adaptive Icon:** Replaced the stock bugdroid template with a custom dark obsidian/radar background, cyan-and-white pointer-link foreground strictly inside the Wear OS `[24, 84]` safe zone, monochrome layer, and matching notification icon.
- **Resilient Bidirectional Companion Link (`WifiProtocol` v2):**
  - Single authenticated TCP connection (`TCP 45820`) now operates full-duplex in both directions with live `TargetStatus` sync, one-tap **`[Approve <Peer>]` / `[Decline]`** pairing (no watch PIN typing required), `5s` `Ping`/`Pong` RTT (`ms`), `15s` `soTimeout` dead-link recovery, and `3s` auto-reconnect + Wear OS `TRANSPORT_WIFI` keep-alive.
  - Added the **Link Readiness Card** (Battery Unrestricted, Notifications Allowed, Accessibility Control) with one-tap settings shortcuts.
- **Symmetric Tandem Bluetooth Bridge (`Watch ↔ Phone ↔ BT TV`):**
  - **Watch → Phone → BT TV** and **Phone → Watch → BT TV**: Bluetooth HID and Companion Link now run concurrently. Both devices co-control the connected Bluetooth TV/PC simultaneously via `TandemInputArbiter` (merging held buttons and 6KRO keys per origin) and automatically fall back to Local OS control the instant Bluetooth disconnects.
  - Added US-QWERTY `HidAsciiKeymap` + serialized `12ms` `commitText` keystroke queuing so swipe typing and voice dictation work smoothly over Bluetooth TVs.
- **Scoped Disconnects & Live Tandem HUD:**
  - Lobby features a persistent **Companion Link Card** above the **Bluetooth Hosts List**; Pause Menu and persistent notification display live Tandem badges (`BT · TV + Watch Tandem` / `Tandem · TV via Watch`) and scoped **`Drop TV (Keep Companion Link)`**, **`Exit Pad (Keep Link Alive)`**, **`Drop Remote TV`**, and **`Disconnect All`** buttons.

---

## 📦 Recent Patch History

### Version 0.0.1.006 (Build #6)
- **Task-Swipe-Proof Wi-Fi Host, 2-Minute Sleep Default & Wireless Watch Installer:** Persisted Wi-Fi Host Mode across Recents swipes, added 5s/12s heartbeat auto-reconnect, lowered default idle sleep to 2 minutes without brightness flash, added Wear `TRANSPORT_WIFI` + Linked Devices deduplication, and added PC-free Wireless Debugging watch installation (`direct` flavor).

### Version 0.0.1.005 (Build #5)
- **Idle-First Lobby, 10 Custom Keyboard Themes, IME Backspace Fix & Wi-Fi App Link:** Removed background Bluetooth auto-registration, added audio/peripheral filtering, remapped soft keyboard action to Backspace with a docked companion strip, added 10 custom keyboard themes + 0-nit Stealth Sleep, and introduced Android-to-Android Wi-Fi App Link.

### Version 0.0.1.004 (Build #4)
- **Dual-Repo Direct Auto-Updater & Hardened Watch Relay:** Added `ETag` conditional update checks (`HTTP 304`), `/releases` fallback, SHA-256 certificate verification before `PackageInstaller`, and an adaptive Patch Notes & Update Progress modal.

---

## 📲 Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.007.apk](apk/PocketWristControl-direct-v0.0.1.007.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer ADB)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone and tap **Install to Watch (Wireless Debugging)** on the **Watch Install & Updates** card to pair with the 6-digit PIN and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.007.apk`.)*
3. For future updates, install the newer `direct` APK on your phone and tap **Send this app** on the **Watch Install & Updates** card.
