<p align="center">
  <img src="./logo.svg" alt="DSG KeyGen Logo" width="128" height="128" />
</p>

<h1 align="center">DSG KeyGen</h1>

<p align="center">
  <strong>Offline-first Android voice &amp; typing keyboard built for fast Hinglish and English.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-3.0.1-1D3AC8?style=flat-square" alt="Version 3.0.1" />
  <img src="https://img.shields.io/badge/Android-9.0%2B%20(API%2028%2B)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 9.0+" />
  <img src="https://img.shields.io/badge/ABI-arm64--v8a-1E293B?style=flat-square" alt="arm64-v8a" />
  <img src="https://img.shields.io/badge/Privacy-Offline--First-16A34A?style=flat-square" alt="Offline-First" />
</p>

<p align="center">
  <a href="https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/app-debug.apk">
    <img src="https://img.shields.io/badge/Download%20APK-v3.0.1%20(121.5%20MB)-1D3AC8?style=for-the-badge&logo=android&logoColor=white" alt="Download DSG KeyGen APK" />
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

### Voice Dictation · Emoji Search · 24h Smart Clipboard
<p align="center">
  <img src="./preview-row-2.jpg" alt="DSG KeyGen Voice Dictation, Emoji Search, and 24h Smart Clipboard" width="100%" />
</p>

### Test Lab · Clipboard Manager · Dark Theme
<p align="center">
  <img src="./preview-row-3.jpg" alt="DSG KeyGen Test Lab, Clipboard Manager, and Dark Theme" width="100%" />
</p>

---

## Overview

**DSG KeyGen** is a privacy-first Android keyboard combining an **on-device Whisper voice engine** for Roman Hinglish dictation with a fast, accurate English/Hinglish keyboard, a built-in **Test Lab**, a **24-hour Smart Clipboard**, top-bar **Emoji Search**, **6 customizable themes**, and a frosted-glass bottom navigation bar.

> **Offline-First — Private by Design:** Voice transcription, dictionary learning, spell correction, emoji suggestions, and clipboard history all run 100% locally on your device. Nothing you type, say, or copy is ever sent to any server. Network access is used **only** when checking for app updates or downloading the optional larger voice model from GitHub Releases.

---

## Features

- **Offline Hinglish Voice Dictation**
  - **Oriserve Swift · Base (Q5_1, 57 MB)** is **bundled inside the app** and works offline right after install (protected from accidental deletion).
  - Optional **Oriserve Apex · Turbo (Q5_1, 595 MB)** download from GitHub (`models-v2`) with pause/resume support and a delete confirmation dialog.
  - **Silero neural VAD**, **Smart punctuation**, and **Spoken punctuation** are always ON for clean speech detection and natural punctuation.
  - **Manual-stop recording** with a soft glowing voice orb that responds to speech and a clean timer (no clutter labels while talking).
  - After stopping, see the recognized text and speed right on the keyboard — tap **Improve → Apply** to re-run the clip on Apex Turbo and replace only if it looks better.
  - **Multi-step Undo / Redo:** stepping back after applying an Apex improvement restores your previous Swift text instead of clearing everything.

- **Test Lab**
  - Record one clip and compare **Swift Base** and **Apex Turbo** side by side with raw and formatted output plus timing stats.

- **Fast, Accurate English &amp; Hinglish Keyboard**
  - **Multi-touch rollover** and tuned key hit-boxes for fast two-thumb typing.
  - **Smart typo correction** with 20,000+ offline words and live prefix suggestions.
  - **Tap-to-save learned words:** Space and Enter never auto-save typos; manage saved words in **Settings → Learned words**.
  - **Custom trigger words:** add your own special words under **Settings → Custom words** (below Learned words).
  - **Live emoji suggestions:** typing words like *fun* suggests matching emojis in the bar — tapping adds the emoji next to your word without deleting it.
  - **Clipboard** icon moved to the left toolbar slot; **hold Spacebar for 2 seconds** on an empty text box to open Settings (or hold when text is present to Select All).
  - Backspace stops repeating and vibrating as soon as the text box is empty.

- **Emoji Search &amp; 24h Smart Clipboard**
  - Compact **Search emojis** pill right at the top of the emoji panel to search by mood, word, or full Unicode name.
  - **24-hour Smart Clipboard** both inside the keyboard and in its own **Clipboard** app tab: short text cards stay compact, photo/screenshot cards stay taller, and long-pressing pins important items permanently.

- **Modern Companion App &amp; 6 Themes**
  - Redesigned **Home**, **Settings**, and **Test Lab** with a raised frosted-glass 4-tab bar (**Home**, **Test Lab**, **Clipboard**, **Settings**).
  - **3 deep light themes:** Mist Indigo, Lavender, Sage Slate.
  - **3 dark themes:** Abyss Cyan, Midnight, Plum Dark.
  - **Switch keyboard** pill appears cleanly on Home only; Vibration uses a simple **Off / On** toggle.
  - **In-app GitHub Updater** under **Settings → Updates**.

---

## Download &amp; Verify

- **Direct Download:** [app-debug.apk](https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/app-debug.apk)
- **Releases Page:** [github.com/abhijit-108/DSG_KeyGen/releases/latest](https://github.com/abhijit-108/DSG_KeyGen/releases/latest)

| File | Version | Package | ABI | Size | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `app-debug.apk` | `3.0.1` | `com.dsg.keygen` | `arm64-v8a` | `121.5 MB` | `AD6E74B5966AC2C02ACA1C58E8EC94E23BD87091B3D5798A8C7042720F8733C4` |

> **Oriserve Swift · Base (57 MB)** is included right inside the APK. The optional **Oriserve Apex · Turbo (595 MB)** model can be downloaded anytime from **Settings → Voice Model**.

Verify integrity using `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt
```

---

## Quick Setup

1. Install **`app-debug.apk`** (`v3.0.1`) on your Android 9+ (`arm64-v8a`) device.
2. Open **DSG KeyGen** and complete setup on the Home screen:
   - **Enable Keyboard**
   - **Set Default Keyboard**
   - **Allow Microphone Permission** *(for offline voice dictation)*
3. *(Optional)* Open the **Clipboard** tab or keyboard panel and allow screenshot access once to keep newly captured screenshots for 24 hours.

---

## Permissions Used

| Permission | Purpose |
| --- | --- |
| `RECORD_AUDIO` | On-device offline voice dictation |
| `READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE` (API ≤ 32) | Optional capture of recent screenshots into the 24h Clipboard |
| `INTERNET` | **Used only** for checking/downloading updates and the optional Apex voice model from GitHub Releases |
| `REQUEST_INSTALL_PACKAGES` | Opens the Android installer after downloading an update APK from GitHub Releases |

All typing, voice dictation, learned words, custom words, emoji predictions, and clipboard data stay strictly on your device.

---

## Notice

This repository contains the **compiled APK release and documentation**. Source code is not included.
