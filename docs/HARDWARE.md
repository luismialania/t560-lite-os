# Target hardware: Samsung Galaxy Tab E 9.6 Wi-Fi

**Device:** SM-T560  
**Codename:** `gtelwifi`  
**Status:** preliminary inventory; validate against source and physical device before release.

## Known platform

| Component | Current identification | Notes |
|---|---|---|
| SoC | Spreadtrum / Unisoc SC7730SE | Verify exact board revision |
| CPU | 4× ARM Cortex-A7, up to 1.3 GHz | 32-bit ARMv7 |
| GPU | ARM Mali-400 MP2 | Upstream work reports GLES2/Lima support |
| RAM | 1.5 GB | Device-specific capacity |
| Display | 9.6-inch class | Exact panel and resolution to document |
| Connectivity | Wi-Fi and Bluetooth | Validate firmware and suspend/resume |
| Cameras | Samsung S5K4ECGX (rear), SR200PC20M (front) | Sensor identification from stock camera HAL strings; physical operation remains unverified |

## Current development notes

The upstream `gtelwifi-mainline` project contains device-specific kernel, device-tree and camera-driver work. Its reported functionality is not a substitute for independent testing on this device.

Camera register tables extracted from a local stock-derived camera HAL have passed structural checks for their expected binary record formats. This confirms file structure only; it does **not** prove sensor operation, correct tuning, or permission to redistribute the extracted data.

GPS-related proprietary files were found in a local DotOS backup. They are not included in this repository. Their presence on one installed system does not establish redistribution rights.

## Validation checklist

- [ ] Confirm exact model and board revision.
- [ ] Verify boot, recovery and partition map from trusted device documentation.
- [ ] Verify display, touch and physical keys.
- [ ] Verify Wi-Fi and Bluetooth, including reconnect after reboot.
- [ ] Verify audio, microphone and speakers.
- [ ] Verify rear and front cameras at each supported mode.
- [ ] Verify charging, battery reporting and thermal behavior.
- [ ] Verify suspend/resume and deep-sleep behavior.
- [ ] Verify USB, MTP and ADB.
- [ ] Verify storage mounts and data integrity.
- [ ] Verify SELinux mode and security status.
- [ ] Verify Play Store and required applications, if included.

## Safety

Do not publish EFS, NVRAM, partition dumps, personal backups, serial numbers, IMEI values, MAC addresses or proprietary firmware. Keep device-specific backups offline and private.
