<p align="center">
  <img src="./logo.svg" alt="DSG KeyGen Logo" width="128" height="128" />
</p>

<h1 align="center">DSG KeyGen</h1>

<p align="center">
  <strong>Private, offline-first Android voice &amp; typing keyboard built for fast Hinglish and English.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-3.1.0-1D3AC8?style=flat-square" alt="Version 3.1.0" />
  <img src="https://img.shields.io/badge/Android-9.0%2B%20(API%2028%2B)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 9.0+" />
  <img src="https://img.shields.io/badge/ABI-arm64--v8a-1E293B?style=flat-square" alt="arm64-v8a" />
  <img src="https://img.shields.io/badge/Privacy-Offline--First-16A34A?style=flat-square" alt="Offline-First" />
</p>

<p align="center">
  <a href="https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSG-KeyGen-v3.1.0.apk">
    <img src="https://img.shields.io/badge/Standard%20APK-v3.1.0%20(13.6%20MB)-1D3AC8?style=for-the-badge&logo=android&logoColor=white" alt="Download Standard APK" />
  </a>
  &nbsp;
  <a href="https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSG-KeyGen-v3.1.0_offline-only.apk">
    <img src="https://img.shields.io/badge/Offline--Only%20APK-v3.1.0%20(608.6%20MB)-16A34A?style=for-the-badge&logo=android&logoColor=white" alt="Download Offline-Only APK" />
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

Available in **two editions** from every release:
- **Standard Edition (`DSG-KeyGen-v3.1.0.apk`, 13.6 MB):** Lightweight APK with built-in GitHub updates. Downloads the **Oriserve Apex · Turbo** voice model once on demand and runs offline afterward.
- **Offline-Only Edition (`DSG-KeyGen-v3.1.0_offline-only.apk`, 608.6 MB):** Bundles the **Oriserve Apex · Turbo** voice model directly inside the APK. **Zero `INTERNET` permission, zero update checks** — completely offline, private, and self-contained from first launch.

> **Private by Design:** Voice transcription, dictionary learning, spell correction, emoji suggestions, and clipboard history all run 100% locally on your device. Nothing you type, say, or copy is ever sent to any server. In the **Offline-Only Edition**, Android internet access is removed entirely at the manifest level.

---

## Features

- **Offline Hinglish Voice Dictation**
  - Powered by **Oriserve Apex · Turbo (`Q5_1`, 595 MB)** as the single flagship offline model for the strongest Hindi and Roman Hinglish accuracy.
  - **Runtime ARM64 SIMD acceleration** and smart high-frequency core selection for significantly faster transcription without losing quality.
  - **Reliable short-clip recognition:** Speaking for 2–3 seconds transcribes cleanly without false "No speech" drops or repetition loops.
  - **Silero neural VAD**, **Smart punctuation**, and **Spoken punctuation** are always ON for clean speech detection and natural punctuation.
  - **Clean raw mic audio:** Extra noise-suppression and AI denoiser layers were removed after real-device testing proved raw mic audio delivers clearer Hindi/Hinglish recognition.
  - **Manual-stop recording** with a glowing voice orb, clean timer, and a minimal stop-to-text speed readout (total time + model time + RTF).

- **Test Lab**
  - Record a clip and test **Oriserve Apex · Turbo** directly with raw and formatted output, noise floor, SNR, peak stats, and timing readout.

- **Fast, Accurate English &amp; Hinglish Keyboard**
  - **45,000+ offline words**, common chat contractions (`don't`, `can't`, `I'm`, `you're`), and natural next-word predictions (with proper capitalization for `I`, `I'm`, `I've`, `I'll`, `I'd`).
  - **Smarter prefix &amp; context suggestions:** Typing prefixes like `accu` immediately brings up `accuracy`, `accurate`, `accused`, and `accurately`.
  - **Private personal frequency boost:** Boosts the everyday words you type most without cluttering **Settings → Learned words**.
  - **Tap-to-save learned words &amp; custom words:** Space and Enter never auto-save typos; manage saved words in **Settings → Learned words** and **Settings → Custom words**.
  - **Instant suggestion tap feel:** Snappy press feedback with zero sluggish ripple delay, plus smarter `a`/`an` grammar hints and safe auto-correct on Space.
  - **Safer typing &amp; Spacebar:** Tapping Space while text is selected (including after holding Space to Select All) never wipes your text — only **Backspace** deletes selected text. Wider Spacebar, extended outer edge hit zones (`A`/`L`), safer thumb-roll handling, and reliable Shift toggle-off behavior.
  - **Gboard-style big numpad (`?123`):** Stacked `+ - * /` operator strip, large `1–9` grid, `!?#` / `12/34` symbol navigation, and `ABC` return key.
  - **Live emoji suggestions** and smart clipboard bar behavior (only fills the top bar when the field is empty so predictions stay visible while typing).
  - **Hold Spacebar** on an empty text box to open Settings, or hold when text is present to Select All.

