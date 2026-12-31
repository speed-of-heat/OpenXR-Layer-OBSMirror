**Unofficial community build. Not released or endorsed by elliotttate.**

OpenXR OBS Mirror **v0.3.0-beta.15** layer, plus:
- [PR #27](https://github.com/elliotttate/OpenXR-Layer-OBSMirror/pull/27): quad layers (OpenKneeboard, game UI) no longer blank the mirror, and quads line up in right-eye capture.
- Swapchain teardown waits for in-flight mirror copies and logs `Teardown of mirrored swapchain ...` (diagnosing the WRC stage-end GPU hang reported on #28/#27).
- **pr27.2:** extra `[trace]` log lines (with millisecond timestamps) when the runtime's `xrDestroySwapchain` returns, and for the next 10 `xrEndFrame` calls after any swapchain is destroyed, to pinpoint where the WRC stage-end hang starts (#28).
- **pr27.3:** the trace now runs for 3 s after a swapchain that was composited as a quad is destroyed (one `[trace] frame` line per frame, including device-removed status for the app's and the mirror's devices), and logs every out-of-window quad copy.
- **pr27.4:** keeps a rolling buffer of the last ~5 s of frames (app-queue and mirror GPU fence progress) and dumps it as `[ring]` lines when a quad-composited swapchain is destroyed; per-frame trace lines include the same GPU progress.
- **pr27.5:** enables D3D12 DRED (breadcrumbs + page-fault reporting) before the game creates its device, names the runtime's swapchain images and the mirror's copies, and runs a watchdog thread that polls both devices every 10 ms and logs `[watchdog]` / `[dred]` lines the moment a device is removed. Adds an A/B switch that releases mirror references and defers the runtime's destroy of quad swapchains.
- **pr27.6:** adds `DiagPassthroughQuadSwapchains`, which leaves quad swapchains completely untouched by the layer (A/B for #28).

### Diagnostic switches (HKCU\Software\OpenXR-OBSMirror, DWORD)
- `DiagDeferQuadDestroyFrames` (default `0` = off). For example, `90` releases the mirror's references at once and lets the runtime destroy the quad swapchain about 1 s later:
  `reg add HKCU\Software\OpenXR-OBSMirror /v DiagDeferQuadDestroyFrames /t REG_DWORD /d 90 /f`
- `DiagEnableDRED` (default `1`) and `DiagWatchdog` (default `1`): set to `0` to turn either off.
- `DiagPassthroughQuadSwapchains` (pr27.6, default `0`). Set to `1` and the layer stops touching any swapchain the first time it's submitted as a quad layer: no copies, no shared textures, no mirroring. Swapchains created later with identical parameters are never tracked at all. Quads won't appear in the recording.
  `reg add HKCU\Software\OpenXR-OBSMirror /v DiagPassthroughQuadSwapchains /t REG_DWORD /d 1 /f`

Layer only: use it with the official **v0.3.0-beta.15** install (OBS plugin and Control Center). The layer reports `v0.3.0-beta.15-pr27.6` in its log.

### Install
1. Install official v0.3.0-beta.15 first, and close OBS, the Control Center and the VR game.
2. Back up, then replace `XR_APILAYER_NOVENDOR_OBSMirror.dll` and `XR_APILAYER_NOVENDOR_OBSMirror.json` in **both**:
   - `C:\Program Files\OpenXR OBS Mirror\bin\x64\Release`
   - `%LOCALAPPDATA%\OpenXR-OBSMirror` (the Control Center restores its stored copy from here if you skip it)
3. Start the game and check `%LOCALAPPDATA%\XR_APILAYER_NOVENDOR_OBSMirror.log` for `v0.3.0-beta.15-pr27.6`.

To undo it, restore your backups or reinstall beta.15. Check the files against `SHA256SUMS.txt`.
