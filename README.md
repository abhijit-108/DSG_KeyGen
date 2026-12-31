<p align="center">
  <img src="./logo.svg" alt="DSG KeyGen Logo" width="128" height="128" />
</p>

<h1 align="center">DSG KeyGen</h1>

<p align="center">
  <strong>Private, offline-first Android voice &amp; typing keyboard built for live Hinglish, Banglish, and English.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-4.0.2-1D3AC8?style=flat-square" alt="Version 4.0.2" />
  <img src="https://img.shields.io/badge/Android-9.0%2B%20(API%2028%2B)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 9.0+" />
  <img src="https://img.shields.io/badge/ABI-arm64--v8a-1E293B?style=flat-square" alt="arm64-v8a" />
  <img src="https://img.shields.io/badge/Engine-TinyASR%20INT4-7C3AED?style=flat-square" alt="TinyASR INT4" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-16A34A?style=flat-square" alt="100% On-Device" />
</p>

<p align="center">
  <a href="https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSGKeyGen-4.0.2.apk">
    <img src="https://img.shields.io/badge/Standard%20APK-v4.0.2%20(96.7%20MB)-1D3AC8?style=for-the-badge&logo=android&logoColor=white" alt="Download Standard APK" />
  </a>
  &nbsp;
  <a href="https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSGKeyGen-4.0.2_offline-only.apk">
    <img src="https://img.shields.io/badge/Offline--Only%20APK-v4.0.2%20(96.5%20MB)-16A34A?style=for-the-badge&logo=android&logoColor=white" alt="Download Offline-Only APK" />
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

> *Screenshots will be refreshed in a later update to showcase the v4.0.2 live streaming voice panel and Hinglish / Banglish pills.*

---

## Overview

**DSG KeyGen** is a privacy-first Android IME keyboard powered by **TelegramMessenger/TinyASR** (`dkaraush/tinyasr` Rust C API + ARM64 JNI) for ultra-fast, fully offline **live streaming** voice dictation in **Hinglish (Hindi + English)**, **Banglish (Bengali + English)**, Marathi, and Urdu — paired with a fast English/Hinglish keyboard, **Test Lab**, **24-hour Smart Clipboard**, **Emoji Search**, and **6 customizable themes**.

Both editions ship **100% self-contained** with every voice model and Romanization lexicon bundled directly inside the APK — no separate model downloads required:

- **Standard Edition (`DSGKeyGen-4.0.2.apk`, 96.66 MB):** All voice models bundled offline + built-in GitHub Releases updater (blocks downgrades).
- **Offline-Only Edition (`DSGKeyGen-4.0.2_offline-only.apk`, 96.54 MB):** Identical voice models and features with **zero `INTERNET` permission, zero `REQUEST_INSTALL_PACKAGES` permission, and no updater UI**.

> **Private by Design:** Voice transcription, language detection, Romanization, dictionary learning, spell correction, emoji suggestions, and clipboard history all run 100% locally on your device. Nothing you type, say, or copy ever leaves your phone.

---

## Tech Stack (v4.0.2)

| Layer | Component | Details |
| --- | --- | --- |
| **Speech Recognition** | **TelegramMessenger/TinyASR** (`dkaraush/tinyasr`, ABI v10) | Rust static library (`libtinyasr.a`) compiled for `arm64-v8a` via `cargo-ndk`, wrapped in C++17 JNI (`libtinyasr_jni.so`), pinned to big CPU cores (`pinToBigCores()`) |
| **Hindi / Mixed Model** | `hi-mr-ur.tzf` (`41 MB`, INT4 TZF) | Zipformer + TDT, `640 ms` chunk, 5 slots (`hi`, `hi-Deva`, `mr`, `mr-Deva`, `ur`), outputs mixed Devanagari + English, default `beam = 4` |
| **Bengali Model** | `bn.tzf` (`38 MB`, INT4 TZF) | Zipformer + TDT, `320 ms` chunk, `bn`, kept cached in memory alongside Hindi for instant 0 ms switching |
| **Voice Activity Detection** | `silero_vad.onnx` (`2.2 MB`) | Native Silero VAD (v5/v6) inside TinyASR and `tinylid` |
| **Paragraph Formatting** | `tinypar.tpar` (`790 KB`) | Native TPAR4 model for automatic line & paragraph breaks on longer dictations |
| **Spoken Language ID** | `tinylid.bin` (`4.2 MB`) | 79-class on-device spoken LID (optional Auto Hindi/Bengali toggle in Settings) |
| **Romanization (Tier 1 + 2)** | `DevanagariRomanizer` + `BengaliRomanizer` | Curated chat overrides → **39,939-word offline consensus lexicons** (`hi_roman_lexicon.tsv`: 19,949 words, `bn_roman_lexicon.tsv`: 19,990 words from Google Dakshina + AI4Bharat Aksharantar, `454.6 KB` compressed) → rule-based fallbacks (Hindi schwa deletion, Bengali `ya`-phala & `ba`-phala) |
| **Smart Punctuation** | `HinglishFormatter` | Hinglish, Banglish, and English `?` / `!` smart detection (overrides flat `.`), casual trailing-period omission while preserving inter-sentence `.`, decimals (`3.5`), URLs, abbreviations (`Dr.`), and spoken commands |
| **Keyboard & UI** | Kotlin + Android IME + Jetpack Compose | Material 3 companion app, native `InputMethodService` keyboard, big `?123` numpad, 45,000+ offline English words + bigrams, 24h Smart Clipboard |
| **Build & Toolchain** | Android SDK 36 (`minSdk 28`), NDK 29, CMake 3.22.1, Gradle | `arm64-v8a` only, `online` and `offline` product flavors |

