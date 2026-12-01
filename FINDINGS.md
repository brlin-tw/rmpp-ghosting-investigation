<!--
SPDX-FileCopyrightText: 2026 林博仁(Buo-ren Lin) <buo.ren.lin@gmail.com>
SPDX-License-Identifier: CC-BY-SA-4.0+
-->
# Investigation Findings

## Device & Software Environment

* **Device**: reMarkable Paper Pro (`imx8mm-ferrari`, Gallery 3 color e-ink panel)
* **OS / Firmware**: Codex Linux `6.0.112 (wrynose)`, `IMG_VERSION="3.29.1.0"` (enrolled in `External_Beta` update channel; `PreviousVersion=3.28.0.172`)
* **Kernel**: `6.12.49+git-imx8mm-ferrari-geadc2c7b4701` (`#1 SMP PREEMPT Thu Oct 15 06:50:01 UTC 2026`)
* **Waveform**: `/usr/share/remarkable/GAL3_AAB09M_IDF201_AC118TC1F2_AD1004-LHA_TC.eink`
* **Installed UI Modifications (`xovi`)**:
    - `xochitl.service` runs with `LD_PRELOAD=/home/root/xovi/xovi.so` via `/etc/systemd/system/xochitl.service.d/00-xovi.conf`.
    - Loaded `xovi` extensions in `/home/root/xovi/extensions.d/`: `appload.so`, `librarian.so`, `qt-resource-rebuilder.so`, `xovi-message-broker.so`.
    - `qt-resource-rebuilder` (`/home/root/xovi/exthome/qt-resource-rebuilder/`) applies:
        + `ghostbuster.qmd`: Patches `/qml/device/view/documentview/SceneViewGestures.qml` to add a 5-finger tap `TouchAreaClickFilter` (`objectName: "ghost-buster"`) that calls `ghostBuster.forceClearNow("5-finger gesture")`. This is a manual workaround, not the cause of the ghosting.
        + `hideDevModeIcon.qmd`: Hides `StatusIndicatorIcon` in the status bar.

## Ruled-Out Causes

1. **Temperature sensor fault**: E-ink waveforms depend on panel temperature, but `/sys/class/hwmon/hwmon8/temp1_input` (`rm_hwmon_temp`) reports `30300` (30.3°C), matching `max1726x_battery` (29.0°C) and `max77963_bat` (30.0°C).
2. **PMIC rail / VCOM misconfiguration**: `xochitl` initializes PMIC rails cleanly (`6.0, 12.0, 24.0, -6.0, -12.0, -24.0`, `PDD duration to 30000ms`), and `/sys/devices/platform/cumulus-panel/` reports expected values (`vpdd=3000000`, `vpos1/2/3=6000000/12005000/24015000`, `vneg1/2/3=6000000/12005000/24015000`, `vcom=507600`).
3. **Waveform loading failure**: `xochitl` logs `Loading waveforms from: /usr/share/remarkable/GAL3_AAB09M_IDF201_AC118TC1F2_AD1004-LHA_TC.eink` with no waveform search/load errors.
4. **Custom gesture (`ghostbuster.qmd`) interference**: Decoding `ghostbuster.qmd` against `/home/root/xovi/exthome/qt-resource-rebuilder/hashtab` confirms it only injects a 5-finger tap handler in `SceneViewGestures.qml` calling `ghostBuster.forceClearNow("5-finger gesture")`.

## Root Cause Analysis (`xochitl` 3.29.1.0 & Firmware Regression)

Inspection of `/usr/bin/xochitl` (`3.29.1.0` beta) reveals how ghosting control is implemented on the reMarkable Paper Pro:

