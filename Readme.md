# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.018`):** [PocketWristControl-direct-v0.0.1.018.apk](apk/PocketWristControl-direct-v0.0.1.018.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)

---

## What's New in Version 0.0.1.018 (Build #18)

- **Persistent Wi-Fi Reachability & Recovery:** Devices stay controllable after disconnecting when **Make this device controllable** is on, with automatic Wi-Fi recovery and a **Stop remote access** button.
- **Black + Cyan Palette, Vector Icons & Slim Menus:** Switched to `#161616` surfaces on `#000000` with `#4FC3F7` cyan accents, rounded outline vector icons, slim touching-row menus with info toggles, and a new Home with a hero card for your last-used device.
- **Notification Swipe-Down Lock, Pairing Name Fit & Round Scrolling:** Added the phone **Block notification swipe-down** toggle, auto-fitting pairing adapter names without ellipsis on round watches, and full-display edge-aware round scrolling.

### Version 0.0.1.017 (Build #17)

- Reorganized Settings and Companion menus with collapsible **Connection and device tools**, **Trackpad and scroll**, and **Keyboard** dropdowns, centered section headings, left-justified pill rows, and inline Accessibility status notes.
- Added a 5-key Companion quick-input deck (**Enter**, **Backspace**, **Space**, **Microphone**, **Close**) for fast mouse-and-voice control with one-tap soft keyboard backup, plus Global pointer speed multiplier, thin speed sliders, and a 7-step idle keep-awake slider (`30s`–`300s` + `INF.`).
- Streamlined `<` phone back header, watch swipe-to-go-back and single-tap watch button return to trackpad, and direct pure-black Wear OS Tile shortcuts into Companion control or Settings.

### Version 0.0.1.016 (Build #16)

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

---

## Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.018.apk](apk/PocketWristControl-direct-v0.0.1.018.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer Wireless Debugging)
1. Enable **Developer options → Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **Settings → Updates & About → Install on Watch via Wireless Debugging**, pair with the 6-digit PIN, and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.018.apk`.)*
