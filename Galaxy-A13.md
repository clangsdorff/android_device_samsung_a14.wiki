# Galaxy A13 (SM-A135F)

The A13 build (`lineage_a13`) uses the same device tree with an `a13/` overlay. Everything on the other pages applies, except the points below.

## Differences
- Kernel: [langsdorffkernel-a13](https://github.com/clangsdorff/langsdorffkernel-a13) (`no-oc-root`), `a13noavb_defconfig`.
- Vendor: [proprietary_vendor_samsung_a13](https://github.com/clangsdorff/proprietary_vendor_samsung_a13).
- Boot header v2, no `init_boot` or `vendor_boot`. `super` is 6308233216 bytes, `system_dlkm` and `vendor_dlkm` live inside `system` and `vendor`.
- No recovery image is built. Install with TWRP.
- The update zip writes `boot`, `dtbo` and `super`.
- The A13 has no usable front light sensor. Adaptive brightness uses a camera based light service instead (`frameworks_base` 0015, `CameraLightService`).
- 32-bit fingerprint HAL service, power button fingerprint config.
- NFC uses the NXP Samsung NFC HAL.
- The system reports itself as SM-A145F (`a14`) so both devices share one build fingerprint and one Play Integrity profile.

## Installation
1. Unlock the bootloader (see [Installation](Installation#unlocking-the-bootloader)).
2. Flash TWRP for the A13 with Odin (AP slot, Auto Reboot off) and boot straight into it.
3. Wipe > Format data, type `yes`.
4. Install `lineage-24.0-<date>-UNOFFICIAL-a13.zip`.
5. Reboot to system.
