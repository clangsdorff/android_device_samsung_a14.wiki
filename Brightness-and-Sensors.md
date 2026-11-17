# Brightness and sensors

## Auto brightness
The auto brightness behaviour is ported from One UI instead of using the AOSP defaults.
- The stock lux to brightness curve (0 to 4000 lux) and the stock lux hysteresis tables are in the framework overlay.
- `frameworks_base` patch 0008 adds the stock ambient light filtering, so the screen does not jump on small lux changes.
- `frameworks_base` patch 0012 ports the stock user brightness offset. Moving the slider while auto brightness is on shifts the curve the same way One UI does, instead of the AOSP gamma correction.
- The stock light sensor is used, with the same sampling rate as One UI.

## Outdoor mode
Settings > Display > Outdoor mode. It locks the backlight to the panel's high brightness range for use in direct sunlight. It uses the `ISunlightEnhancement` interface of the Lineage light HAL (`hardware_samsung` patches 0001 and 0002).

## Double tap to wake
The stock Samsung power HAL ignores double tap to wake. `frameworks_base` patch 0007 sends the `aot_enable` command directly to Samsung's sysinput HAL when the setting changes. Patch 0001 tells the touch controller about display power changes, which prevents a black screen after waking with a double tap.

## Screen attention
Screen attention keeps the screen on while you look at it. The `ScreenAttention` service checks the front camera 5 seconds before the screen dims, and a positive result counts as user activity (`frameworks_base` patch 0003). It is enabled by default and also used by Adaptive sleep.

## Sensors
Sensors run through the Samsung sensors multihal (`android.hardware.sensors-service.samsung-multihal`).
