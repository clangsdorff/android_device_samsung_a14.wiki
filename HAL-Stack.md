# HAL stack

The vendor partition is stock A145FXXSEDZF2. Most HAL services are replaced with open source LineageOS, Pixel or `slsi-linaro` implementations that load the stock libraries.

| Area | Service |
|---|---|
| Audio | AOSP audio HAL + Samsung ABOX, USB, remote submix |
| Bluetooth | AOSP Bluetooth HAL |
| Camera | Stock Samsung camera provider |
| Codec2 | `slsi-linaro` Codec2 |
| Fingerprint | Lineage AIDL fingerprint on `libbauthserver` |
| Gatekeeper | Lineage TEEGRIS gatekeeper |
| GNSS | Stock Samsung GNSS |
| Graphics | `slsi-linaro` composer and allocator |
| Health | LineageOS health with charging control |
| Light | Lineage Samsung light with sunlight enhancement |
| Memtrack | `slsi-linaro` memtrack |
| NFC | Samsung SLSI NFC |
| Power | Pixel `libperfmgr` |
| RIL | Stock `libsec-ril`, `cbd` from source |
| Sensors | Samsung sensors multihal |
| Thermal | Pixel thermal |
| USB | Samsung USB and USB gadget |
| Vibrator | Lineage Samsung vibrator |
| Wi-Fi | AOSP Wi-Fi HAL on stock `libwifi-hal` |

The stock Samsung dumpstate and thermal HIDL services are not shipped. Each HAL lives in its own Soong namespace, so the stock and open source versions do not conflict at build time.
