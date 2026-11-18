# Galaxy A13 (SM-A135F)

Everything on the [Features](Features) page applies to the A13 build too, with these differences:
- Auto brightness uses the front camera, the A13 has no usable light sensor.
- The phone shows up as Galaxy A14 (SM-A145F) in settings and apps.

## Installation
1. Unlock the bootloader (see [Installation](Installation#unlocking-the-bootloader)).
2. Flash `lineage-a13-recovery.tar.md5` with Odin (AP slot, Auto Reboot off) and boot straight into the LineageOS Recovery (see [Flashing the recovery](Installation#flashing-the-recovery)).
3. Factory reset > Format data/factory reset and confirm.
4. Apply update > Apply from ADB, then on the PC run:
```
adb sideload lineage-24.0-<date>-UNOFFICIAL-a13.zip
```
5. Reboot system now.

The ROM zip also flashes vbmeta.

## Updating
Same as the A14, see [Updating](Installation#updating). OTA updates come from Settings > System > Updater.
