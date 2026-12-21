# T560 Lite OS

A community-oriented development project for a lightweight Android-based operating system targeting the Samsung Galaxy Tab E 9.6 Wi-Fi (SM-T560, codename `gtelwifi`).

> **Status: Experimental / under development.**
>
> This repository is not a ready-to-install ROM. No release is currently provided. Do not flash builds from this project on a daily-use device.

## Project goals

- Explore a maintainable, lightweight system for the SM-T560.
- Document device hardware, kernel and device-specific components.
- Improve stability, performance and compatibility through repeatable testing.
- Separate redistributable source code from proprietary device files.

## Target device

| Property | Target |
|---|---|
| Model | Samsung Galaxy Tab E 9.6 Wi-Fi |
| Model number | SM-T560 |
| Device codename | `gtelwifi` |
| SoC | Spreadtrum / Unisoc SC7730SE |
| CPU architecture | 32-bit ARM (ARMv7) |
| GPU | Mali-400 MP2 |

Hardware details and support status are documented in [docs/HARDWARE.md](docs/HARDWARE.md). See also the [kernel 3.10.103 source audit](docs/KERNEL_3_10_103_SOURCE_AUDIT.md), the [CPU hotplug controller source audit](docs/KERNEL_HOTPLUG_CONTROLLER_AUDIT.md), the [Spreadtrum hotplug control-flow audit](docs/SPRD_HOTPLUG_CONTROL_FLOW_AUDIT.md), the [original hotplug analysis](docs/T560-HOTPLUG-ANALYSIS.md) and the [Balanced CPU hotplug policy](docs/CPU_HOTPLUG_BALANCED_V1.md). See also the [upstream technical and license review](docs/UPSTREAM_REVIEW.md), the [device tree audit](docs/DEVICE_TREE_AUDIT.md) and the [preliminary build guide](docs/BUILD_GUIDE.md).

## Development roadmap

1. Audit the upstream device tree, kernel, patches and build instructions.
2. Review licenses and identify proprietary components that must not be redistributed.
3. Establish a reproducible build environment and document the process.
4. Build and validate images without flashing them to the target device.
5. Test recovery, core hardware, stability and application compatibility.
6. Publish a release only after the required checks have passed.

## Upstream research

The initial technical reference is [denizkoekden/gtelwifi-mainline](https://github.com/denizkoekden/gtelwifi-mainline), branch `lineageos`. It is an experimental upstream project, not automatically endorsed or maintained by this repository. Its code, patches and build outputs must be reviewed individually before reuse.

## Safety and privacy

- Never commit EFS images, partition backups, personal data, device identifiers, private logs or full-device dumps.
- Do not upload proprietary Samsung firmware, vendor binaries or extracted blobs unless redistribution is explicitly permitted by the applicable license.
- Keep personal backups offline and secure.
- Do not flash experimental images until the device-specific installation procedure and recovery path have been verified.

## Contributions

Issues and technical reports are welcome. Include the exact device model, build identifier, reproduction steps and relevant non-sensitive logs. Remove serial numbers, IMEI values, MAC addresses and other identifiers before sharing logs.

## Disclaimer

This is an independent community development project. It is not affiliated with, sponsored by or endorsed by Samsung or Google. Android and other referenced names are trademarks of their respective owners.

---

# Español

T560 Lite OS es un proyecto de desarrollo comunitario orientado a explorar un sistema Android ligero para la Samsung Galaxy Tab E 9.6 Wi-Fi (SM-T560, nombre de dispositivo `gtelwifi`).

**Estado:** experimental y en desarrollo. Este repositorio todavía no contiene una ROM lista para instalar.

El objetivo es documentar el hardware, revisar el código base, construir de forma reproducible y validar estabilidad y compatibilidad antes de publicar cualquier versión instalable. No se deben subir copias de seguridad, imágenes EFS, datos personales ni archivos propietarios sin autorización de distribución.
