# Display and performance

## Rendering
- SurfaceFlinger RenderEngine and HWUI run on Vulkan (`debug.renderengine.vulkan`, `ro.hwui.use_vulkan`), Mali Vulkan 1.3.
- Graphics composer and allocator are the open source `slsi-linaro` HALs, built from source.

## SurfaceFlinger
- Phase offsets are set as durations so late SurfaceFlinger and late app work fit in a single 60 Hz vsync: `debug.sf.late.sf.duration=6100000`, `debug.sf.late.app.duration=10500000`, early and earlyGl at 16.6 ms.
- ADPF CPU hints are enabled for HWUI and SurfaceFlinger (`debug.hwui.use_hint_manager=true`, `debug.sf.enable_adpf_cpu_hint=true`), so the power HAL boosts the CPU while frames are being drawn.
- GL backpressure off, background blur off, frame rate override off. SurfaceFlinger is allowed on all 8 cores.

## Power HAL
- Pixel `libperfmgr` power HAL with an Exynos 850 `powerhint.json`.
- Interaction boost keeps the CPU at 1742 MHz or higher while touching and scrolling.
- The GPU max frequency limit is removed at boot.
- The minimum CPU frequency is applied through Samsung's `ufc` node, which the EMS scheduler respects.
- The camera switches to the EMS camera tuning mode while streaming and resets it when the camera HAL starts.
- top-app uclamp min and `sched_pelt_multiplier=2` are set at boot for faster frequency ramp up.

## ART
- Userfaultfd GC is enabled (`PRODUCT_ENABLE_UFFD_GC`), supported by the 5.10 kernel.
- Framework and system apps are preopted at build time.
- Pinner service keeps `framework.jar`, `services.jar`, `core-oj`, `core-libart`, SystemUI and SurfaceFlinger in memory.
- Apps can be compiled on demand from [ROM settings](ROM-Settings#optimize-apps-now).

## CPU target
The Cortex-A55 cores in the Exynos 850 do not implement the dotprod extension. The tree builds native code with `TARGET_CPU_VARIANT := cortex-a53` so the compiler never emits `udot`/`sdot` instructions, which crash with SIGILL on this SoC. dex2oat still targets `cortex-a55`.

## Thermal
Pixel thermal HAL with a device specific `thermal_info_config.json`.
