<div align="center">

<img src="banner.png" alt="FIXIFY Banner" width="100%" />

# 🛡️ FIXIFY INTEGRITY FIX

**Systemless Root Module & WebUI Companion for Android Attestation Diagnostics and App Management**

[![Version](https://img.shields.io/badge/Version-v1.0-38bdf8?style=for-the-badge)](https://github.com/goldtesting64-gif/FIXIFY)
[![Android](https://img.shields.io/badge/Android-10%20--%2017-34d399?style=for-the-badge&logo=android&logoColor=white)](https://github.com/goldtesting64-gif/FIXIFY)
[![License](https://img.shields.io/badge/License-GPLv3-0ea5e9?style=for-the-badge)](LICENSE)

</div>

---

## ✨ Overview

**FIXIFY INTEGRITY FIX** is an open-source Magisk / KernelSU / KernelSU Next / APatch module combining `TrickyStore OSS`, `PlayIntegrityFork` fingerprint configuration, CRL diagnostics, and the **FIXIFY TRICKY** WebUI & Companion App.

### 🔥 Key Features
- **🚀 Tricky Store OSS (`v3.1.0`):** Open-source `keystore2` attestation helper with double-injection protection (`pidof TrickyStoreOSS` guard).
- **🎭 Fingerprint Spoofing (PIF):** Multi-ABI Zygisk module supporting `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`.
- **🔑 Keybox Management & CRL Check:** Includes Google CRL revocation verification (`kb_sync.sh`) and WebUI keybox import support.
- **📱 FIXIFY TRICKY Companion App & WebUI:** Modern Slate & Ice-Cyan UI to manage `target.txt`, auto-hide new apps, run RKP/SOTER/Widevine diagnostics, and update Canary PIF profiles.
- **🧹 Safe State Management:** Automatically cleans legacy `/data/adb/` leftovers on install/upgrade while preserving user `target.txt` and backups.

---

## ⚙️ Supported Environments

| Component | Support |
|---|---|
| **Root Managers** | Magisk · KernelSU · KernelSU Next · APatch |
| **Zygisk Engines** | Magisk Built-in · ZygiskNext · ReZygisk · NeoZygisk · BreZygisk |
| **Android Versions** | Android 10 – 17 (API 25+) |
| **Architectures** | `arm64-v8a` · `armeabi-v7a` · `x86` · `x86_64` |

---

## 📋 Changelog

### `v1.0` — Initial Release (`2026-12-13`)
- **UI & Companion App:** Launched **FIXIFY TRICKY** Cyber-Cyan & Slate WebUI (`lang="en"`, `dir="ltr"`) and signed `com.fixify.tricky` Companion App.
- **Full English Overhaul:** Clean English installer (`customize.sh`), Action terminal UI (`action.sh`), notifications (`fixify_kbnotify.sh`), and diagnostics.
- **Bridge & Stability Fixes:** Fixed standalone app `KsuBridge` callback detection and added safe `/data/adb/` leftover cleanup on install/upgrade.
- **Multi-ABI Verification:** Verified SHA-256 payload manifest and Unix `LF` line endings across all shell scripts.

*(Full history: [CHANGELOG.md](CHANGELOG.md))*

---

## 🙏 Credits & License
- **Tricky Store OSS:** [beakthoven/TrickyStoreOSS](https://github.com/beakthoven/TrickyStoreOSS)
- **PlayIntegrityFork:** PIF Zygisk module architecture
- Licensed under [GPL-3.0](LICENSE).
