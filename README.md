# SM-T720 (Galaxy Tab S5e Wi-Fi) signed OTA

Current public build: **20261219.6-t720-r8**

- Download (Gofile): https://gofile.io/d/YERVNHNm
- XDA thread: https://xdaforums.com/t/rom-sm-t720-one-ui-7-wi-fi-one-ui-7-port-for-galaxy-tab-s5e-r6.4815099/

This repository contains the signed OTA channel for the One UI 7 SM-T720 port.

- `ota/stable.txt` - current update manifest
- `ota/stable.sig` - detached ECDSA P-256 / SHA-256 signature (DER)
- Releases - full update ZIP split into parts under 2 GB

The ROM's OTA service verifies `stable.sig` with the public key embedded in the ROM,
downloads the parts listed in the signed manifest, checks their SHA-256 and the full
ZIP SHA-256, then installs the update through TWRP.
