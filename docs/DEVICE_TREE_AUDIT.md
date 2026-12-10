# Device tree audit — preliminary

**Reviewed:** 2026-12-09  
**Upstream:** `denizkoekden/gtelwifi-mainline`  
**Branch:** `lineageos`  
**Target:** Samsung SM-T560 Wi-Fi (`gtelwifi`)

This is a static source review only. No build, installer or flash script was executed.

## 1. Device identity and architecture

The device configuration targets:

- SoC platform: Spreadtrum SC7730 / SC7730SE.
- CPU: ARMv7-A, Cortex-A7, 32-bit userspace.
- ABI: `armeabi-v7a` / `armeabi`.
- Board name: `SC7730SE`.
- Display target: 800 × 1280, density 160.
- Android product: LineageOS 24.0, Android 17, `gtelwifi`.

This matches the user's SM-T560 identity. Do not use device files for SM-T560NU (`gtelwifiue`): that is a different Qualcomm/Snapdragon device.

## 2. Board configuration findings

The upstream `BoardConfig.mk` declares:

- Mainline common device configuration.
- Kernel source `kernel/samsung/gtelwifi`.
- Kernel image `zImage`, boot header v0 and SPRD `dt.img`.
- Non-A/B layout and AVB disabled.
- ext4 userdata.
- Dynamic Android partitions packed into the SYSTEM and CSC physical partitions.
- HIDDEN used as Android `/metadata`.
- No separately built recovery image in this configuration; recovery is expected to remain a rescue path.

**Important caution:** the header of this BoardConfig calls itself a DRAFT and says it had never booted when that file was written. The branch README elsewhere reports subsequent hardware tests. This means the configuration comments and later branch-level claims must be reconciled against the exact build/revision; we must not assume every statement describes the same build.

## 3. Kernel configuration

The checked-in `gtelwifi_android_defconfig` includes device-relevant options for:

- Spreadtrum SC7730 platform, PMIC and thermal support.
- SMP, ARMv7, NEON and CPU frequency scaling.
- Zinitix touchscreen and SC8830 keypad.
- I2C, GPIO, charger and battery gauge.
- V4L2/media camera support.
- Wi-Fi via Broadcom FullMAC and Bluetooth UART.
- ZRAM and memory control features.

The configuration also explicitly sets SELinux permissive in the kernel command line. That is a development/security limitation and must be treated as a release blocker for a daily-use build unless resolved and tested.

## 4. Device-specific components and licensing

### Wi-Fi and Bluetooth

The upstream firmware README says the included Cypress/Broadcom firmware is sourced from linux-firmware and redistributable under its stated upstream licenses. Keep its license notices and provenance when evaluating reuse.

### GPS

The GNSS README explicitly requires proprietary Broadcom glgps components extracted from stock firmware. These are not in the public source tree. The user's locally extracted GPS files must remain private and must not be committed or redistributed without permission.

### Cameras

The branch README says camera sensor register tables for S5K4ECGX and SR200PC20M are required and must be extracted locally from a user's own stock/TWRP backup. It explicitly says those tables are not part of the public repository and should not be redistributed.

The user's extracted tables passed structural validation earlier, but hardware operation remains unverified. Keep them outside Git.

## 5. Graphics and memory

The device uses Mali-400 MP2 with Mesa Lima and GLES 2.0. The device configuration identifies Android Go due to 1.5 GB RAM. The upstream README lists 32-bit-only operation and GLES 2.0 as limitations.

This is a constrained platform. Performance tuning must prioritize memory pressure, background services, thermal behavior and app compatibility rather than assuming modern Android performance.

## 6. Partition and installation implications

The upstream Android configuration expects a specific GPT naming/layout:

- `KERNEL`: 16 MiB.
- `SYSTEM` and `CSC`: combined for dynamic Android partitions.
- `HIDDEN`: used as `/metadata`.
- `userdata`: user data.

The upstream Android TWRP ZIP writes KERNEL and SYSTEM, and the clean-install variant additionally clears HIDDEN and userdata. The update variant preserves those data areas. Neither behavior is safe to assume compatible with the user's current TWRP 3.0.2-0 or current partition layout until the full installer checks and exact GPT names/sizes are compared.

The earlier backup records show KERNEL at `mmcblk0p20` and SYSTEM at `mmcblk0p23`, but the full live GPT PARTNAME/size map still needs to be collected and reconciled. Never rely only on partition numbers or old TWRP labels.

## 7. Test status and unresolved questions

- [ ] Reconcile DRAFT BoardConfig comments with later hardware test claims.
- [ ] Confirm the exact upstream commit and build identifier associated with each claimed working feature.
- [ ] Compare the live tablet GPT PARTNAME and sizes with installer expectations.
- [ ] Verify TWRP 3.0.2-0 compatibility; currently unverified.
- [ ] Verify a safe restoration path using the existing backups.
- [ ] Reproduce APK installation and Google Play Services behavior.
- [ ] Resolve partition mounting and battery issues.
- [ ] Validate SELinux enforcing feasibility.
- [ ] Test camera and GPS locally without publishing proprietary inputs.
- [ ] Confirm storage, suspend/resume, charging and thermal stability.

## 8. Current decision

The device tree is a useful, model-specific development base, but it is not yet approved for installation on the user's tablet. Continue with read-only audits and a reproducible build plan. Do not flash, wipe, format, repartition or run upstream installation scripts yet.
