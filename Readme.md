# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus peer-to-peer **Wi-Fi App Link** control between your Android devices.

- **Latest Android APK (`v0.0.1.005`):** [`PocketWristControl-direct-v0.0.1.005.apk`](apk/PocketWristControl-direct-v0.0.1.005.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)
- **Source Code Repository:** [foxstrodon-prog/PhoneWatchControl](https://github.com/foxstrodon-prog/PhoneWatchControl)

---

## What's New in Version 0.0.1.005 (Build #5)

### Zero Background Hijacking, Launch Stability & Safer Bluetooth Lifecycle
- **Idle-First Lobby:** Opening the app no longer auto-registers Bluetooth HID, renames your device's Bluetooth adapter, forces background keep-alive on watches, or auto-connects to paired devices. Bluetooth HID only starts when you choose Bluetooth mode and tap a host.
- **Audio & Peripheral Filtering:** Headphones, earbuds, speakers, wearables, and health/imaging accessories are hidden from the Bluetooth host list by default (with an optional `"Show hidden accessories"` toggle), and phone/watch entries recommend **Wi-Fi App Link** so your watch-phone Bluetooth link stays clear.
- **Strict Teardown:** Turning off Bluetooth, swiping the app away, or leaving the app when persistent mode is off tears down all active Bluetooth HID and Wi-Fi sessions cleanly.
- **Release Stability & Android 17 Discovery Fix:** Switched from partial R8 package-scope shrinking to full R8 optimization (fixing a startup `IllegalAccessError` crash) and guarded `NsdManager` discovery on Android 17+ so silent UDP discovery runs without popping a system picker dialog.

### Soft Keyboard Default, Swipe + Backspace & Caps-Lock Fix
- **Soft Keyboard by Default:** `System` soft keyboard is now the default input mode, paired with a **docked companion action strip** (hold-to-repeat `⌫`, `↵`, `🎤`, `⚙`, and `✕`).
- **IME Backspace Remap & Swipe Deletion Fix:** The soft keyboard's bottom-right action button now sends **Backspace** (instead of Enter/Send) by default without closing the keyboard, and fixed composing-region tracking + `'a'`-seeded phantom buffers allow deleting swiped words cleanly on Gboard and Samsung Keyboard.
- **Custom Keyboard Caps-Lock Fix:** Fixed lowercase letter HID mapping and added live shift/caps-aware keycap rendering so the custom keyboard no longer starts stuck in ALL CAPS.

### 10 Ergonomic Custom Keyboard Styles & Trackpad Upgrades
- **10 Comfortable Themes:** Choose from `OLED Classic`, `Material Pill`, `Nordic Slate`, `Midnight Neon`, `Warm Paper`, `Solarized Dark`, `Emerald Matrix`, `Sunset Coral`, `Watch High-Contrast`, and `Split Ergonomic` (for wide landscape screens) in Settings or the live `🎨 Style` chip.
- **Double-Tap Drag + Multi-Touch Scroll:** Added instant drag latching (`140ms`), **2nd-finger scroll while holding a drag** (keeps left button latched even after the 2nd finger lifts), and **single-finger edge auto-scroll** while dragging.

### 0-Nit Pure-Black AMOLED Stealth Sleep & Universal Settings
- **0-Nit Stealth Sleep:** Toggling **Sleep Trackpad** in the menu dims the screen to `0.001f` over a pure `#000000` AMOLED black overlay while keeping the trackpad live and fading the wake pill after 5 seconds.
- **Universal Settings Access:** Added `⚙ Settings` directly on the Lobby screen and a subtle `⚙` corner pill on the trackpad.

### Peer-to-Peer Wi-Fi App Link (Watch ↔ Phone / Phone ↔ Phone)
- **Controller & Host Receiver Modes:** Connect over LAN, hotspot, or manual IP (`TCP 45820` + dual mDNS/UDP `45821` discovery) using a 4-digit PIN, manual approval, and 256-bit reconnect trust tokens.
- **Accessibility Host Control:** Enables live cursor overlay, drags, scrolling, media/volume control, and focused text input on the target Android device without Bluetooth HID.

---

## Recent Patch History

### Version 0.0.1.004 (Build #4)
- **Dual-Repo Direct Auto-Updater & Hardened Watch Relay:** Added `ETag` conditional update checks (`HTTP 304`), `/releases` fallback, SHA-256 certificate verification before `PackageInstaller`, and an adaptive Patch Notes & Update Progress modal.

### Version 0.0.1.003 (Build #3)
- **Watch Caps Lock, Natural Scroll & Media Keys:** Added a Caps Lock key on the watch keyboard, enabled natural scrolling by default, rewrote the HID media consumer descriptor, added notification shade pinning on phones, and added Wearable relay discovery fallback.

### Version 0.0.1.002 (Build #2)
- **Phone-to-Watch Update Relay:** Added the Wearable Data Layer relay (`direct` flavor) so a phone can send its signed APK directly to a paired Wear OS watch for silent in-place `PackageInstaller` updates (`appops` `REQUEST_INSTALL_PACKAGES`).

---

## Installation & Watch Update Relay

### Phone (`Pocket Control`)
1. Download [`PocketWristControl-direct-v0.0.1.005.apk`](apk/PocketWristControl-direct-v0.0.1.005.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates (`v0.0.1.006+`) appear automatically on the home screen banner or under **Settings → Check for updates**.

### Watch (`Wrist Control` — First-Time ADB Setup)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch.
2. Install once from a computer:
   ```bash
   adb pair <ip>:<pairing-port>
   adb connect <ip>:<port>
   adb install -r PocketWristControl-direct-v0.0.1.005.apk
   adb shell appops set com.foxstrodon.wristcontrol REQUEST_INSTALL_PACKAGES allow
   ```
3. For future updates, install the newer `direct` APK on your phone, open **Pocket Control**, and tap **Send this app** on the **Update your watch** card.
