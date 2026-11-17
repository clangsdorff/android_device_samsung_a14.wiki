# Installation

**This wipes all data on the phone, including internal storage. Back up first.**

## Requirements
- Samsung Galaxy A14 4G (SM-A145F)
- Unlocked bootloader
- A Windows PC with Odin3 and the Samsung USB drivers
- `adb` from [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- From the release: `recovery.tar` and `lineage-24.0-<date>-UNOFFICIAL-a14.zip`

`recovery.tar` contains the LineageOS Recovery (`recovery.img`) and a vbmeta image with verification disabled (`vbmeta.img`), the same one shipped with [langsdorffkernel](https://github.com/clangsdorff/langsdorffkernel). The stock vbmeta does not accept a custom recovery. The ROM zip writes its own signed vbmeta during installation.

The bootloader binary version does not matter.

## Unlocking the bootloader
1. Enable Developer options (Settings > About phone > Software information, tap Build number 7 times).
2. Turn on OEM unlocking in Developer options.
3. Power off the phone. Hold Volume Up + Volume Down and plug in the USB cable to enter Download mode.
4. Long press Volume Up and confirm the unlock. The phone wipes itself and reboots.
5. Go through the setup once, connect to the internet and check that OEM unlocking is still enabled and greyed out.

## Flashing the recovery
1. Enter Download mode again (step 3 above).
2. Open Odin, put `recovery.tar` in the AP slot. It flashes `recovery` and `vbmeta`.
3. In Options, untick Auto Reboot. Press Start.
4. When Odin shows PASS, hold Volume Down + Power until the screen turns off, then immediately hold Volume Up + Power with the USB cable plugged in. Release when the LineageOS Recovery screen shows up.

Do not let the phone boot into One UI before entering the recovery, the stock system restores the stock recovery on boot.

## Installing the ROM
1. In the recovery, select Factory reset > Format data/factory reset and confirm.
2. Go back, select Apply update > Apply from ADB.
3. On the PC run:
```
adb sideload lineage-24.0-<date>-UNOFFICIAL-a14.zip
```
4. When it finishes, select Reboot system now.

The first boot takes a few minutes. GApps (MindTheGapps) are already included, do not flash a separate GApps package.

The update zip writes `boot`, `init_boot`, `vendor_boot`, `dtbo`, `vbmeta` and the dynamic partitions inside `super`.

## Updating
1. Reboot to recovery from the power menu (Restart > Recovery).
2. Apply update > Apply from ADB, then `adb sideload` the new zip.
3. Reboot system now. No format is needed between builds of the same version.

## Going back to stock
Flash a full stock firmware with Odin (BL, AP, CP, CSC, not HOME_CSC).
