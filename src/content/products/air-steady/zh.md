---
type: product
title: AirSteady 航迹稳拍
lang: zh
status: "0.20.10 测试版"
summary: 把长焦航空素材变成自然稳定的成片：批量分析、主机选择、局部补跟和关键帧构图，全部在本机完成。
cardImage: /media/products/air-steady/interface-0.20.10.png
featured: true
priority: 90
platforms: [macOS, Windows]
tags: [AirSteady, 航空摄影, 视频稳像]
features: [批量分析, 自然跟拍与中心锁定, 编队主机选择, 局部手动补跟, 相机旋转防抖, 构图关键帧, 导出队列]
docsUrl: https://my.feishu.cn/wiki/VVsDwawHxiaOIlkvOFMce7fvnhe?from=from_copylink
relatedNotes: [air-steady-yolo-slam]
---
面向长焦拍飞机的桌面稳像工具。先批量分析，再集中检查问题片段，最后一起导出。

[打开软件使用说明](https://my.feishu.cn/wiki/VVsDwawHxiaOIlkvOFMce7fvnhe?from=from_copylink)

[查看完整截图](/media/products/air-steady/interface-0.20.10.png)

![AirSteady 0.20.10 软件界面：原片与稳像分屏对比、素材列表和防抖设置](/media/products/air-steady/interface-0.20.10.png)

## 从素材到成片

拖入一批视频，程序逐条寻找主机并生成预览。默认「跟拍」保留自然移动，「锁定」便于检查漂移，「全画面」保留原片边缘。动态缩放帮助减少黑边。

编队中可以点选主机。遇到跟丢或抖动，在清晰的一帧框住整机或可靠纹理，局部补跟后检查区间两端。关键帧可以调整平移和缩放；只有一枚时作用于全片。

导出队列保存入队时的设置，继续编辑后需要重新导出。自动导出跳过待复核素材，手动导出默认包含。分析和导出在本机完成。

## 0.20.10 更新

首秒未确认目标时加密检测，确认主机后谨慎回补片头，并逐渐抑制自然跟拍片头片尾漂移。遇到切镜、遮挡或身份不明确时停止回补。旧素材复用分析缓存，切换构图不会重新检测。

## 平台与试用状态

Apple 芯片 Mac 的最低部署目标为 macOS 13.0；另有 Windows x64 便携测试版。Mac 包临时签名、未公证，Windows 包未签名。现有记录覆盖 Mac 和 Wine 兼容检查，macOS 13 与原生 Windows 真机尚未验证。

复核提示可能误报或漏报，请回看重要片段和导出成片。具体操作与获取方式请查看上方使用说明。