---

## Features

- **Live Streaming Voice Dictation**
  - Words stream live directly into the target app's text field (`InputConnection.setComposingText`) and commit smoothly sentence-by-sentence.
  - Bottom-corner **`Hinglish`** and **`Banglish`** pills inside the voice hero card for instant one-tap switching (`Hinglish` selected by default; optional **Auto-detect Hindi / Bengali** toggle in Settings).
  - Live **End-of-Turn (`EOU`)** confidence and latency readout.
  - **Context biasing** via `tinyasr_session_set_context` using your dictionary words.
  - **Upgrading from v3.x:** Automatically cleans up legacy Whisper/GGUF model files and cached APKs on startup (~596 MB freed).

- **Live Standalone Voice Commands**
  - Execute instantly mid-session without typing the command words:
    - **Clear all** (`"clear all"`, `"delete all"`, `"clear everything"`, `"sab clear karo"`) — saves a snapshot so **Undo** restores it
    - **Undo / Redo** (`"undo"`, `"undo last"`, `"scratch that"`, `"redo"`) — restores cleared text, removes the last voice sentence, or deletes back to the previous sentence boundary
    - **New line** (`"new line"`, `"next line"`, `"newline"`, `"enter"`)
    - **Send it** (`"send it"`, `"sendit"`, `"sended"`, `"send"`, `"send message"`) — forces `IME_ACTION_SEND` so it sends in apps like WhatsApp even when "Enter is send" is off (without changing your keyboard Enter key)

- **Smart Punctuation & Romanization**
  - Keeps exact English spellings verbatim alongside Romanized Hindi or Bengali.
  - Smartly detects Hinglish, Banglish, and English `?` and `!` even when the raw transcript ends in `.`.
  - Casual chat mode keeps `.` between sentences inside a paragraph while omitting the unnecessary final trailing `.`.

- **Test Lab**
  - Record once and compare **`TinyASR Hi`** and **`TinyASR Bn`** side-by-side with raw output, formatted output, decode speed, and RTF.

- **Fast English & Hinglish Keyboard**
  - **45,000+ offline words**, common contractions, natural next-word predictions, `a`/`an` grammar hints, safe auto-correct on Space, and Custom words.
  - Big Gboard-style `?123` numpad, **Emoji Search**, **24-hour Smart Clipboard** (text + screenshot cards with pin support), **6 themes** (3 light, 3 dark), and Back-button-aware Settings navigation.

---

## Download & Verify

- **Standard Edition (96.66 MB):** [DSGKeyGen-4.0.2.apk](https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSGKeyGen-4.0.2.apk)
- **Offline-Only Edition (96.54 MB):** [DSGKeyGen-4.0.2_offline-only.apk](https://github.com/abhijit-108/DSG_KeyGen/releases/latest/download/DSGKeyGen-4.0.2_offline-only.apk)
- **Releases Page:** [github.com/abhijit-108/DSG_KeyGen/releases/latest](https://github.com/abhijit-108/DSG_KeyGen/releases/latest)

| File | Edition | Version | Package | ABI | Size | SHA-256 |
| --- | --- | --- | --- | --- | --- | --- |
| `DSGKeyGen-4.0.2.apk` | Standard (in-app updates) | `4.0.2` (`4`) | `com.dsg.keygen` | `arm64-v8a` | `96.66 MB` | `02b32f331401781ed2f90de6d34cef0e05e42c1de4554908fc523f1628a3950a` |
| `DSGKeyGen-4.0.2_offline-only.apk` | Offline-Only (no internet) | `4.0.2` (`4`) | `com.dsg.keygen` | `arm64-v8a` | `96.54 MB` | `e261dc3273269da0e16ca6548695c6aeabcef0c712eefdfa93bfb5cf3d57e3bb` |

> Both APKs share the same package (`com.dsg.keygen`) and bundle all models and lexicons offline. Choose **Standard** for in-app GitHub updates, or **Offline-Only** for zero internet permissions.

---

## Quick Setup

1. Install your chosen APK (`v4.0.2`) on an Android 9+ (`arm64-v8a`) device.
2. Open **DSG KeyGen** and complete setup on the Home screen:
   - **Enable Keyboard**
   - **Set Default Keyboard**
   - **Allow Microphone Permission** *(for offline voice dictation)*
3. *(Optional)* Open the **Clipboard** tab or keyboard panel and grant screenshot access once to save newly captured screenshots for 24 hours.
4. *(Optional)* Open **Settings** to toggle **Auto-detect Hindi / Bengali**, **Romanize Hindi / Bengali**, or choose a language slot (`hi`, `hi-Deva`, `mr`, `ur`).

---

## Permissions Used

| Permission | Standard Edition | Offline-Only Edition | Purpose |
| --- | :---: | :---: | --- |
| `RECORD_AUDIO` | Yes | Yes | On-device offline live voice dictation |
| `READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE` (API ≤ 32) | Yes | Yes | Optional capture of recent screenshots into the 24h Clipboard |
| `INTERNET` | Yes | **Removed** | **Used only** for checking/downloading updates from GitHub Releases |
| `REQUEST_INSTALL_PACKAGES` | Yes | **Removed** | Opens the Android installer after downloading an update APK |

All typing, voice dictation, Romanization, learned words, custom words, emoji predictions, and clipboard data stay strictly on your device.

---

## Notice

This repository contains the **compiled APK releases and documentation**. Source code is not included.
