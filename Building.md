# Building

1. Sync LineageOS 24.0:
```
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
```
2. Copy [`local_manifests/a14.xml`](https://github.com/clangsdorff/android_device_samsung_a14/blob/dev/local_manifests/a14.xml) to `.repo/local_manifests/` and sync:
```
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```
3. Apply the tree patches:
```
./device/samsung/a14/patches/apply.sh
```
4. Build:
```
source build/envsetup.sh
breakfast a14
m bacon
```

The local manifest pulls the device tree, the vendor trees, the kernel, the kernel clang and MindTheGapps.

## Sources
- Device tree: https://github.com/clangsdorff/android_device_samsung_a14
- Vendor: https://github.com/clangsdorff/proprietary_vendor_samsung_a14
- Kernel: https://github.com/clangsdorff/langsdorffkernel (`no-oc-root`)

## Patches
Framework and app changes are kept as patches under [`patches/`](https://github.com/clangsdorff/android_device_samsung_a14/tree/dev/patches), one folder per project, applied by `apply.sh`.
