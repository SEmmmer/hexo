---
title: "PureRAW XD3 批量降噪实测｜RTX 5090 和 M5 Pro 处理 Z9、α7R VI 原片"
date: 2026-10-29 23:54:52
updated: "2026-11-29T14:46:24+09:00"
categories:
  - 摄影器材
tags:
  - Nikon Z9
  - α7R VI
  - DxO PureRAW
  - RTX 5090
  - M5 Pro
  - 降噪测试
description: 尼康 Z9 的 High Efficiency NEF 和索尼 α7R VI 的普通压缩 ARW 各 30 张，用 DeepPRIME XD3 导出 DNG，对比 RTX 5090 台式机与 M5 Pro 在首张写出后的出片速度。
---

在 RTX 5090 台式机上，Z9 平均 **3.02 秒**一张，α7R VI 要 **4.79 秒**。换到 M5 Pro，两组分别是 **11.62 秒**和 **14.94 秒**。

<!-- more -->



<div class="article-table-scroll" tabindex="0" role="region" aria-label="两台机器批量导出 DNG 的耗时">

| 原片 | 测试平台 | 第 1 张到第 30 张（秒） | 平均间隔（秒/张） | 
| --- | --- | ---: | ---: | 
| Z9 · High Efficiency NEF | RTX 5090 台式机 | 87.543 | **3.019** |
| Z9 · High Efficiency NEF | M5 Pro | 336.981 | **11.620** | 
| α7R VI · 普通压缩 ARW | RTX 5090 台式机 | 138.833 | **4.787** | 
| α7R VI · 普通压缩 ARW | M5 Pro | 433.217 | **14.939** | 

</div>

处理 Z9 原片，M5 Pro 的平均出片间隔是 RTX 5090 台式机的 **3.85 倍**。

换成 α7R VI，两者的间隔比缩小到 **3.12 倍**。


## 样片与测试环境

<div class="article-table-scroll" tabindex="0" role="region" aria-label="两组原片的格式、有效尺寸和镜头，可横向滚动">

| 相机 | 每组 30 张实拍 RAW | 有效尺寸 | 
| --- | --- | --- | 
| 尼康 Z9 | 14 bit High Efficiency | 8256 × 5504 | 
| 索尼 α7R VI | 14 bit Compressed RAW | 9984 × 6656 | 

</div>

PureRAW 版本为 **6.9.0.4**

Windows 台式机搭载 AMD Ryzen 9 9950X3D 和 NVIDIA GeForce RTX 5090，运行 Windows 11（Build 26200）。

MacBook Pro 搭载 Apple M5 Pro，运行 macOS 27.2（arm64）。
