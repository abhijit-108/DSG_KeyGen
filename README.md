<p align="center">
  <img src="./logo.svg" alt="DSG KeyGen Logo" width="128" height="128" />
</p>

<h1 align="center">DSG KeyGen</h1>

<p align="center">
  <strong>Offline-first Android voice &amp; typing keyboard built for fast Hinglish and English.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.1.6-0F6B72?style=flat-square" alt="Version 2.1.6" />
  <img src="https://img.shields.io/badge/Android-9.0%2B%20(API%2028%2B)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 9.0+" />
  <img src="https://img.shields.io/badge/ABI-arm64--v8a-1E293B?style=flat-square" alt="arm64-v8a" />
  <img src="https://img.shields.io/badge/Privacy-Offline--First-16A34A?style=flat-square" alt="Offline-First" />
</p>

<p align="center">
  <a href="https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/app-debug.apk">
    <img src="https://img.shields.io/badge/Download%20APK-v2.1.6%20(63.3%20MB)-0F6B72?style=for-the-badge&logo=android&logoColor=white" alt="Download DSG KeyGen APK" />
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

> *Note: Preview screenshots reflect an earlier build; v2.1.3 dramatically reduces the APK size (63.3 MB) by separating the 167 MB offline voice model into a one-time in-app download (with Delete & Re-download in Settings).*

---

## Overview

**DSG KeyGen** is a privacy-first Android keyboard combining an **on-device Whisper voice engine** for Hinglish dictation with a fast, smart English/Hinglish typing experience, a **24-hour Smart Clipboard**, a curated **Emoji Panel**, and an **Origin Minimal** companion app featuring a frosted **Liquid Glass** navigation capsule.

> **Offline-First — Private by Design:** Voice transcription, dictionary learning, spell correction, emoji prediction, and clipboard history all run 100% locally on your device. Nothing you type, say, or copy is ever sent to any server. Network access is used **only** when you check for and download updates from GitHub Releases under **Settings → Updates**.

---

## Features

- **Offline Hinglish Voice Dictation**
  - Powered by a bundled on-device **Altslate Small (`Q5_0`)** Whisper model running on CPU (`ARMv8.2 FP16 + dotprod`).
  - **Low-latency recording & decoding:** zero-copy `mmap` model loading (with streaming fallback), 4 CPU threads tuned for ARM big.LITTLE performance cores, 32ms audio reads, faster silence auto-stop (1.15s) and manual-stop tail (280ms), and tighter short-clip `audio_ctx`.
  - **Cleaner audio & accuracy:** skips dead silence, filters low-end rumble/DC offset with an 80 Hz high-pass filter, trims silence on the filtered signal, boosts quiet tablet mics via clamped RMS gain with a soft-knee limiter, uses `no_speech_prob` + token probabilities with a one-time fallback retry on low-confidence speech, and collapses trailing word loops instead of dropping valid text.
  - **Long/fast Hinglish support:** higher token ceiling and natural segmentation above 12s, plus tighter Smart Punctuation (no false `?` on indirect statements or awkward commas after verb openers).
  - Persistent **Undo** &amp; **Retry** buttons stay visible on the Voice page until you act on them or edit text.
  - **Hold Spacebar for 750ms** on **both Voice and QWERTY** to **Select All** in the active text box without inserting a space on release.
  - Built-in **Voice Test** card right on the Home screen with live waveform bars to test recording speed and accuracy.

- **Fast, Accurate English &amp; Hinglish QWERTY Keyboard**
  - **English QWERTY opens by default** every time you tap a text box.
  - **Accurate touch handling:** exact-rect hit detection with closest-center fallback (no left/up overlap bias), thumb-roll hysteresis on quick taps, higher fast-typing spacebar drag threshold so spaces aren't dropped, and immediate Shift + letter chording.
  - **Smart auto-correct & live composing:** safe auto-correct on Space for common typos (skips Hinglish and learned words), always-on fuzzy typo suggestions for unknown words, and live composing-word tracking for smoother replacements and backspaces.
  - **Ordered multi-touch rollover queue** commits overlapping 2- and 3-thumb bursts in exact press order.
  - **Gboard-style flat suggestion strip** separated by thin vertical `|` dividers (horizontally scrollable, unchanged keyboard height).
  - **Offline emoji predictions** (English + Hinglish keywords like `hello`, `love`, `thanks`, `bhai`) appended right after word suggestions — tapping appends the emoji without replacing your word.
  - Bundled **20,000+ word** offline frequency dictionary with live **prefix autocomplete** (`bu` → `but`, `buy`, `busy`).
  - **Spatial QWERTY typo correction** (zero-allocation Damerau-Levenshtein + adjacent-key scoring) catching **first-letter and 3-letter typos** (`yhe` → `the`, `jello` → `hello`, `teh` → `the`, `dangrous` → `dangerous`).
  - **Self-learning personal dictionary:** tap your exact typed word to save it silently; manage or delete words under **Settings → Learned words**.
  - Instant grammar &amp; contraction fixes plus **next-word prediction** after Space.
  - **Spacebar cursor dragging** (slide sideways) and **750ms hold for Select All**.
  - **Tactile touch effects:** bounded theme-aware `RippleDrawable` + micro-scale spring bounce on toolbar icons, floating dismiss arrow, and word/emoji suggestions.
  - **System-synced haptics:** follows your device's system haptic toggle automatically (no `VIBRATE` permission required).

