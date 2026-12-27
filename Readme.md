# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.020`):** [PocketWristControl-direct-v0.0.1.020.apk](apk/PocketWristControl-direct-v0.0.1.020.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)

---

## What's New in Version 0.0.1.020 (Build #20)

- Host Wi-Fi Pairing PIN Display: New Wi-Fi pairing requests now show the 4-digit PIN directly on the host above Approve and Decline in Settings → Wi-Fi Devices (with digit-by-digit screen reader announcement), so new phones and watches can pair using the PIN or Approve.
- Session-Wide Pairing PIN Limit: Wrong pairing PIN guesses are now limited to 5 across incoming connections per hosting session. After 5 wrong PINs, PIN pairing locks and hides the PIN until pairing succeeds via Approve or Make this device controllable is turned off and back on, while already-paired trusted devices continue reconnecting normally.
- Wi-Fi Hosting Reliability: Improved non-blocking Wi-Fi server startup retry handling and removed unused legacy screen code.

### Version 0.0.1.019 (Build #19)

- Simpler Home with a single Settings button and Bluetooth devices always listed above Wi-Fi, plus always-visible menu row descriptions, round slider handles, and wider pills on round watches.
- Automatic rotation handling that keeps the remote pointer in place and re-fits the trackpad without stuck buttons, plus a watch bezel scroll toggle, customizable two-finger swipes, and Recents, Notifications, and Quick Settings actions (both linked devices need this version for system actions).
- Added experimental on-screen mouse buttons on phones (available in Settings and the Companion menu, placeable at top or bottom, with middle click opening Recents on controlled Android devices), unified dialog layouts, a visual two-column keyboard style gallery, and a refreshed pure-black widget and Wear OS Tile.

### Version 0.0.1.018 (Build #18)

- Devices stay controllable over Wi-Fi after disconnecting whenever **Make this device controllable** is enabled, with automatic Wi-Fi recovery and a **Stop remote access** button.
- Redesigned Home with a hero card for your last-used device, slim menus in a black + cyan palette (`#161616` on `#000000`, `#4FC3F7` accents), and rounded outline vector icons.
- Added **Block notification swipe-down** toggle on phones, full pairing name fitting without ellipsis on round watches, and full-screen edge-aware round watch scrolling.

### Version 0.0.1.017 (Build #17)

- Reorganized Settings and Companion menus with collapsible **Connection and device tools**, **Trackpad and scroll**, and **Keyboard** dropdowns, centered section headings, left-justified pill rows, and inline Accessibility status notes.
- Added a 5-key Companion quick-input deck (**Enter**, **Backspace**, **Space**, **Microphone**, **Close**) for fast mouse-and-voice control with one-tap soft keyboard backup, plus Global pointer speed multiplier, thin speed sliders, and a 7-step idle keep-awake slider (`30s`–`300s` + `INF.`).
- Streamlined `<` phone back header, watch swipe-to-go-back and single-tap watch button return to trackpad, and direct pure-black Wear OS Tile shortcuts into Companion control or Settings.

### Version 0.0.1.016 (Build #16)

- Added independent horizontal (X) and vertical (Y) pointer speed sliders so tall phone screens match wide displays naturally.
- Added optional desktop cursor glide (flick-release momentum) and cursor acceleration toggles for a customizable desktop feel.
- Refined the Settings menu with centered labels, underlined section headers, grouped **Wi-Fi Devices** (**Auto Wi-Fi IP Connect** and **Manual Wi-Fi IP Connect**), clearer Accessibility footnotes, and streamlined **Watch Installation** (**Install / Repair via Wireless Debugging**).

---

## Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.020.apk](apk/PocketWristControl-direct-v0.0.1.020.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer Wireless Debugging)
1. Enable **Developer options → Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **Settings → Updates & About → Install on Watch via Wireless Debugging**, pair with the 6-digit PIN, and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.020.apk`.)*
