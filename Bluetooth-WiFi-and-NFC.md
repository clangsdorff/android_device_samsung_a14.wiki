# Bluetooth, Wi-Fi and NFC

## Bluetooth
- Open source Bluetooth HAL on the stock Samsung firmware.
- Bluetooth call audio: the S612 controller rejects every eSCO setup with status `0x1F` when the transport unit size is 0, and legacy SCO has no audio. `packages_modules_Bluetooth` 0001 sets the eSCO transport unit size to 16, which fixes call audio on Bluetooth headsets and car kits.
- Enabled profiles: A2DP source, AVRCP target, HFP AG, HID host and device, PAN, MAP, PBAP, SAP, OPP, GATT, ASHA.
- LE Audio profiles are disabled, the controller does not support them.

## Wi-Fi
- Open source Wi-Fi HAL and service on the stock Android 15 `libwifi-hal`.
- `hardware_interfaces` 0002 realigns the `wifi_hal_fn` function table. The stock Android 15 library has no RTT v4 entries, and without the fix the Android 17 Wi-Fi HAL crashes.
- Hotspot: 802.11ac, automatic channel selection, up to 16 clients, 5 GHz.
- Fast BSS transition and MAC randomization are enabled.

## NFC
- Samsung SLSI NFC HAL.
- On SKUs without NFC hardware, the NFC feature is removed at boot so the toggle does not show up.
- No eSE support.

## USB
Samsung USB and USB gadget HALs.
