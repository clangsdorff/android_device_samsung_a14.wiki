# Fingerprint and input

## Fingerprint
- Open source AIDL fingerprint HAL on Samsung's `libbauthserver`.
- Side mounted sensor in the power button.
- Gatekeeper waits for the TEEGRIS daemon before starting (`hardware_samsung` 0004), so the PIN is accepted right after boot.

## Fingerprint gestures
Swiping down and up on the sensor opens and closes the notification panel. The sensor reports swipes through the `uinput-sec-fp` input device. The keylayout maps them to `SYSTEM_NAVIGATION_DOWN`/`UP`. Enabled by default, Settings > System > Gestures.

## Keyboard
- Keyboard settings: a toggle to hide the back button below the keyboard in gesture navigation. The empty IME navigation bar is removed (`frameworks_base` 0004, `packages_apps_Settings` 0002).

## SystemUI
- Media chip in the status bar while media is playing (`frameworks_base` 0002).
- The legacy navigation bar space is removed when gesture navigation hides the pill.
- Known public volumes (SD card, USB) are not announced again on every boot.

## Launcher
- Themed icons switch in the Launcher settings (`packages_apps_Launcher3` 0001).

## Power menu
Advanced restart includes recovery, bootloader and download mode.
