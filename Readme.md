# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.016`):** [PocketWristControl-direct-v0.0.1.016.apk](apk/PocketWristControl-direct-v0.0.1.016.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)

---

## What's New in Version 0.0.1.016 (Build #16)

- Added independent horizontal (X) and vertical (Y) pointer speed sliders so tall phone screens match wide displays naturally.
- Added optional desktop cursor glide (flick-release momentum) and cursor acceleration toggles for a customizable desktop feel.
- Refined the Settings menu with centered labels, underlined section headers, grouped **Wi-Fi Devices** (**Auto Wi-Fi IP Connect** and **Manual Wi-Fi IP Connect**), clearer Accessibility footnotes, and streamlined **Watch Installation** (**Install / Repair via Wireless Debugging**).

### Version 0.0.1.015 (Build #15)

- Streamlined the standalone pill Main Menu (up to 8 pills with circular Bluetooth, Wi-Fi, and Settings badges) and unified bullet-pill Settings and Companion menus.
- Added up to 5 Bluetooth and 5 Wi-Fi bookmarks with collapsible recent devices, 1-tap Bluetooth pill connect, save-only Wi-Fi setup, and automatic disconnect outside Companion when persistent mode is off.
- Added a Wear OS quick-connect Tile and phone launcher pill Widget with a 1/3-screen trackpad and instant soft keyboard.

### Version 0.0.1.014 (Build #14)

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

---

## Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.016.apk](apk/PocketWristControl-direct-v0.0.1.016.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer ADB)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **Settings → Watch Installation**, and tap **Install / Repair via Wireless Debugging** to pair with the 6-digit PIN and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.016.apk`.)*