- **Emoji Search &amp; 24h Smart Clipboard**
  - Compact **Search emojis** pill right at the top of the emoji panel to search by mood, word, or full Unicode name.
  - **24-hour Smart Clipboard** both inside the keyboard and in its own **Clipboard** app tab: short text cards stay compact, photo/screenshot cards stay taller, and long-pressing pins important items permanently.

- **Modern Companion App, Updates Screen &amp; 6 Themes**
  - Redesigned **Home**, **Settings**, and **Test Lab** with a raised frosted-glass 4-tab bar (**Home**, **Test Lab**, **Clipboard**, **Settings**).
  - Proper **Back button navigation** inside Settings (returns to the Settings list and then Home instead of exiting the app).
  - **Redesigned Updates screen** *(Standard Edition)*: side-by-side **Installed | Latest** version card, centered status message, **`Check again`** button, top-right **`GitHub ›`** link, and compact expandable release cards with APK size chips.
  - **Offline-Only Edition** removes the Updates screen and all network checks entirely, showing `Edition: v3.1.0 · Offline · No Internet`.
  - **3 deep light themes:** Mist Indigo, Lavender, Sage Slate.
  - **3 dark themes:** Abyss Cyan, Midnight, Plum Dark.

---

## Download &amp; Verify

- **Standard Edition (13.6 MB):** [DSG-KeyGen-v3.1.0.apk](https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSG-KeyGen-v3.1.0.apk)
- **Offline-Only Edition (608.6 MB):** [DSG-KeyGen-v3.1.0_offline-only.apk](https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSG-KeyGen-v3.1.0_offline-only.apk)
- **Releases Page:** [github.com/abhijit-108/DSG_KeyGen/releases/latest](https://github.com/abhijit-108/DSG_KeyGen/releases/latest)

| File | Edition | Version | Package | ABI | Size | SHA-256 |
| --- | --- | --- | --- | --- | --- | --- |
| `DSG-KeyGen-v3.1.0.apk` | Standard (auto-updates) | `3.1.0` | `com.dsg.keygen` | `arm64-v8a` | `13.59 MB` | `73bf1523566c7cf560f0ff234f0f04ebaadd2a1b945502222959b0f515b6e6a9` |
| `DSG-KeyGen-v3.1.0_offline-only.apk` | Offline-Only (model bundled, no internet) | `3.1.0` | `com.dsg.keygen` | `arm64-v8a` | `608.63 MB` | `28b8f82555ad78a572dac99af539519b938a6983063c7b709cbd8d2d180a700b` |

> Both APKs share the same package (`com.dsg.keygen`). Choose **one**: the lightweight Standard APK for in-app updates, or the Offline-Only APK for zero-internet, self-contained use.

---

## Quick Setup

1. Install your chosen APK (`v3.1.0`) on your Android 9+ (`arm64-v8a`) device.
2. Open **DSG KeyGen** and complete setup on the Home screen:
   - **Enable Keyboard**
   - **Set Default Keyboard**
   - **Allow Microphone Permission** *(for offline voice dictation)*
   - *(Standard Edition only)* Download **Oriserve Apex · Turbo (595 MB)** once from **Settings → Voice Model**. *(Offline-Only already has it built in.)*
3. *(Optional)* Open the **Clipboard** tab or keyboard panel and allow screenshot access once to keep newly captured screenshots for 24 hours.

---

## Permissions Used

| Permission | Standard Edition | Offline-Only Edition | Purpose |
| --- | :---: | :---: | --- |
| `RECORD_AUDIO` | Yes | Yes | On-device offline voice dictation |
| `READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE` (API ≤ 32) | Yes | Yes | Optional capture of recent screenshots into the 24h Clipboard |
| `INTERNET` | Yes | **Removed** | **Used only** for checking/downloading updates and the Apex voice model from GitHub Releases |
| `REQUEST_INSTALL_PACKAGES` | Yes | **Removed** | Opens the Android installer after downloading an update APK from GitHub Releases |

All typing, voice dictation, learned words, custom words, emoji predictions, and clipboard data stay strictly on your device.

---

## Notice

This repository contains the **compiled APK releases and documentation**. Source code is not included.
