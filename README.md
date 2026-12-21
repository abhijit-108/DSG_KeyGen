<p align="center">
  <img src="./logo.svg" alt="DSG KeyGen Logo" width="128" height="128" />
</p>

<h1 align="center">DSG KeyGen</h1>

<p align="center">
  <strong>Offline-first Android voice &amp; typing keyboard built for fast Hinglish and English.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-0.1.0-0891B2?style=flat-square" alt="Version 0.1.0" />
  <img src="https://img.shields.io/badge/Android-9.0%2B%20(API%2028%2B)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 9.0+" />
  <img src="https://img.shields.io/badge/ABI-arm64--v8a-1E293B?style=flat-square" alt="arm64-v8a" />
  <img src="https://img.shields.io/badge/Privacy-Offline--First-16A34A?style=flat-square" alt="Offline-First" />
</p>

<p align="center">
  <a href="https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSG-KeyGen-v0.1.0-debug.apk">
    <img src="https://img.shields.io/badge/Download%20APK-v0.1.0%20(230.5%20MB)-0891B2?style=for-the-badge&logo=android&logoColor=white" alt="Download DSG KeyGen APK" />
  </a>
  &nbsp;
  <a href="https://github.com/abhijit-108/DSG_KeyGen/releases/latest">
    <img src="https://img.shields.io/badge/All%20Releases-GitHub-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Releases" />
  </a>
</p>

---

## Preview

### Home · Settings · English / Hinglish Keyboard
<p align="center">
  <img src="./preview-row-1.jpg" alt="DSG KeyGen Home, Settings, and QWERTY Keyboard" width="100%" />
</p>

### Voice Dictation · Emoji Panel · 24h Smart Clipboard
<p align="center">
  <img src="./preview-row-2.jpg" alt="DSG KeyGen Voice Dictation, Emoji Panel, and 24h Smart Clipboard" width="100%" />
</p>

---

## Overview

**DSG KeyGen** is a privacy-first Android keyboard combining an **on-device Whisper voice engine** for Hinglish dictation with a fast, minimal English/Hinglish typing experience, a **24-hour Smart Clipboard**, and automatic **Light / Dark** adaptation.

> **Offline-First — Private by Design:** Voice transcription, dictionary learning, spell correction, and clipboard history all run 100% locally on your device. Nothing you type, say, or copy is ever sent to any server. Network access is used **only** when you manually check for and download updates from GitHub Releases under **Settings → Updates**.

---

## Features

- **Offline Hinglish Voice Dictation**
  - Powered by a bundled on-device **Altslate Small (`Q5_0`)** Whisper model running on CPU (`ARMv8.2 FP16`).
  - Always-on **Smart Punctuation** formats spoken text cleanly with zero added latency.
  - Persistent **Undo** &amp; **Retry** buttons stay visible on the Voice page until you act on them or edit text.
  - **Hold Spacebar for 1.5s** on the Voice page to **Select All** in the active app's text box — wipe a bad dictation with one Backspace.
  - Built-in **Voice Test** card right on the Home screen to test recording speed and accuracy.

- **Smart English &amp; Hinglish QWERTY Keyboard**
  - **English QWERTY opens by default** every time you tap a text box.
  - True **multi-touch rollover** for fast two-thumb typing with off-thread spell-checking.
  - Bundled **20,000+ word** offline frequency dictionary (`English + Hinglish`).
  - Live **prefix autocomplete** as you type (`bu` → `but`, `buy`, `busy`).
  - Built-in **offline fuzzy spell-correction** (catches missing, extra, wrong, and swapped letters like `dangrous` → `dangerous`).
  - **Self-learning personal dictionary:** tap your exact typed word in the middle of the suggestion bar to save it silently; next time it ranks at the top. Manage or delete words under **Settings → Learned Words**.
  - Instant grammar &amp; contraction fixes plus **next-word prediction** after Space.
  - Left-aligned scrollable suggestion bar (up to 5 chips) and spacebar cursor dragging.

- **24-Hour Smart Clipboard**
  - Dedicated 2-column grid panel inside the keyboard.
  - Automatically stores copied text **and** screenshots/images for 24 hours (ignores sensitive/password clips on Android 13+).
  - **Press &amp; hold** any card to **Pin** it permanently (never expires after 24h) or use the top-bar **Pin filter** icon to view pinned items only.
  - Full management screen under **Settings → Clipboard** (Copy, Pin/Unpin, Delete).

- **Adaptive Phone &amp; Tablet Design**
  - **Automatic Light &amp; Dark Mode** across both the dashboard app and every keyboard screen (QWERTY, Voice, Emoji, Clipboard).
  - **Fixed panel height** (`270dp`) across Voice, Emoji, Clipboard, and QWERTY — zero resizing or jumping when switching modes.
  - **Phones:** Full-width docked keyboard.
  - **Tablets:** Automatically floats at phone size with smooth bottom-handle dragging and per-orientation saved position.
  - One-tap **`Switch`** button in both **Home** and **Settings** to toggle quickly between DSG KeyGen and your default keyboard.

- **In-App GitHub Updater**
  - Check for new releases directly from **Settings → Updates**.
  - View the latest GitHub release changelog, download the new APK with a live progress bar, and launch the system installer in-app.

---

## Download &amp; Verify

- **Direct Download:** [DSG-KeyGen-v0.1.0-debug.apk](https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSG-KeyGen-v0.1.0-debug.apk)
- **Releases Page:** [github.com/abhijit-108/DSG_KeyGen/releases/latest](https://github.com/abhijit-108/DSG_KeyGen/releases/latest)

| File | Version | Package | ABI | Size | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `DSG-KeyGen-v0.1.0-debug.apk` | `0.1.0` | `com.dsg.keygen` | `arm64-v8a` | `230.5 MB` | `1D50B53B23AB935C11D1BBECC212EAC5FFFD8A41B495FC9AA2716CC283A9AD25` |

> The APK includes the bundled **~167 MB** offline Whisper model so voice dictation works immediately after installation with no extra downloads.

Verify integrity using `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt
```

---

## Quick Setup

1. Install **`DSG-KeyGen-v0.1.0-debug.apk`** on your Android 9+ (`arm64-v8a`) device.
2. Open **DSG KeyGen** and complete the setup checklist on the Home screen:
   - **Enable Keyboard**
   - **Set Default Keyboard**
   - **Allow Microphone Permission** *(required for offline voice dictation)*
3. *(Optional)* Open the **Clipboard** panel inside the keyboard and tap **Allow screenshots** once to automatically capture newly taken screenshots for 24 hours.

---

## Permissions Used

| Permission | Purpose |
| --- | --- |
| `RECORD_AUDIO` | On-device offline voice dictation |
| `VIBRATE` | Subtle haptic feedback on key presses |
| `READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE` (API ≤ 32) | Optional automatic capture of recent screenshots into the 24h Clipboard |
| `INTERNET` | **Used only** when you check for and download updates from GitHub Releases in **Settings → Updates** |
| `REQUEST_INSTALL_PACKAGES` | Opens the Android installer after downloading an update APK from GitHub Releases |

All typing, voice dictation, learned words, and clipboard data stay strictly on your device.

---

## Notice

This repository contains the **compiled APK release only**. Source code is not included.
