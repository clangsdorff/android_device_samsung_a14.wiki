# Installation (Galaxy A13, SM-A135F / SM-A135M)

**Only for SM-A135F / SM-A135M. A14 users: go to [Installation (A14)](Installation-A14).**

**This wipes all data on the phone, including internal storage. Back up first.**

## What you need
- A Windows PC with [Odin3](https://xdaforums.com/t/patched-odin-3-13-1.3762572/) and the [Samsung USB drivers](https://developer.samsung.com/android-usb-driver)
- `adb` from [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Extract the zip, open a terminal (cmd) in that folder.
- A good USB cable, the phone charged above 50%
- A13 [bootloader unlocked](Unlocking-the-Bootloader)
- The stock firmware of your phone (the same version that is installed, see below)
- [7-Zip](https://www.7-zip.org), [lz4 for Windows](https://github.com/lz4/lz4/releases) (`lz4_win64_*.zip`) and the hex editor [HxD](https://mh-nexus.de/en/hxd/)

## Download
Open the A13 releases: **https://github.com/clangsdorff/ota/releases?q=a13-&expanded=true**

Take the newest release that starts with `a13-`. Download these two files from it:
- `lineage-a13-recovery.tar.md5` (LineageOS Recovery)
- `lineage-24.0-<date>-UNOFFICIAL-a13.zip`

Check that both names have `a13` in them.

## 1. Make a patched vbmeta
The A13 needs **your own stock vbmeta with verification turned off**. A generic disabled vbmeta (made with `--flags 3`) does not flash on the A13, and no vbmeta comes with the recovery. You make it once from the stock firmware.

1. On One UI, open Settings > About phone > Software information and write down the **Build number** (for example `A135FXXSAEXX1`, yours is different).
2. Download the stock firmware with exactly that build number for SM-A135F / SM-A135M, from [samfw.com](https://samfw.com) or with [Bifrost](https://github.com/zacharee/SamloaderKotlin). Extract the firmware zip.
3. Open the `AP_...tar.md5` file with 7-Zip (right click > 7-Zip > Open archive) and copy `vbmeta.img.lz4` out of it to a folder. If it is not in AP, look in `BL_...tar.md5`.
4. Put `lz4.exe` in the same folder, open a terminal there and run:
```
lz4 -d vbmeta.img.lz4 vbmeta.img
```
5. Open `vbmeta.img` in HxD. Press **Ctrl+G**, type `7B`, select **hex**, OK. The cursor goes to offset `7B`. The byte there is `00`.
6. Type `03` over it. Only that one byte changes, the file size stays the same. Save (Ctrl+S).
7. Check: offsets `78 79 7A 7B` now read `00 00 00 03`.

## 2. Make one tar for Odin
1. Open `lineage-a13-recovery.tar.md5` with 7-Zip and extract `recovery.img` into the same folder as your patched `vbmeta.img`.
2. Select **both** `recovery.img` and `vbmeta.img`, right click > 7-Zip > Add to archive.
3. Archive format: **tar**. Name it `a13-recovery-vbmeta.tar`. OK.

## 3. Flash the recovery
1. Power off the phone. Hold Volume Up + Volume Down and plug in the USB cable. Press Volume Up once to continue to Download mode.
2. Open Odin. The box at the top left turns blue (COM).
3. Click **AP** and select `a13-recovery-vbmeta.tar`. Leave BL, CP and CSC empty.
4. Open **Options** and untick **Auto Reboot**.
5. Click **Start**. Wait for **PASS**.
6. Hold Volume Down + Power until the screen turns off. As soon as it turns off, switch to Volume Up + Power, with the USB cable still plugged in. Release when the LineageOS Recovery screen shows up.

**Do not let the phone boot into One UI before this.** One UI puts the stock recovery back and you need to start from step 3 again.

If Odin fails on vbmeta, the vbmeta is not from your exact build number. Go back to step 1.

## 4. Format data
1. In the recovery, select **Factory reset** > **Format data/factory reset**, confirm.
2. Go back to the main menu.

Touch works in the recovery. Volume keys and Power work too.

## 5. Install the ROM
1. Select **Apply update** > **Apply from ADB**.
2. On the PC, in the platform-tools folder, run:
```
adb sideload lineage-24.0-<date>-UNOFFICIAL-a13.zip
```
Write the real file name (or drag the zip into the terminal). On Windows, if it says `adb` is not found, use `.\adb`.

3. The PC shows a percent and stops at around 47%. That is normal. Wait until the phone says it is done.
4. Select **Reboot system now**.

The first boot takes up to 10 minutes. GApps are already included, do not flash a GApps package.

From now on the ROM writes its own vbmeta on every update, you dont need the patched one again.

## A13 differences
Everything on [Features](Features) works on the A13 too, except:
- Auto brightness uses the front camera, the A13 has no usable light sensor.
- The phone shows up as Galaxy A14 (SM-A145F) in settings and apps. This is normal. For updates and downloads you still use the **a13** files.

## Next updates
See [Updating](Updating). You never need to repeat this page for updates.

## Going back to stock
Flash a full stock firmware for SM-A135F / SM-A135M with Odin (BL, AP, CP, CSC, not HOME_CSC).
