---
type: product
title: AirSteady
lang: en
status: "0.20.10 Test build"
summary: Stabilize telephoto aviation footage locally with batch analysis, aircraft selection, tracking repairs and framing keyframes.
cardImage: /media/products/air-steady/interface-0.20.10.png
featured: true
priority: 90
platforms: [macOS, Windows]
tags: [AirSteady, Aviation, Stabilization]
features: [Batch analysis, Natural follow and center lock, Formation target selection, Local tracking repair, Camera roll stabilization, Framing keyframes, Export queue]
docsUrl: https://my.feishu.cn/wiki/VVsDwawHxiaOIlkvOFMce7fvnhe?from=from_copylink
relatedNotes: [air-steady-yolo-slam]
---
A desktop stabilization tool for telephoto aviation footage. Analyze a batch, review uncertain sections, repair tracking and export your selected clips.

[Open the user guide (Chinese)](https://my.feishu.cn/wiki/VVsDwawHxiaOIlkvOFMce7fvnhe?from=from_copylink)

[View full screenshot](/media/products/air-steady/interface-0.20.10.png)

![AirSteady 0.20.10 interface: original and stabilized split view, clip list and stabilization controls](/media/products/air-steady/interface-0.20.10.png)

## From footage to finished video

Import multiple clips for sequential analysis. Natural follow preserves smooth movement; center lock helps inspect drift; full-frame mode retains the original edges. Dynamic zoom helps reduce exposed borders.

Select the main aircraft in a formation. Repair a short section by selecting a clear aircraft or reliable texture, then review both ends. Position and scale keyframes refine framing; a single keyframe applies throughout the clip.

Exports use a snapshot of settings at queue time. Export again after further edits. Automatic export skips clips requiring review; manual export includes them by default. Analysis and export run locally.

## Version 0.20.10

More frequent early detection before target confirmation, checked opening-track recovery after identity confirmation, and gradual drift suppression at the start and end of natural-follow shots. Recovery stops at cuts, occlusions or uncertain identity. Existing clips reuse analysis caches; changing framing does not rerun detection.

## Platforms and test status

Apple silicon Mac with a macOS 13.0 deployment target, plus a Windows x64 portable test build. The Mac package is ad-hoc signed and not notarized; the Windows package is unsigned. Recorded checks cover Mac and Wine compatibility; macOS 13 and native Windows hardware remain unverified.

Review flags can miss problems or produce false alarms. Check important sections and exported footage. See the guide above for usage and availability.
