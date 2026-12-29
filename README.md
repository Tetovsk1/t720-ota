# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA — One UI 7

Current public build: **20261219.6-t720-r9**

- **Full ZIP (one file, manual install):** https://gofile.io/d/eBmCeZu0
  - File: `2_OneUI7_SM-T720_20261219.6_r9_t720_wifi.zip`
  - Size: `2743202610` bytes
  - SHA-256: `771411917959b7a868d44f4d5d99fea6977c9ce24e4c2ea41eb194889c24ea35`
  - MD5: `5aad3a9a8ccda321ce2ada8aadc7dc8b`
- Release: https://github.com/Tetovsk1/t720-ota/releases/tag/r9
- XDA thread: https://xdaforums.com/t/rom-sm-t720-one-ui-7-wi-fi-one-ui-7-port-for-galaxy-tab-s5e-r6.4815099/

This repository contains the signed OTA channel for the One UI 7 SM-T720 port.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)

For manual installation, download the **full ZIP above** and flash it in TWRP. The split files
attached to GitHub Releases are used only by the in-ROM OTA updater; do not download or join
them manually.

## Manual installation

1. Download the full ZIP from Gofile and verify its SHA-256.
2. Copy it to the device and boot into TWRP.
3. Flash the full ZIP and reboot (first boot may take 5-10 minutes).
4. Dirty flash over One UI 7 r8 keeps data. If you are on r7 or older, flash the full r9 ZIP manually once. Coming from stock or another ROM requires Wipe > Format Data first.

## OTA updates

The ROM includes a signed automatic OTA updater (r7+) and the T720 OTA app in
**Settings > Software update** (updated in r9). It verifies `ota/stable.sig` with the public
key embedded in the ROM, downloads the release parts, checks their SHA-256 and the full ZIP
SHA-256, then installs through TWRP. Devices on r8 receive r9 OTA; devices on r7 or older must
flash the full r9 ZIP manually once.

## r9 highlights

- T720 OTA app updated to v1.11 with a One UI-style Software update layout, smoother progress/ETA reporting and Last update screen.
- Updated launcher/UI animations.
- Switched zram compression to lz4.
- Removed the Galaxy AI settings entry (AI components are not included).
- Reduced background process limit and removed leftover diagnostic logging components.
- Keeps all r8/r7 features.

## Previous releases

- r8 (`20261219.6-t720-r8`): https://github.com/Tetovsk1/t720-ota/releases/tag/r8
- r7 (`20261219.6-t720-r7`): https://github.com/Tetovsk1/t720-ota/releases/tag/r7
