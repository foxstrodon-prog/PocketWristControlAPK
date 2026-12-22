# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.014`):** [PocketWristControl-direct-v0.0.1.014.apk](apk/PocketWristControl-direct-v0.0.1.014.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)

---

## 🚀 What's New in Version 0.0.1.014 (Build #14)

- Kept **Start Control** locked until system Bluetooth is confirmed on, ranked up to 3 primary suggestions ahead of **Other BT Devices (N)**, and added Bluetooth/Wi-Fi, mouse, and keyboard icons to device buttons across phone and watch layouts.
- Un-nested linked Wi-Fi devices directly onto the Home screen, moved setup instructions into **Set Up Wi-Fi Link**, and added a bottom **Disconnect Phone Control** / **Disconnect Watch Control** action that cleanly releases the Bluetooth keyboard role so the phone soft keyboard stays available.
- Moved **Settings** to the bottom on watches and placed **Exit Companion** right under **Open keyboard** in the active pad menu while preserving active sessions.

### Version 0.0.1.013 (Build #13)

- Wrapped keyboard choice pills cleanly at large font scales and widened round watch insets.
- Reduced touch-routing and ASCII keymap overhead for smoother cursor and keyboard response.
- Streamlined settings controls and hardened wireless watch-pairing handshake coverage.

### Version 0.0.1.012 (Build #12)

- Optimized intro graphics and keyboard canvas rendering for smoother 60/120Hz responsiveness.
- Improved Bluetooth HID lifecycle handling, wake-lock cleanup, and Wi-Fi Companion Link session reliability.
- Refined settings synchronization, Compose lifecycle state stability, and unit test coverage across core services.

### Version 0.0.1.011 (Build #11)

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

## 📲 Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.014.apk](apk/PocketWristControl-direct-v0.0.1.014.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer ADB)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **Settings → Connections & Device Tools**, and tap **Install to Watch (Wireless Debugging)** to pair with the 6-digit PIN and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.014.apk`.)*
3. For future updates, install the newer `direct` APK on your phone and tap **Send this app** on the **Watch Install & Updates** card in Settings.
