# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.011`):** [PocketWristControl-direct-v0.0.1.011.apk](apk/PocketWristControl-direct-v0.0.1.011.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)

---

## 🚀 What's New in Version 0.0.1.011 (Build #11)

- Added an in-app Patch Notes viewer in Settings with offline release history.
- Added a full-screen Accessibility disclosure dialog before enabling touch control.
- Added rotary scrolling support for Patch Notes on Wear OS watches.

### Version 0.0.1.010 (Build #10)

🎯 **Precision Companion Clicks, Many-to-One Multi-Device Control & Ergonomic Keyboard**
- **Bluetooth-Grade Companion Pad Clicks & Zero-Offset Pointer:**
  - Ordered discrete-button queue ensures single-tap and double-tap clicks are never swallowed over Wi-Fi Device Link, paired with non-canceling Accessibility tap/drag gestures, cached display bounds, native-speed cursor sensitivity, and hold-to-repeat editing keys (`BACKSPACE`, `DELETE`, `LEFT`, `RIGHT`).
  - Cutout-aware Accessibility overlay renders a `17dp` dark native-style arrow cursor whose tip aligns accurately with tap coordinates across status bars and display cutouts.
- **Directed Multi-Device Fan-In (Up to 4 Controllers) & Mutual Control Lockout:**
  - Link up to **4 simultaneous controllers** to one target (`Phone + Watch -> Tablet`, or `Phone + Watch -> Bridge -> Bluetooth TV/PC`) cleanly across both local OS and Bluetooth HID Tandem modes.
  - Enforces hard mutual-control lockout (`"Controlling this device"` badge and server handshake protection) so two devices never enter a reciprocal control loop, with live **"Controlled by ..."** status and per-controller or **Disconnect All** actions.
- **Ergonomic Phone & Watch Keyboard Overhaul:**
  - Lowered phone QWERTY keys into the lower half (`>= 52%` screen height) below a centered trackpad peephole and top Hero Row (`🎤` Voice, arrows, `⌫ Bksp`), with `FN` reachable in both orientations.
  - Expanded round-watch layout fill (`88%` diameter), symmetric Hero `🎤` / `⌫` flanking the centered peephole, and compact 4-row typing keys in the lower semicircle.

---

## 📦 Recent Patch History

### Version 0.0.1.009 (Build #9)
- **Remote Display Wake, Maintainable Device Links, Per-Link Mouse Controls & Multi-Device Stability:** Added net-zero HID/Wi-Fi display wake & `FLAG_KEEP_SCREEN_ON` cursor guard, live per-link Pause/Resume/Rename/Mouse-Control switches, host `Allow mouse control on this device` toggle, and peer contention guards.

### Version 0.0.1.008 (Build #8)
- **Redesigned Main Lobby, Anti-Watch-Hijack Guard, Zero Screen Dimming & Round-Watch Polish:** Made Bluetooth HID the primary hero card, grouped Settings into 4 cards, blocked unsolicited watch BT hijacks on phones, removed screen brightness dimming overrides, and rebuilt dialogs for `145dp` round watches.

### Version 0.0.1.007 (Build #7)
- **Unified Brand Icon, Persistent Bidirectional Companion Link & Symmetric Tandem Bluetooth Bridge:** Added unified mobile/watch adaptive icon, full-duplex `TCP 45820` link with one-tap `[Approve]` pairing and RTT badge, symmetric `Watch ↔ Phone ↔ BT TV` simultaneous Tandem co-control (`TandemInputArbiter` + `HidAsciiKeymap`), Link Readiness card, and scoped disconnects.

---

## 📲 Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.011.apk](apk/PocketWristControl-direct-v0.0.1.011.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer ADB)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **Settings → Connections & Device Tools**, and tap **Install to Watch (Wireless Debugging)** to pair with the 6-digit PIN and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.010.apk`.)*
3. For future updates, install the newer `direct` APK on your phone and tap **Send this app** on the **Watch Install & Updates** card in Settings.
