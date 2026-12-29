# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA

Current public build: **20261219.6-t720-r9**

- [Release r9](https://github.com/Tetovsk1/t720-ota/releases/tag/r9) - full update ZIP split into parts under 2 GB
- XDA thread: https://xdaforums.com/t/rom-sm-t720-one-ui-7-wi-fi-one-ui-7-port-for-galaxy-tab-s5e-r6.4815099/

This repository contains the signed OTA channel for the One UI 7 SM-T720 port.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)

The ROM's OTA service verifies `stable.sig` with the public key embedded in the ROM,
downloads the parts listed in the signed manifest, checks their SHA-256 and the full
ZIP SHA-256, then installs the update through TWRP.

## r9 files

- Release: https://github.com/Tetovsk1/t720-ota/releases/tag/r9
- Full ZIP: `2_OneUI7_SM-T720_20261219.6_r9_t720_wifi.zip`
- Build: `20261219.6-t720-r9`
- Size: `2743202610` bytes
- SHA-256: `771411917959b7a868d44f4d5d99fea6977c9ce24e4c2ea41eb194889c24ea35`
- MD5: `5aad3a9a8ccda321ce2ada8aadc7dc8b`
- Release parts:
  - `.zip.001` (1,500,000,000 bytes) - SHA-256 `b0447b0511b1b619fdd20cc35e6f1f8dc8099ad77568ec17cee5d81b856b3b56`
  - `.zip.002` (1,243,202,610 bytes) - SHA-256 `3027d043f8c63bb54034775232eff83d9678efbb4e7079cdf8ac90f4a20bf45d`
- Join parts: `cat 2_OneUI7_SM-T720_20261219.6_r9_t720_wifi.zip.00* > 2_OneUI7_SM-T720_20261219.6_r9_t720_wifi.zip`
  (or extract with 7-Zip on Windows), then verify the SHA-256.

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
- r9 is offered over the air to devices on r8. Devices on r7 or older should flash the full r9 ZIP.
- Dirty flash from r8 to r9 keeps user data. Coming from stock or another ROM requires Wipe > Format Data first.
