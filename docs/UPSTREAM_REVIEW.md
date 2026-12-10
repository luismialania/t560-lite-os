# Upstream review: gtelwifi-mainline

**Review date:** 2026-12-09  
**Repository:** https://github.com/denizkoekden/gtelwifi-mainline  
**Reviewed branch:** `lineageos`  
**Reviewed commit:** `fd8486b6633a9e47b8791b9e7e6dc03dde280c1c`  
**Target:** Samsung Galaxy Tab E 9.6 Wi-Fi, SM-T560 (`gtelwifi`)

## Executive assessment

The upstream repository is a highly relevant technical reference because it explicitly targets the SM-T560 and contains a LineageOS 24.0 / Android 17 port for 32-bit ARM. It is nevertheless experimental and must not be treated as a production-ready ROM.

**Decision: use as a research and development reference; do not copy or flash the build as-is.**

## Components found

The `lineageos` branch contains:

- Device configuration for `device/samsung/gtelwifi`.
- Kernel configuration and a patch series for Linux 7.3.1.
- Android project patches for selected LineageOS/AOSP components.
- Local manifest and scripts to assemble repositories and build.
- TWRP device configuration and installer tooling.
- Instructions for local proprietary files used by camera and GPS.

The upstream README describes Android 17 / LineageOS 24.0 on armv7. Hardware support claims include display, touch, GPU (GLES 2.0), Wi-Fi, Bluetooth, audio, cameras, accelerometer, charging and USB. These are upstream claims, not independent validation by T560 Lite OS.

## License and redistribution review

The upstream root README declares **GPL-2.0-only** for its Linux kernel patch series and points to the root `LICENSE`. This must not be interpreted as a blanket license for every component in the repository.

Before copying any file, review:

1. Its own SPDX header or license notice.
2. The license of the upstream project that the patch modifies.
3. Copyright notices and attribution requirements.
4. Whether the file contains generated or third-party material.
5. Whether the intended distribution method complies with the applicable license.

The upstream documentation explicitly excludes proprietary Samsung camera and GPS components from the repository and instructs users to extract certain files from their own stock backup. It also says not to redistribute extracted camera tables. T560 Lite OS will not publish these files or private device backups.

**No upstream source files or proprietary binaries are copied into this repository by this review.**

## Open upstream reports reviewed

The following reports were open at the time of review:

- [Issue #19 — APKs don't work](https://github.com/denizkoekden/gtelwifi-mainline/issues/19): a user reports that APK installation fails, including Google Play Services.
- [Issue #20 — Bad Mount](https://github.com/denizkoekden/gtelwifi-mainline/issues/20): a user reports mount failures for `/system`, `/data` and related paths.
- [Issue #18 — Battery values are inconsistent](https://github.com/denizkoekden/gtelwifi-mainline/issues/18): a user reports inaccurate battery readings and shutdown concerns.
- [Issue #21 — Tablet not powering on after a full discharge](https://github.com/denizkoekden/gtelwifi-mainline/issues/21): a user reports a device that did not power on after being left discharged.

These are user reports, not proof that every device or build has the same failure. They are nevertheless release blockers until reproduced, understood and tested.

## Installer and partition safety

The upstream LineageOS README describes two TWRP ZIP variants:

- `-install.zip`: clean installation; clears `/metadata` and `/data`.
- `-update.zip`: intended to preserve those data areas.

The described installer writes the KERNEL and SYSTEM partitions after checking their GPT names and sizes. This differs from the root README's mainline Linux instructions, which discuss writing only KERNEL. Do not mix the two installation procedures.

T560 Lite OS will not run an installer, write a partition, or recommend flashing until the exact package contents, partition map, recovery compatibility, backup restoration path and read-back behavior have been independently verified.

## T560 Lite OS policy

- Keep the upstream repository as a reference; preserve attribution.
- Pin all source references to reviewed commit hashes.
- Do not copy files until their individual licenses are checked.
- Do not upload EFS, NVRAM, stock firmware, proprietary blobs, camera tables, private backups or device identifiers.
- Build and inspect images before any physical-device test.
- Treat Play Store, APK installation, battery safety, recovery mounting and data integrity as mandatory release gates.

## Next technical tasks

1. Compare the device tree and kernel configuration against the exact SM-T560 hardware.
2. Audit installer source and partition checks without executing it.
3. Review the GNSS and camera integration instructions while keeping proprietary files local.
4. Define a reproducible build host and storage requirements.
5. Establish a non-destructive test plan and a verified restore procedure.

## Read-only installer source inspection

Files inspected on the reviewed `lineageos` branch:

- `lineageos/installer/update-binary.c`
- `lineageos/installer/mkzip.py`
- `lineageos/scripts/mkflash.sh`
- `lineageos/scripts/flash-system.sh`

Important findings from source inspection (not execution):

- `update-binary.c` carries an **Apache-2.0** SPDX identifier. This is a concrete example of why the repository's root GPL-2.0-only notice must not be applied indiscriminately to every file.
- The TWRP ZIP installer writes `boot.img` to the GPT partition named `KERNEL` and the Android sparse `system.img` to `SYSTEM`.
- The code checks the KERNEL partition against 16 MiB and checks SYSTEM against the size constant encoded in the installer. It locates partitions by GPT PARTNAME.
- The KERNEL write is read back and compared. The inspected SYSTEM sparse-write path calls `fsync`, but does not perform the same full-image read-back comparison in this installer.
- An `-install.zip` contains a `wipe` marker. The installer then attempts to clear HIDDEN (metadata) and userdata; it releases mounts first and can request a manual Format Data if those partitions cannot be safely cleared.
- An `-update.zip` does not contain the wipe marker and reports that data is kept. Both package types still write KERNEL and SYSTEM.
- The separate `flash-system.sh` is a different path and has its own preconditions and destructive modes. It must not be confused with the TWRP ZIP flow.

## Recovery compatibility concern

The user's current recovery is TWRP 3.0.2-0. The upstream branch documents a separately built TWRP 3.7.1 for this device. The static updater was written to work around a recovery shell problem, but this does not prove that the upstream ZIP is compatible with the user's currently installed TWRP build. Compatibility remains unverified.

**Decision remains unchanged:** do not run the installer, do not flash the upstream ZIP, and do not wipe or format any partition. First audit the full installer and image-generation path, confirm the exact GPT layout, and establish a tested restoration route.
