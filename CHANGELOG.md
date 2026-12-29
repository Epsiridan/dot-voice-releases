# Changelog

## 0.1.9 - public preview (29 Dec 2026)

- Fixed a hidden final Android Activity method collision that prevented 0.1.8 opening on Android 17. Use 0.1.9 instead of 0.1.8.
- Preserves refactored architecture, settings, calibration and installed models. Added Android framework compatibility checks, startup recovery and crash-safe local diagnostics.
- Physical Android 17 device: cold/warm launch, all tabs, model switching, foreground microphone, command review/cancel, delivery options and end-to-end manual relay delivery passed. Spoken confirmation and real voice accuracy remain user QA.

## 0.1.8 - public preview (29 Dec 2026)

- Behavior-preserving architecture refactor: separate voice lifecycle, typed settings, command state, UI modules, notifications and transport.
- 420 counted host checks; measured coverage of 20 pure logical classes: 98.7% lines and 90.1% branches (not whole-app coverage).
- Existing pairing, models, calibration, visual design and settings retained. Physical phone QA remains pending.

## 0.1.7 - public preview (29 Dec 2026)

- Safely pause the microphone to change models; optional automatic listening on app open.
- Three delivery modes: explicit confirmation (default), immediate opt-in, or 3-30 second local notification countdown with Send and Decline.
- Automatic modes require a validated final phrase; uncertain matches still require confirmation.
- Encrypted local history of the five most recent accepted commands, with Clear. No audio uploads.
- Host regression and model import tests passed; physical phone QA is pending.

## 0.1.6 - public preview (29 Dec 2026)

- New native Pocket Observatory interface with Air, Connection and Settings tabs.
- All existing calibration, model downloads, pairing, confirmation, diagnostics and updater functions retained.
- Improved accessibility, touch targets and Android system bar handling. Device testing remains in progress.

## 0.1.5 — public preview (29 Dec 2026)

- Six-phrase contextual calibration, explicit review of name aliases and constrained GigaAM wake refinement.
- First-launch choice; all speech model weights downloaded separately or imported. Existing installations reused.
- Smaller APK with no bundled speech weights; previous signed installer/update and command flow retained.

## 0.1.4 — public preview (29 Dec 2026)

- Public release channel with verified APK downloads and explicit Android installation.
- Keep all existing voice settings, model selection and pairing.

## 0.1.3 — private development preview

- Optional on-device GigaAM second pass, direct model download and ZIP import.
- Personal name calibration, model selection and trusted Vosk ZIP support.
- Lightweight built-in Vosk remains available.

## 0.1.2 and earlier — private development previews

- Offline wake phrase, explicit voice confirmation, personal mail bridge.
- Manual connection tests, status feedback and voice diagnostics.

Actual device performance and compatibility are verified progressively; preview releases may contain bugs.