1. **No periodic background refresh in `GhostBuster_Gallery3`**:
    - `xochitl` exposes the `ghostBuster` QML singleton (`xofm::modules::ghostbuster::GhostBuster_Gallery3`, inheriting `IGhostBuster`).
    - Its QML-callable methods are `userRequestedClear(delayMs)`, `forceClearNow(...)`, `viewChange(ViewChangeMode)`, and `retailRefresh()`.
    - `retailRefresh()` only triggers a full `FactoryReset` clear every 300 calls (for retail demo mode). There is **no periodic deghosting timer** for normal interactive use.
    - `viewChange(ViewChangeMode)` calls `EPFramebufferAcep2::clearGhosting(BlinkLater = 1)`, which sets an atomic pending-blink flag (`[fb + 0xd0] = 1`) so that the next `EPFramebufferAcep2::updateRegion` call performs a full-screen blink (`QImage::rect()`).
    - However, `IGhostBuster::ViewChangeMode` only covers global/modal transitions (`SettingsOpened`, `SettingsClosed`, `SetupCompleted`, `SetupStarted`, `ShareByEmailOpened`, `ShareByEmailClosed`, `SplashScreenClosed`, `PincodeClosed`, `DocumentViewDialogOpened`, `DocumentViewDialogClosed`). Normal navigation, scrolling, and folder/document list updates in the **main (non-reader) interface** do not trigger `viewChange()` or `clearGhosting()`.
2. **Partial updates without deghosting in the main interface**:
    - Unless `BlinkLater` (`[fb + 0xd0]`) is set or `forceClearNow()`/`userRequestedClear()` is explicitly called, `EPRenderLoop` renders UI damage via `EPFramebufferAcep2::updateRegion` with `fullRefresh = 0`.
    - Consequently, repeated partial updates in the main (non-reader) interface accumulate ghosting indefinitely without periodic full refreshes.
3. **Why the reader interface is less affected**:
    - The reader interface (`DocumentView` / `DeviceSceneView`) actively manages display modes (`ScreenModeItem`, `DeviceSceneViewBehavior`) and emits `DocumentViewDialogOpened`/`DocumentViewDialogClosed` transitions, triggering `BlinkLater` refreshes more frequently than the main interface.
4. **Firmware 3.29.x regression context**:
    - The device was upgraded from `3.28.0.172` to beta `3.29.1.0`. Firmware `3.29` (`3.29.0`/`3.29.1`) on the reMarkable Paper Pro has widespread community reports of severe ghosting and color artifacting regressions, prompting community workarounds such as `ghostbuster.qmd` (5-finger manual refresh) and *GhostGuard*.

## Recommended Next Steps

1. **Verify stock vs. `xovi` behavior** (optional): Temporarily run `/home/root/xovi/stock` (which unmounts the `xochitl.service.d` drop-in and restarts `xochitl` without `LD_PRELOAD`) to confirm whether `appload.so`/`qt-resource-rebuilder.so` has any secondary effect, then restore with `/home/root/xovi/start`.
2. **Capture live `GhostBuster` / `EPFramebuffer` debug logs** (optional): Restart `xochitl` temporarily with `QT_LOGGING_RULES="xofm.libs.ghostbuster*=true;xofm.modules.ghostbuster*=true;rm.framebuffer*=true"` to observe exact `viewChange` and `clearGhosting` triggers during main UI vs. reader navigation.
3. **Mitigation**:
    - A global 5-finger swipe-right gesture QMD patch is provided at [mitigations/ghostbuster-global.qmd](mitigations/ghostbuster-global.qmd). It patches `/qt/qml/xofm/modules/gestures/global/qml/GesturesWindow.qml` to add a `TouchAreaSwipeFilter` (`globalGhostbusterFilter`) bound to the global `root.touchArea` that calls `EPFramebuffer.clearGhosting(EPFramebuffer.BlinkNow)` on a 5-finger horizontal swipe—covering the main (non-reader) interface as well as global views without triggering single-tap actions on underlying UI elements.
    - To install on the device, copy `mitigations/ghostbuster-global.qmd` to `/home/root/xovi/exthome/qt-resource-rebuilder/` and restart `xochitl` (`systemctl restart xochitl`). Note: `ghostbuster.qmd` (5-finger tap in the reader) can remain installed alongside `ghostbuster-global.qmd` without conflicting gestures.
    - Alternatively, opt out of the `3.29.1.0` beta or wait for an upstream reMarkable OS update addressing the `3.29` Gallery 3 ghosting regression.
