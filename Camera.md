# Camera

The ROM ships Aperture with device patches, on top of the stock Samsung camera HAL.

## Framework changes
- `frameworks_av` 0001: exposes the Samsung remosaic (high resolution) JPEG sizes. The HAL only accepts them with Samsung's `cameraClient` session parameter, which the patch adds. Without it, requesting the full resolution powers the phone off.
- `frameworks_av` 0002: exposes the 60 fps video modes. The first request after a stream reconfiguration is capped to 30 fps, so the HAL restarts cleanly in 60 fps mode.
- `frameworks_av` 0003: adds the auxiliary cameras (macro) through `ISehCameraProvider::getCameraIdListAll` and treats them as public cameras.

## Aperture
- High resolution photo toggle: full sensor resolution on the main camera (50 MP). It locks zoom at 1x, 4:3 and JPEG while enabled.
- Macro mode for the macro camera.
- Only frame rates that the selected quality and lens can record are offered, with a fallback to the closest lower frame rate.
- Lenses that cannot record the selected video mode are hidden.
- Video preview is kept in 16:9.

## Limits
- 60 fps video is available in 16:9 only, on lenses that support it.
- Camera IDs that crash the HAL or have no use (3, 4, 23, 50, 52) are hidden in Aperture.
- Ultra HDR (JPEG_R) is disabled (`ro.camera.disableJpegR=true`).
