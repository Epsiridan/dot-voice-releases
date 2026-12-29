# Dot Voice release repository

This repository contains public release assets and concise docs, not application source.

- Keep all personal addresses, relay endpoints, pairing secrets, signing private keys, device data and transcripts out of commits, releases and issues.
- Publish only reviewed, signed APKs. Verify package io.dotvoice.bridge, Android versionCode, SHA-256 and certificate fingerprint before publishing.
- Preserve old releases. Update update.json only after the new APK is uploaded and independently verified.
- Manifest fields: version_code (integer), version_name (semantic version), apk (exact HTTPS URL for this repo's release asset), size (bytes), sha256 (lowercase hex), notes (plain text).
- Never enqueue installation silently or expose the owner's settings. Use ordinary Android installation confirmation.
- Keep README, CHANGELOG, SETUP and SECURITY concise and accurate; distinguish desktop tests from physical Android verification.
- Application source remains private unless the owner explicitly changes its visibility.
