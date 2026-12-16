**Unofficial community build. Not released or endorsed by elliotttate.**

OpenXR OBS Mirror **v0.3.0-beta.15** layer, plus:
- [PR #27](https://github.com/elliotttate/OpenXR-Layer-OBSMirror/pull/27): quad layers (OpenKneeboard, game UI) no longer blank the mirror, and quads line up in right-eye capture.
- Swapchain teardown waits for in-flight mirror copies and logs `Teardown of mirrored swapchain ...` (diagnosing the WRC stage-end GPU hang reported on #28/#27).
- **pr27.2:** extra `[trace]` log lines (with millisecond timestamps) when the runtime's `xrDestroySwapchain` returns, and for the next 10 `xrEndFrame` calls after any swapchain is destroyed, to pinpoint where the WRC stage-end hang starts (#28).
- **pr27.3:** the trace now runs for 3 s after a swapchain that was composited as a quad is destroyed (one `[trace] frame` line per frame, including device-removed status for the app's and the mirror's devices), and logs every out-of-window quad copy.
- **pr27.4:** keeps a rolling buffer of the last ~5 s of frames (app-queue and mirror GPU fence progress) and dumps it as `[ring]` lines when a quad-composited swapchain is destroyed; per-frame trace lines include the same GPU progress.

Layer only: use it with the official **v0.3.0-beta.15** install (OBS plugin and Control Center). The layer reports `v0.3.0-beta.15-pr27.4` in its log.

### Install
1. Install official v0.3.0-beta.15 first, and close OBS, the Control Center and the VR game.
2. Back up, then replace `XR_APILAYER_NOVENDOR_OBSMirror.dll` and `XR_APILAYER_NOVENDOR_OBSMirror.json` in **both**:
   - `C:\Program Files\OpenXR OBS Mirror\bin\x64\Release`
   - `%LOCALAPPDATA%\OpenXR-OBSMirror` (the Control Center restores its stored copy from here if you skip it)
3. Start the game and check `%LOCALAPPDATA%\XR_APILAYER_NOVENDOR_OBSMirror.log` for `v0.3.0-beta.15-pr27.4`.

To undo it, restore your backups or reinstall beta.15. Check the files against `SHA256SUMS.txt`.
