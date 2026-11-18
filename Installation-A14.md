# Installation (Galaxy A14 4G, SM-A145F / SM-A145M)

**Only for SM-A145F / SM-A145M. A13 users: go to [Installation (A13)](Installation-A13).**

**This wipes all data on the phone, including internal storage. Back up first.**

## What you need
- A Windows PC with [Odin3](https://xdaforums.com/t/patched-odin-3-13-1.3762572/) and the [Samsung USB drivers](https://developer.samsung.com/android-usb-driver)
- `adb` from [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Extract the zip, open a terminal (cmd) in that folder.
- A good USB cable, the phone charged above 50%
- A14 [bootloader unlocked](Unlocking-the-Bootloader)

## Download
Open the A14 releases: **https://github.com/clangsdorff/ota/releases?q=a14-&expanded=true**

Take the newest release that starts with `a14-`. Download these two files from it:
- `lineage-a14-recovery.tar.md5` (LineageOS Recovery and a disabled vbmeta, nothing else is needed)
- `lineage-24.0-<date>-UNOFFICIAL-a14.zip`

Check that both names have `a14` in them. Do not extract them.

## 1. Flash the recovery
1. Power off the phone. Hold Volume Up + Volume Down and plug in the USB cable. Press Volume Up once to continue to Download mode.
2. Open Odin on the PC. The box at the top left turns blue (COM).
3. Click **AP** and select `lineage-a14-recovery.tar.md5`. Leave BL, CP and CSC empty.
4. Open **Options** and untick **Auto Reboot**.
5. Click **Start**. Wait for **PASS**.
6. Hold Volume Down + Power until the screen turns off. As soon as it turns off, switch to Volume Up + Power, with the USB cable still plugged in. Release when the LineageOS Recovery screen shows up.

**Do not let the phone boot into One UI before this.** One UI puts the stock recovery back and you need to start from step 1 again.

## 2. Format data
1. In the recovery, select **Factory reset** > **Format data/factory reset**, confirm.
2. Go back to the main menu.

Touch works in the recovery. Volume keys and Power work too.

## 3. Install the ROM
1. Select **Apply update** > **Apply from ADB**.
2. On the PC, in the platform-tools folder, run:
```
adb sideload lineage-24.0-<date>-UNOFFICIAL-a14.zip
```
Write the real file name (or drag the zip into the terminal). On Windows, if it says `adb` is not found, use `.\adb`.

3. The PC shows a percent and stops at around 47%. That is normal. Wait until the phone says it is done.
4. Select **Reboot system now**.

The first boot takes up to 10 minutes. GApps are already included, do not flash a GApps package.

## Next updates
See [Updating](Updating). You never need to repeat this page for updates.

## Going back to stock
Flash a full stock firmware for SM-A145F / SM-A145M with Odin (BL, AP, CP, CSC, not HOME_CSC).
