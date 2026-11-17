# Device and partitions

## Build
- LineageOS 24.0, Android 17
- Product: `lineage_a14`
- Vendor blobs: A145FXXSEDZF2
- Build fingerprint: stock A145FXXSEDZF2
- Kernel: [langsdorffkernel](https://github.com/clangsdorff/langsdorffkernel) `no-oc-root` branch (no overclock, no root), Linux 5.10.272, `a14noavb_defconfig`, built with clang r450784d
- GApps: MindTheGapps

## Partitions
- Non A/B, dynamic partitions. `super` is 7717519360 bytes.
- Inside `super`: `system` (with `system_ext`), `system_dlkm`, `vendor`, `vendor_dlkm`, `product`, `odm`. All EROFS.
- `boot` 64 MB, `init_boot` 16 MB, `vendor_boot` 32 MB, boot header v4. `dtbo` 8 MB.
- `recovery` 104 MB, LineageOS Recovery, boot header v2.
- `userdata` f2fs with file based encryption (`aes-256-xts`, metadata encryption) and f2fs compression.

## Recovery
The recovery initializes USB through configfs, so ADB sideload works, and feeds the hardware watchdog with `watchdogd` so the phone does not reboot while sideloading.

## Removed components
The Exynos 850 has no pKVM support and no NPU. The virtualization APEX (AVF), the Linux terminal, `aiseal` and `npumanager` are removed from the build and their framework clients are dropped.
