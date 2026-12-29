# Security and privacy

- Install only an APK from this repository's official Releases. Do not install builds from untrusted mirrors.
- Updates check package identity, version, file integrity and the signing certificate. Android requires explicit installation approval.
- Signing certificate SHA-256: 90565e8402179fc1474a0da5a18fddd25c5077ed61ce5743e2646717c673eabe.
- Audio is processed locally. A bounded in-memory buffer may be used in accurate mode. It is not saved as an audio recording or uploaded.
- Only a confirmed command's text is relayed to the owner's Dot. The owner operates their own fixed-recipient, authenticated and rate-limited bridge. No shared public relay.
- Anyone near an unlocked listening phone could speak a wake phrase and confirmation. This is not speaker authentication. Keep voice mode off when not wanted.
- Custom speech models are experimental; import only from a trusted provider.
- No account credentials, signing keys, personal relay URLs, pairing keys or private transcripts belong in this repository or in public issues.

## Reporting security problems

Use the GitHub Security tab's private vulnerability reporting if available. Do not publicly post credentials, private conversation content or exploit details. For ordinary bugs, report Android version, device model, app version, selected speech model and non-sensitive reproduction steps.

Никогда не публикуйте ключ сопряжения, личный адрес, URL моста, текст частных команд или данные аккаунта. Проект независимый, не официальный продукт OpenAI.
