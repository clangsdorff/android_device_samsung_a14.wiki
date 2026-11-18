# Updating

Same on the A14 and the A13. No format is needed between builds.

## OTA (recommended)
1. Settings > System > Updater.
2. Tap the refresh button, then **Download** and **Install** on the new build.
3. The phone reboots to the recovery, installs the update and boots back by itself.

The Updater only shows builds for your phone. When an incremental package exists for your current build, only the changes are downloaded, otherwise the full zip.

## Manual
1. Download the new zip for **your** phone:
   - A14: https://github.com/clangsdorff/ota/releases?q=a14-&expanded=true
   - A13: https://github.com/clangsdorff/ota/releases?q=a13-&expanded=true
2. Power menu > Restart > Recovery.
3. **Apply update** > **Apply from ADB**, then on the PC:
```
adb sideload lineage-24.0-<date>-UNOFFICIAL-<a14 or a13>.zip
```
4. **Reboot system now**.
