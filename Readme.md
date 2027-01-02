# Pocket & Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket & Wrist Control**! One app that installs as *Pocket Control* on your Android **phone** and *Wrist Control* on your **watch**, turning either device into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.023` — Free on GitHub):** [PocketWristControl-direct-v0.0.1.023.apk](apk/PocketWristControl-direct-v0.0.1.023.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)
- **Google Play Pricing ($4.99):** Available as a **$4.99** one-time purchase on Google Play (phone + Wear OS) with no ads, no in-app purchases, and no subscriptions. The GitHub direct APK remains **free**.
- **Join Closed Testing (Everyone Welcome):** Anyone is welcome to join our Google Group to test Google Play builds on phone and watch: [**Foxstrodon Android App Testers**](https://groups.google.com/g/foxstrodonclosedtesting).

---

## What's New in Version 0.0.1.023 (Build #23)

- One Public Product Name: Uses Pocket & Wrist Control in public titles and the Accessibility service name (installed apps stay Pocket Control on phones and Wrist Control on watches).
- Android 17 Local Network Access: On Android 17 and newer, Wi-Fi control asks for local network access (Allow local network in Settings → Wi-Fi Devices). Bluetooth control works without it.
- Quick Menu on Phone & Watch: Renamed the quick tools ring to Quick Menu everywhere, replaced the phone keyboard bar with two rows of 6 buttons (one row of 12 in landscape) with fixed Microphone and Close, updated the watch ring order (12 buttons, or 10 on small watches with Ctrl and Tab moved into PC Tools), added System keyboard and PC Tools, and kept the Quick Menu open while moving the pointer.
- Watch Controls & Notification Swipe Block: Added Quick Menu Cursor Speed (2.5× default), Show Quick Menu button and Quick Menu button brightness (50% default, up to 100%), watch Back/side button opening the Quick Menu, and the watch Block notification swipe-down switch (on devices that allow screen pinning).
- Simpler Session Menu & Home Example: Moved Show tips first, combined Exit Companion and Disconnect & exit into one Disconnect row (returning to Home even when Persistent connection is on), removed Open keyboard, and updated the Home example picture to show a phone on top, then a TV and a tablet.
- Optional Wi-Fi Control (Bluetooth-First Start): New installs start with Bluetooth only. Turn on Wi-Fi control at the top of Settings to link Android devices over local Wi-Fi or a hotspot (existing Wi-Fi users updating from an older version keep Wi-Fi control on). Guided setup asks only for the steps this device needs, and Home, the widget, and the watch Tile show one attention row when Wi-Fi or setup needs attention.
- Optional HD Wi-Fi Mouse & Mouse Mode Labels: On phones and tablets, an optional HD Wi-Fi Mouse uses a one-time Wireless debugging pairing on the controlled device (no computer or extra app) to provide Android's own mouse cursor with real clicks, right-click, middle-click, hover, drag, and scroll—even over your phone's hotspot. It is optional, requires Wireless debugging (and USB debugging on to stay active if Wireless debugging is turned off), and some devices refuse it; Standard Wi-Fi Mouse stays as the automatic backup whenever Accessibility Control is on. Both the 2-line connected popup and the session menu now show Bluetooth Mouse, Standard Wi-Fi Mouse, or HD Wi-Fi Mouse.
- Smoother Wi-Fi Scrolling & Faster Watch Link: Fixed Standard Wi-Fi Mouse dropping scroll movement during an active swipe, and reduced watch-to-phone Wi-Fi mouse delay.
- Settings Pages & Shared Styling: Settings is now a short list of coloured icon group pages (each opens its own page, and the Companion session menu reuses the same pages) with unified pure-black colours, black text and icons on blue fills and coloured circles, round level controls for speeds, brightness, and sensitivity, a Show HD Wi-Fi Mouse alert toggle, and a dedicated HD Wi-Fi Mouse setup sub-page.
- All Devices on Home: Home shows up to 7 saved devices of any type and adds an All devices row whenever more devices do not fit, keeps unused paired Bluetooth devices reachable under Saved, and moves Disconnect onto Home hold and menu controls.
- New Quick Menu Ring with Disconnect: Watches show a fixed-order ring of grey keys (12 keys, or 10 on small watches) with fixed Close at 12 o'clock and press-and-hold Disconnect one spot left of Close. Phones match with Backspace right of Space and no Disconnect key. Added active and locked key states, an in-place ring editor with More options, PC Tools and Function keys as rings, and refreshed Volume and Media screens.
- Where Tab and Shift+Enter Went: Shift+Enter moved to PC Tools on both phone and watch, and Ctrl and Tab also moved to PC Tools on small watches (a 3-finger hold still opens the Settings menu). PC Tools now opens on Android over Wi-Fi with Tab and Esc active and the other keys dimmed.
- Watch Gestures & Two-Finger Fix: Added a watch-only Settings → Gestures page (Bezel, Touch, and Motion sections) with Two-finger tap, Pinch in, Pinch out, optional wrist motion gestures (Flick in, Flick out, Twist, Shake) with Sensitivity, and an isolated Try it area. Existing users keep Scroll on two-finger swipes while new installs start at None. Fixed resting-finger tap right-click and two-finger scroll outside text highlighting on both phone and watch.

### Version 0.0.1.022 (Build #22)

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

---

## Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.023.apk](apk/PocketWristControl-direct-v0.0.1.023.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer Wireless Debugging)
1. Enable **Developer options → Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **Settings → Updates & About → Install on Watch via Wireless Debugging**, pair with the 6-digit PIN, and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.023.apk`.)*