- **24-Hour Smart Clipboard**
  - Accessible both from the **top-level `Clipboard` bottom tab** in the app and the **2-column grid panel** inside the keyboard.
  - **Clipboard paste suggestion:** freshly copied text or images appear right in the top suggestion strip for **2 minutes** (automatically skipped on password/sensitive fields) — tap once to paste immediately.
  - Automatically stores copied text **and** screenshots/images for 24 hours (ignores sensitive/password clips on Android 13+).
  - **Chronological time order** (newest first) in the main clipboard view; **press &amp; hold** any card to **Pin** it permanently (never expires after 24h) and tap the **Pin filter** icon to view pinned items at the top.

- **Curated Emoji Panel**
  - Clean, categorized emoji set focused on useful emotion, funny, task, and work emojis.
  - Automatically filters unsupported glyphs with `Paint.hasGlyph()` so zero blank boxes appear.

- **Origin Minimal Companion App (Phone &amp; Tablet)**
  - Warm alabaster `#F7F5F1` light theme with crisp white cards, hairline borders, deep pine-teal `#0F6B72` accents, comfortable readable typography, and a cohesive dark counterpart.
  - Narrower, see-through **frosted Liquid Glass bottom navigation pill** (`Home`, `Clipboard`, `Settings`) with specular highlights and a spring-animated selection lens.
  - **Tablets:** Centered compact app layout (no stretched full-width boxes), plus a floating phone-sized keyboard with smooth bottom-handle dragging, per-orientation saved position, and a compact **bottom-left down-chevron (`⌄`) dismiss arrow** inside the drag bar (zero UI size change).
  - **Fixed panel height** across Voice, Emoji, Clipboard, and QWERTY — zero jumping when switching modes.
  - One-tap **`Switch`** button across Home, Clipboard, and Settings to toggle quickly between DSG KeyGen and your default keyboard.

- **In-App GitHub Updater**
  - Check for new releases directly from **Settings → Updates** (with subtle update indicator badges on Home and Settings).
  - Rebuilt **Origin Minimal** hero version card, clean bulleted **`What’s new`** changelog (without raw hash clutter), release history, install-permission checks, cached APK reuse, and automatic cleanup of old APKs.

---

## Download &amp; Verify

- **Direct Download:** [app-debug.apk](https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/app-debug.apk)
- **Releases Page:** [github.com/abhijit-108/DSG_KeyGen/releases/latest](https://github.com/abhijit-108/DSG_KeyGen/releases/latest)

| File | Version | Package | ABI | Size | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `app-debug.apk` | `2.1.6` | `com.dsg.keygen` | `arm64-v8a` | `63.3 MB` | `E9640268309427D8974730D8BD1A45ABDD0FB89FB2671130E5FDEAE7848AE147` |

> The APK is now lightweight (**63.3 MB**). The **~167 MB** offline Hinglish Whisper model is downloaded once inside the app on first launch (and can be deleted or re-downloaded anytime under **Settings → Voice Model**).

Verify integrity using `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt
```

---

## Quick Setup

1. Install **`app-debug.apk`** (`v2.1.6`) on your Android 9+ (`arm64-v8a`) device.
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
| `READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE` (API ≤ 32) | Optional automatic capture of recent screenshots into the 24h Clipboard |
| `INTERNET` | **Used only** when checking for and downloading updates from GitHub Releases in **Settings → Updates** |
| `REQUEST_INSTALL_PACKAGES` | Opens the Android installer after downloading an update APK from GitHub Releases |

All typing, voice dictation, learned words, emoji predictions, and clipboard data stay strictly on your device.

---

## Notice

This repository contains the **compiled APK release only**. Source code is not included.
