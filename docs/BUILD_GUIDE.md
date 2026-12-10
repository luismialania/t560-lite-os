# Build guide (preliminary)

**Status:** planning only. No build has been run by T560 Lite OS.

This document describes the intended workflow. It is not yet a verified, copy-and-paste build recipe.

## 1. Build environment

The upstream LineageOS instructions use a Linux-based Android build environment and the `repo` tool. A native Windows CMD session is not the supported build environment described by upstream.

Before selecting a host, record:

- Linux distribution and version.
- CPU model and available CPU threads.
- Installed RAM and swap.
- Free disk space on the build volume.
- Filesystem type.
- Git, Python, Java and Android build-tool versions required by the selected LineageOS branch.

Do not start a full Android source sync until available storage and memory have been checked. The full Android source tree and intermediate build output can require substantial resources.

## 2. Source references

The upstream project currently documents:

- LineageOS branch: `lineage-24.0`.
- Device codename: `gtelwifi`.
- Kernel base: Linux stable `v7.3.1`.
- Upstream device/kernel assembly scripts: `lineageos/scripts/mkrepos.sh`.
- Local manifest: `lineageos/local_manifests/gtelwifi.xml`.

For reproducibility, T560 Lite OS reviewed upstream branch commit:

```text
fd8486b6633a9e47b8791b9e7e6dc03dde280c1c
```

Always re-check the upstream branch and its instructions before building; branch contents can change.

## 3. Planned build stages

1. Prepare and document a clean Linux build host.
2. Verify the exact upstream commit and all source licenses.
3. Initialize the LineageOS source tree using the upstream-supported branch.
4. Assemble the device and kernel repositories using the reviewed scripts.
5. Review and apply Android project patches in their matching source repositories.
6. Keep required proprietary device files outside this public repository and follow their licensing restrictions.
7. Build the target and preserve complete logs.
8. Inspect image and ZIP contents without installing them.
9. Verify partition targets, image sizes, checksums and recovery compatibility.
10. Test on hardware only after the safety checklist and restore procedure are complete.

## 4. Proprietary device files

The upstream LineageOS instructions identify stock-derived camera tables and GPS files as proprietary inputs. They are not included in this repository.

Do not commit files extracted from the user's DotOS or stock backup, including:

- EFS or NVRAM images.
- GPS executables and shared libraries.
- Camera HAL libraries.
- Extracted proprietary camera tables.
- Full partition backups or device-specific identifiers.

Keep such material in a private local directory and consult the applicable license before any redistribution.

## 5. Build validation gates

A build is not considered ready merely because compilation succeeds.

- [ ] Build completes from a documented source revision.
- [ ] Output checksums are recorded.
- [ ] ZIP contents and updater source are audited.
- [ ] Only intended partitions are targeted.
- [ ] No bootloader, PIT, PARAM, EFS or recovery writes are present unless separately justified and explicitly reviewed.
- [ ] Recovery can mount required partitions.
- [ ] Clean-install and update behavior are understood.
- [ ] APK installation and Google Play compatibility are verified.
- [ ] Battery reporting and charging are verified.
- [ ] Reboot, shutdown and recovery/restore paths are tested.
- [ ] Core hardware functions are tested.

## 6. Current decision

Do not flash the upstream build or an unverified T560 Lite OS build. Open upstream reports about APK installation, partition mounting and battery behavior remain release blockers. This guide must be updated after a build host and exact source revision have been validated.

## 7. Cloud build host sizing (planning)

The user's local Windows PC has limited resources, so the intended build host is a remote Linux x86_64 VM. The user's local 100–250 GB free space is not the build-volume requirement: the checkout, output and cache must fit on the cloud VM's attached persistent disk.

For modern Android/LineageOS builds, the published AOSP requirements specify at least 64 GB RAM and 400 GB free disk for checkout plus build output. LineageOS device build guidance for recent releases likewise recommends 64 GB RAM and around 400 GB storage for current Android generations. These are general platform baselines; the exact upstream gtelwifi branch may need less or more and must be measured.

**Recommended initial cloud shape for planning (not yet provisioned):**

- Architecture: x86_64 / AMD64 (not ARM VM).
- OS: Ubuntu 22.04 LTS or another release explicitly validated against the upstream build scripts.
- CPU: 16–32 vCPUs for a practical build host.
- RAM: 64 GB.
- Persistent SSD/NVMe volume: at least 500 GB to leave room beyond the 400 GB baseline.
- Separate persistent storage or object storage for final artifacts and logs.
- SSH access with key-based authentication.

A smaller VM can be used for source inspection and dependency experiments, but should not be treated as a reliable full-build machine. Avoid starting a full source sync until the VM's attached disk is confirmed to have enough free space.

## 8. Cost controls before provisioning

- Choose an hourly-billed VM if the provider supports it.
- Stop or terminate compute when not building; check whether attached disks continue to incur charges.
- Set a billing budget/alert before provisioning.
- Avoid GPU instances: this Android build is a CPU/RAM/storage workload, not a GPU workload.
- Do not enable automatic snapshots of private EFS or personal backup files.
- Do not store private firmware or EFS on a shared/public bucket.

Do not provision a VM until the user confirms the cloud provider and an acceptable spending limit.
