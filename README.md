# mssumy-gsm-loaders

Shared multi-app asset and loader registry distributed via GitHub Releases and `manifest.json`.

## Overview
This repository serves on-demand binary assets, DA/auth profiles, loaders, and payloads to multiple client applications without bundling everything inside a single APK.

## Directory Layout
- `loaders/mtk/` — MediaTek DA and auth files
- `loaders/qcom/` — Qualcomm firehose / EDL profiles
- `unisoc/` — UNISOC / SPD `fdl1` and `fdl2` assets
- `magisk_payload/` — ABI-specific payload binaries

## Multi-App Integration
Any client app can integrate this registry by configuring:
- **Repository & release tag** (e.g. `developpabro/mssumy-gsm-loaders` + release tag)
- **Manifest lookup** (key/path mapping per target, chip, or ABI)
- **Local cache directory** (e.g. `<filesDir>/remote_assets/<app_or_target>/`)
- **Integrity check** (SHA-256 verification and atomic `.tmp` replacement before use)

## Versioning & Contributions
- Keep release tags immutable once published so existing app builds do not break.
- Update `manifest.json` whenever adding, moving, or replacing assets.
- Avoid committing secrets, credentials, tokens, or internal signing keys.

## Disclaimer
Provided for authorized diagnostics, maintenance, and research workflows. Respect applicable licenses and terms for all included binaries.
