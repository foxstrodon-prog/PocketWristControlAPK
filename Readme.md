# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.008`):** [PocketWristControl-direct-v0.0.1.008.apk](apk/PocketWristControl-direct-v0.0.1.008.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)
- **Source Code Repository:** [foxstrodon-prog/PhoneWatchControl](https://github.com/foxstrodon-prog/PhoneWatchControl)

---

## 🚀 What's New in Version 0.0.1.008 (Build #8)

🧭 **Redesigned Main Lobby, Anti-Watch-Hijack Guard, Zero Screen Dimming & Round-Watch UI Polish**
- **Bluetooth-First Main Page & 4-Group Settings:**
  - **Bluetooth Mouse & Keyboard** is now front-and-center as the primary 1-tap hero card (with a 1-tap **Turn Off Bluetooth** action while active).
  - **Wi-Fi Device Link & Simultaneous Control** stays collapsed on the main page until expanded or active, with diagnostics, **Link Readiness**, and phone-to-watch setup moved cleanly into the new 4-group **Settings** screen (**Trackpad & Scroll**, **Keyboard**, **Connections & Device Tools**, **Updates & About**).
- **Anti-Watch-Hijack Guard & Watch Wi-Fi Guidance:**
  - Turning on Bluetooth on your phone no longer gets hijacked by an incoming HID connection from a paired watch.
  - On Wear OS watches using Wi-Fi Device Link, a compact watch-only tip recommends disconnecting Bluetooth from the paired phone for full-speed Wi-Fi, with a 1-tap **Bluetooth Settings** button.
- **Normal Brightness Everywhere & Pure-Black Trackpad:**
  - Removed all window brightness dimming and Lockscreen/AOD Sleep Trackpad overrides—every menu, keyboard, and lobby runs at normal system brightness, while the active control surface draws pure `#000000` pixels and releases keep-awake after your configured idle timeout.
- **Round-Watch Dialogs & Button Fit:**
  - Fixed clipped buttons, squeezed rows, and `AlertDialog` cropping on round watches with full-screen watch dialogs and vertically stacked action pairs.

---

## 📦 Recent Patch History

### Version 0.0.1.007 (Build #7)
- **Unified Brand Icon, Persistent Bidirectional Companion Link & Symmetric Tandem Bluetooth Bridge:** Added unified mobile/watch adaptive icon, full-duplex `TCP 45820` link with one-tap `[Approve]` pairing and RTT badge, symmetric `Watch ↔ Phone ↔ BT TV` simultaneous Tandem co-control (`TandemInputArbiter` + `HidAsciiKeymap`), Link Readiness card, and scoped disconnects.

### Version 0.0.1.006 (Build #6)
- **Task-Swipe-Proof Wi-Fi Host, 2-Minute Idle Default & Wireless Watch Installer:** Persisted Wi-Fi Host Mode across Recents swipes, added heartbeat auto-reconnect, lowered default idle keep-awake timeout to 2 minutes, added Wear `TRANSPORT_WIFI` + Linked Devices deduplication, and added PC-free Wireless Debugging watch installation (`direct` flavor).

### Version 0.0.1.005 (Build #5)
- **Idle-First Lobby, 10 Custom Keyboard Themes, IME Backspace Fix & Wi-Fi App Link:** Removed background Bluetooth auto-registration, added audio/peripheral filtering, remapped soft keyboard action to Backspace with a docked companion strip, added 10 custom keyboard themes, and introduced Android-to-Android Wi-Fi App Link.

---

## 📲 Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.008.apk](apk/PocketWristControl-direct-v0.0.1.008.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer ADB)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **⚙ Settings → Connections & Device Tools**, and tap **Install to Watch (Wireless Debugging)** to pair with the 6-digit PIN and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.008.apk`.)*
3. For future updates, install the newer `direct` APK on your phone and tap **Send this app** on the **Watch Install & Updates** card in Settings.
