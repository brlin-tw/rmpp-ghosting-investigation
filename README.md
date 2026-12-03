# reMarkable Paper Pro severe ghosting problem investigation

Investigate the potential cause of severe ghosting problem on the reMarkable Paper Pro e-ink tablet computer.

<https://gitlab.com/brlin/rmpp-ghosting-investigation>  
[![The GitLab CI pipeline status badge of the project's `main` branch](https://gitlab.com/brlin/rmpp-ghosting-investigation/badges/main/pipeline.svg?ignore_skipped=true "Click here to check out the comprehensive status of the GitLab CI pipelines")](https://gitlab.com/brlin/rmpp-ghosting-investigation/-/pipelines) [![GitHub Actions workflow status badge](https://github.com/brlin-tw/rmpp-ghosting-investigation/actions/workflows/check-potential-problems.yml/badge.svg "GitHub Actions workflow status")](https://github.com/brlin-tw/rmpp-ghosting-investigation/actions/workflows/check-potential-problems.yml) [![pre-commit enabled badge](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white "This project uses pre-commit to check potential problems")](https://pre-commit.com/) [![REUSE Specification compliance badge](https://api.reuse.software/badge/gitlab.com/brlin/rmpp-ghosting-investigation "This project complies to the REUSE specification to decrease software licensing costs")](https://api.reuse.software/info/gitlab.com/brlin/rmpp-ghosting-investigation)

## Symptoms

The following are the symptoms of this particular problem:

* Constant ghosting accumulation in the main(non-reader) interface, the system does not attempt to refresh the display periodically for some reason.
* In the reader interface, ghosting is less pronounced but still noticeable.  Manual refreshes(via custom gestures) are required to mitigate the effect.

## Findings

See [FINDINGS.md](FINDINGS.md) for the full investigation report.

Summary:
* Hardware sensors (`rm_hwmon_temp` at 30.3°C), `cumulus-panel` PMIC rails/VCOM, and the Gallery 3 waveform file load normally.
* The installed `ghostbuster.qmd` patch only adds a 5-finger manual refresh gesture (`ghostBuster.forceClearNow("5-finger gesture")`) in `SceneViewGestures.qml`.
* In `xochitl` (`3.29.1.0` beta), `GhostBuster_Gallery3` has no periodic refresh timer, and `IGhostBuster::ViewChangeMode` only triggers `BlinkLater` on modal/global transitions—not during normal main-interface (Navigator/library) browsing—causing partial updates in `EPFramebufferAcep2::updateRegion` to accumulate ghosting indefinitely.

## Mitigations

* [mitigations/ghostbuster-global.qmd](mitigations/ghostbuster-global.qmd): `qt-resource-rebuilder` QMD patch for `/qt/qml/xofm/modules/gestures/global/qml/GesturesWindow.qml` that binds a global 5-finger swipe-right gesture (`TouchAreaSwipeFilter`) to `EPFramebuffer.clearGhosting(EPFramebuffer.BlinkNow)` so manual refreshes also work in the main (non-reader) interface without triggering underlying UI elements.

  Note that this is for firmware version 3.29.1.0 beta, and may not be applicable to other versions.

## Licensing

Unless otherwise noted([comment headers](https://reuse.software/spec-3.3/#comment-headers)/[REUSE.toml](https://reuse.software/spec-3.3/#reusetoml)), this product is licensed under [the 4.0 International version of the Creative Commons Attributions-SharedAlike license](https://creativecommons.org/licenses/by-sa/4.0/), or any of its more recent versions of your preference.

This work complies to [the REUSE Specification](https://reuse.software/spec/), refer to the [REUSE - Make licensing easy for everyone](https://reuse.software/) website for info regarding the licensing of this product.
