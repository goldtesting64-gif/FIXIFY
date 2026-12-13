# 📜 FIXIFY INTEGRITY FIX — Changelog

All notable updates and improvements for **FIXIFY INTEGRITY FIX** are documented here.

---

## [v1.0] — 2026-12-13

### ✨ Added
- Brand-new **FIXIFY INTEGRITY FIX** systemless module (`id=fixify_integrity_fix`, `versionCode=100`).
- Redesigned **FIXIFY TRICKY** WebUI with Midnight Slate & Ice-Cyan theme (`lang="en"`, `dir="ltr"`).
- Signed **FIXIFY TRICKY** Companion App (`com.fixify.tricky`) with native `KsuBridge` root execution.
- Google CRL revocation check (`kb_sync.sh`) and WebUI keybox import tools.

### 🛠️ Fixed & Improved
- Translated all installer messages (`customize.sh`), Action terminal output (`action.sh`), diagnostics, and Android notifications (`fixify_kbnotify.sh`) to clean English.
- Added safe `/data/adb/` leftover & stale cache cleanup during install/update without touching other modules.
- Fixed standalone app `probeBridge` detection so `FIXIFY TRICKY` reliably uses string-callback mode and reports missing Superuser permission clearly.
- Added safe APK downgrade/stream fallback (`pm install -r -d` + `pm install -S`) in `customize.sh`.
- Verified SHA-256 manifest (`payload.sha256`), Unix `LF` line endings across all scripts, and multi-ABI support (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`).
