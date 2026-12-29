# Pocket & Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket & Wrist Control**! One app that installs as *Pocket Control* on your Android **phone** and *Wrist Control* on your **watch**, turning either device into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.022` — Free on GitHub):** [PocketWristControl-direct-v0.0.1.022.apk](apk/PocketWristControl-direct-v0.0.1.022.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)
- **Google Play Pricing ($4.99):** Available as a **$4.99** one-time purchase on Google Play (phone + Wear OS) with no ads, no in-app purchases, and no subscriptions. The GitHub direct APK remains **free**.
- **Join Closed Testing (Everyone Welcome):** Anyone is welcome to join our Google Group to test Google Play builds on phone and watch: [**Foxstrodon Android App Testers**](https://groups.google.com/g/foxstrodonclosedtesting).

---

## What's New in Version 0.0.1.022 (Build #22)

*(Includes all v0.0.1.021 changes listed below, which did not ship separately.)*

- Incoming Connection Alerts & App-Wide Pairing Approval: When a paired device starts controlling this one over Wi-Fi, a temporary top banner appears on Home and Settings (never over the control surface), and a high-importance pop-up alert appears when outside those screens or when the app is closed. Incoming Wi-Fi pairing requests now show the approval dialog over every screen (including the control surface) with a locked warning after 5 wrong PINs.
- Finish Setup List & Status Refresh: Unfinished hosting steps (Make this device controllable, Accessibility Control, Battery, and Notifications) stay in the open with cyan marker dots under Connection and device tools until completed, then fold away smoothly. Added a Remote control only switch (on by default on watches, off on phones; restored by Restore default settings). Battery, Accessibility, and Notifications refresh automatically on return, with safe watch settings fallback guidance and safer watch slider dragging near the left edge.
- Simpler Notification & Swipe-Away Persistence: The active notification now shows a single Disconnect All button that ends sessions in both directions without turning off Make this device controllable. On Android 13 and newer, swiping the notification away keeps it hidden for the running process until you reopen the app or disconnect from the companion and start a new session.
- Customizable Quick Tools Ring (Horseshoe) & Stages: Replaced the floating keyboard bar, custom 10-style keyboard, and session menu media/volume rows with a clean quick tools ring around the bezel on watches and around the control pad on phones (with a corner microphone button on phones and a settings cog inside the ring). Includes modifiers (Shift, Ctrl, Alt, Super), Enter, Shift+Enter, Task manager, Print Screen, and center stages for Volume (with bezel volume on watches), Media, and Function keys, plus a Quick tools editor (hold any tool or open from Settings → Keyboard) to swap and reorder slots.
- Voice Typing Flow & Wireless Watch Installer Guidance: Voice typing now opens the system keyboard to fix text (showing an Adds or deletes at end hint), and closing that opens the quick tools ring. Improved system keyboard clearance and watch tip sizing, and added keep-awake guidance and recovery steps (keeping IP and port filled in for Try again) in the wireless watch installer.

### Version 0.0.1.021 (Build #21)

- Easier First Start & Bluetooth Access: Added an Allow Bluetooth row on Home and in Settings when Bluetooth is on without permission (prompting only when tapped, never unprompted at launch), refreshing paired devices right after permission is granted, and starting Bluetooth automatically from Pair new Bluetooth device.
- Connected Devices First & Own Bluetooth Name: Home, the phone widget, and the watch Tile now put currently connected Bluetooth devices at the top (active session first, then the paired phone on a watch), followed by pinned and recently used devices, with a single-device fallback (paired phone first on a watch) for new users. Devices keep their own Bluetooth name by default (Show as app name while active stays off by default, explains its behavior, and restores the original name immediately when turned off mid-session).
- Restore Default Settings: Added a Restore default settings button in Settings directly above Patch Notes with a confirmation dialog that resets switches, choices, and sliders to their defaults while keeping saved devices, pins, pairings, and Make this device controllable untouched.
- Use Bluetooth Mouse in Wi-Fi Sessions: Added a Use Bluetooth mouse row in the Wi-Fi session menu (with a device picker when multiple paired phones or tablets are available) to release held input, close the Wi-Fi control session while leaving Wi-Fi hosting unchanged, and switch to a native Bluetooth mouse—ideal for game streaming apps so only one cursor appears.

### Version 0.0.1.020 (Build #20)

- Host Wi-Fi Pairing PIN Display: New Wi-Fi pairing requests now show the 4-digit PIN directly on the host above Approve and Decline in Settings → Wi-Fi Devices (with digit-by-digit screen reader announcement), so new phones and watches can pair using the PIN or Approve.
- Session-Wide Pairing PIN Limit: Wrong pairing PIN guesses are now limited to 5 across incoming connections per hosting session. After 5 wrong PINs, PIN pairing locks and hides the PIN until pairing succeeds via Approve or Make this device controllable is turned off and back on, while already-paired trusted devices continue reconnecting normally.
- Wi-Fi Hosting Reliability: Improved non-blocking Wi-Fi server startup retry handling and removed unused legacy screen code.

### Version 0.0.1.019 (Build #19)

- Simpler Home, Clearer Rows & Wider Watch Pills: Kept a single Settings button in the Home header, listed Bluetooth devices above Wi-Fi on phone and watch, showed menu row descriptions directly under titles, dropped extra navigation arrows, switched to round slider handles, and widened pills on round watches.
- Rotation Handling, Watch Gestures & System Actions: Added automatic rotation handling (keeping the remote pointer in place and re-fitting the trackpad without stuck buttons), a watch bezel scroll toggle, customizable two-finger swipes, and Recents, Notifications, and Quick Settings actions (both linked devices need this version for system actions).
- Experimental Mouse Buttons, Unified Dialogs, Keyboard Gallery & Refreshed Surfaces: Added experimental on-screen mouse buttons on phones (available in Settings and the Companion menu, placeable at top or bottom, with middle click opening Recents on controlled Android devices), unified dialog layouts, a visual two-column keyboard style gallery, and a refreshed pure-black widget and Wear OS Tile.

### Version 0.0.1.018 (Build #18)

- Devices stay controllable over Wi-Fi after disconnecting whenever **Make this device controllable** is enabled, with automatic Wi-Fi recovery.
- Redesigned Home with a hero card for your last-used device, slim menus in a black + cyan palette (`#161616` on `#000000`, `#4FC3F7` accents), and rounded outline vector icons.
- Added **Block notification swipe-down** toggle on phones, full pairing name fitting without ellipsis on round watches, and full-display edge-aware round scrolling.

---

## Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.022.apk](apk/PocketWristControl-direct-v0.0.1.022.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer Wireless Debugging)
1. Enable **Developer options → Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **Settings → Updates & About → Install on Watch via Wireless Debugging**, pair with the 6-digit PIN, and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.022.apk`.)*
