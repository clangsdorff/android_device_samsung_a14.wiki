# Calls, IMS and SMS

## RIL
- Stock Samsung `libsec-ril`, with `cbd` and `secril_config_svc` built from source.
- `cbd` is patched to never write the modem NV files (`hardware_samsung_slsi-linaro_exynos` 0001), so a modem crash cannot corrupt EFS.
- `shims/libsec-ril` wraps `libsec-ril.so` and formats the SMSC address the way the framework expects.
- Default network mode: LTE/GSM/WCDMA.

## VoLTE, VoWiFi and video calling
- LineageOS generic IMS stack, with VoLTE, VT and Wi-Fi calling enabled in the device config.
- Carrier settings (`hardware_lineage_generic-ims` 0001-0003):
  - Samsung IMS registration and SIP timers.
  - About 160 carriers that are missing from the Pixel carrier list.
  - Error code maps for CS fallback.
- `frameworks_opt_telephony` 0002: when a failed IMS call is remapped to a CS retry, the call is redialed over CS instead of ending.
- ImsMedia plays call audio through the audio mixer (`packages_modules_ImsMedia` 0001), so switching between earpiece and speaker during a VoLTE call does not break the audio.

Whether VoLTE works depends on the carrier. Check Settings > Network & internet > SIMs.

## SMS
- SMS over IMS and CS both work.

## SIM contacts
- `frameworks_opt_telephony` 0001: SIM phonebook falls back to SIM_IO ADN when the modem rejects the capacity query, so SIM contacts load.
- `packages_apps_Contacts` 0001 and 0002: copy a contact to the SIM, and a writable account per SIM that stays in sync.

## APN
The Samsung APN list is imported into `vendor_apn` (0001).
