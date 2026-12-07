# Pocket Control / Wrist Control – Patch Notes & APK Releases

Welcome to **Pocket Control / Wrist Control**! One app that turns an Android **watch** (*Wrist Control*) or **phone** (*Pocket Control*) into a standard Bluetooth **mouse, keyboard, and media remote**—plus a **bidirectional Wi-Fi Device Link & Symmetric Tandem Bluetooth Bridge**.

- **Latest Android APK (`v0.0.1.009`):** [PocketWristControl-direct-v0.0.1.009.apk](apk/PocketWristControl-direct-v0.0.1.009.apk) · [**Download Latest Release**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest)
- **Source Code Repository:** [foxstrodon-prog/PhoneWatchControl](https://github.com/foxstrodon-prog/PhoneWatchControl)

---

## 🚀 What's New in Version 0.0.1.009 (Build #9)

⚡ **Remote Display Wake, Maintainable Device Links, Per-Link Mouse Controls & Multi-Device Stability**
- **Reliable Remote Mouse Display Wake & Keep-Awake:**
  - Touching down on the trackpad after idle wakes a sleeping target device over both **Wi-Fi Device Link** and **Bluetooth HID** (via a net-zero `+1`/`-1` motion pulse).
  - While controlling an Android host over Wi-Fi (`LOCAL_OS`), the remote cursor keeps the target display awake and clears keep-awake on idle fade; touching your local trackpad also prevents dimming until your idle timeout expires.
  - **Pocket-Safe Tandem Bridge:** While bridging `Watch ↔ Phone ↔ BT TV`, remote input never wakes a pocketed bridge phone's screen.
- **Maintainable Saved Links & Live Mouse Gating:**
  - Manage saved **Linked Devices** directly from both the main **Wi-Fi Device Link** card and **Settings → Connections & Device Tools**: **Pause/Resume** a link without unlinking, toggle **Mouse Control** per device live mid-session, **Rename** devices with persistent aliases, **Connect / Disconnect**, or **Unlink**.
  - Added **Allow mouse control on this device** in Settings and **Companion mouse control** in the Pause Menu (plus a `Mouse Off` HUD badge) to mute local cursor injection without disabling System Accessibility or breaking Tandem Bluetooth HID bridging.
- **Multi-Device Contention & Kick-Loop Prevention:**
  - Incoming Wi-Fi connections inspect peer identity before disturbing an active session—rejecting paused links or competing third devices cleanly with automatic reconnect cooldown and deterministic dual-socket tie-breaking.

---

## 📦 Recent Patch History

### Version 0.0.1.008 (Build #8)
- **Redesigned Main Lobby, Anti-Watch-Hijack Guard, Zero Screen Dimming & Round-Watch Polish:** Made Bluetooth HID the primary hero card, grouped Settings into 4 cards, blocked unsolicited watch BT hijacks on phones, removed screen brightness dimming overrides, and rebuilt dialogs for `145dp` round watches.

### Version 0.0.1.007 (Build #7)
- **Unified Brand Icon, Persistent Bidirectional Companion Link & Symmetric Tandem Bluetooth Bridge:** Added unified mobile/watch adaptive icon, full-duplex `TCP 45820` link with one-tap `[Approve]` pairing and RTT badge, symmetric `Watch ↔ Phone ↔ BT TV` simultaneous Tandem co-control (`TandemInputArbiter` + `HidAsciiKeymap`), Link Readiness card, and scoped disconnects.

### Version 0.0.1.006 (Build #6)
- **Task-Swipe-Proof Wi-Fi Host, 2-Minute Idle Default & Wireless Watch Installer:** Persisted Wi-Fi Host Mode across Recents swipes, added heartbeat auto-reconnect, lowered default idle keep-awake timeout to 2 minutes, added Wear `TRANSPORT_WIFI` + Linked Devices deduplication, and added PC-free Wireless Debugging watch installation (`direct` flavor).

---

## 📲 Installation & Watch Setup

### Phone (`Pocket Control`)
1. Download [PocketWristControl-direct-v0.0.1.009.apk](apk/PocketWristControl-direct-v0.0.1.009.apk) from [**Releases**](https://github.com/foxstrodon-prog/PocketWristControlAPK/releases/latest).
2. Allow **Install unknown apps** when prompted and install the APK.
3. Future updates appear automatically on the home screen banner or under **Settings → Updates & About → Check for updates**.

### Watch (`Wrist Control` — PC-Free via Phone or Optional Computer ADB)
1. Enable **Developer options → ADB debugging & Wireless debugging** on your Wear OS watch (on the same Wi-Fi network as your phone).
2. Open **Pocket Control** on your phone, open **Settings → Connections & Device Tools**, and tap **Install to Watch (Wireless Debugging)** to pair with the 6-digit PIN and install automatically—**no computer required**. *(Alternatively, install via `adb pair` / `adb connect` / `adb install -r PocketWristControl-direct-v0.0.1.009.apk`.)*
3. For future updates, install the newer `direct` APK on your phone and tap **Send this app** on the **Watch Install & Updates** card in Settings.
