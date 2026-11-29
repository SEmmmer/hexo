---
title: "AI 降噪缩小了多少画幅差距？从 Z9、Zf 的裁切实验看噪声、信噪比与细节"
date: 2026-10-25 00:00:00
categories:
  - 摄影器材
tags:
  - Nikon Z9
  - Nikon Zf
  - AI 降噪
  - PureRAW
  - 信噪比
  - 画幅对比
description: Z9 与 Zf 共 81 张 RAW 的裁切实验：在统一输出尺寸下比较 FX、DX、M43 裁切的噪声、PureRAW 降噪效果与细节表现。
---

高 ISO 照片经过 AI 降噪后，背景可以变得相当干净。既然噪声已经压下去了，M43 画幅和全画幅之间的差距是不是也消失了？

这次实验从一个更具体的问题开始：在同一块传感器上，用不同大小的中心区域模拟 FX、DX 和 M43，在相似的 FOV、相同的曝光三要素（光圈/快门/ISO）下拍摄，再统一打印尺寸，噪声会怎样变化？

最终纳入主比较的是 **Z9、Zf 的 RAW，以及一一对应的经过 DXO PureRAW 降噪后的 TIFF**。

结果表明：两机经过所设定的 DXO PureRAW 流程后，相对噪声都下降了约 80%；M43 裁切与 FX 的绝对噪声差值也大幅缩小，但相对倍数仍然明显。

<!-- more -->

## 实验设计

**M43 是同一传感器上的裁切模拟。** 实验没有使用真实的 M43 相机。FX、DX、M43 分别使用较大、中等和较小的传感器区域，并配合不同焦距，让最终构图尽量接近。

### 拍摄条件与焦距

两台机身都使用 NIKKOR Z 24–120mm f/4 S，拍摄参数固定为 **ISO 25600、f/8、1/500 秒**。被摄体是翠鸟摆件，背景墙面用于测量噪声，鸟头与羽毛刻纹用于观察细节。三组标称全画幅等效焦距及有效重复数量如下：

<div class="article-table-scroll" tabindex="0" role="region" aria-label="拍摄焦距对照">

| 标称等效焦距 | FX 实际焦距 | DX 实际焦距 | M43 裁切实际焦距 |
|---|---:|---:|---:|
| 48mm | 48mm | 32mm | 24mm |
| 84mm | 84mm | 56mm | 42mm |
| 120mm | 120mm | 80mm | 60mm |

</div>

### 裁切区域与输出尺寸

DX 使用机内裁切的记录区域，M43 则进一步取传感器中心窗口。

<div class="article-table-scroll" tabindex="0" role="region" aria-label="裁切区域与输出尺寸">

| 机身 | 区域 | 有效区域 | 比较窗口 |
|---|---|---|---|
| Z9 | FX | 8256×5504 · **45.44 MP** | 7920×5280 · **41.82 MP** |
| Z9 | DX | 5392×3592 · **19.37 MP** | 5280×3520 · **18.59 MP** |
| Z9 | M43 | 3978×2994 · **11.91 MP** | 3960×2640 · **10.45 MP** |
| Zf | FX | 6048×4032 · **24.39 MP** | 5760×3840 · **22.12 MP** |
| Zf | DX | 3984×2656 · **10.58 MP** | 3840×2560 · **9.83 MP** |
| Zf | M43 | 2914×2194 · **6.39 MP** | 2880×1920 · **5.53 MP** |

</div>


## 图像处理流程

### 未降噪 JPG

如何得到未降噪的 JPG：从原始 NEF 出发，经 Adobe DNG Converter 18.4 转为无损 Bayer DNG，再由 rawpy 0.27 / LibRaw 0.22.1 显影。显影采用每台机身各自固定的白平衡、双线性去马赛克，不添加降噪、锐化或镜头校正。

### PureRAW 降噪

PureRAW 一侧，两机采用相同的设置：

<div class="article-table-scroll article-table-compact" tabindex="0" role="region" aria-label="PureRAW 降噪设置">

| 项目 | 本次设置 |
|---|---|
| 方法 | DeepPRIME XD3 |
| 亮度降噪 | 40 |
| 强制细节 | 0 |
| 镜头锐度优化 | 开启，强度 75 |
| 畸变校正 | 开启 |
| Smart Lighting | 开启，强度 25 |
| 输入与输出 | 原始 NEF → 16 位 RGB TIFF |

</div>

## 实验结果

### 噪声变化

**在 660×440 输出下，PureRAW 流程显著降低了两机的噪声。**

![660×440 输出下，两台机身、三个焦距与三个画幅的降噪前后结果](/downloads/z9-zf-noise-snr/images/noise_comparison_660.png)

*最终共同区域测得的噪声*

按 处理后/处理前 计算，Z9 的相对噪声下降 **81.2%–83.0%**，Zf 下降 **82.2%–84.7%**。两机都获得了很大的改善。

在同一机身内部，FX、DX、M43 裁切的噪声依次增加。无降噪时，Z9 的 DX 约为 FX 的 **1.40–1.49 倍**，M43 约为 **1.79–1.92 倍**；Zf 对应约为 **1.38–1.48 倍**与 **1.71–1.83 倍**。这与取样面积的变化方向一致。

![120mm 墙面无降噪 RAW 显影对照：上排 Z9，下排 Zf，三列依次为 FX、DX、M43](/downloads/z9-zf-noise-snr/images/wall_compare_120_raw.png)

*120mm 无降噪墙面对照：上排 Z9，下排 Zf；从左到右为 FX、DX、M43。*

理想化的 FX:DX:M43 噪声比约为 2:3:4。

这说明，AI 处理可以大幅降低照片里的绝对噪声水平，让小面积传感器的结果更容易使用；但是当两者都经过相同流程处理时，全画幅仍保留优势。

### 细节对照

![120mm 鸟头无降噪 RAW 对照](/downloads/z9-zf-noise-snr/images/head_compare_120_raw.png)

*120mm 鸟头无降噪 RAW 对照*

![120mm 鸟头 PureRAW 对照](/downloads/z9-zf-noise-snr/images/head_compare_120_pureraw.png)

*120mm 鸟头 PureRAW 对照*

![120mm M43 的鸟头对照](/downloads/z9-zf-noise-snr/images/viewer_larger_M43_qa.png)

在这组较大尺寸的 120mm 局部中，Zf 的背景更平滑，Z9 头冠上的细刻纹和表面起伏更明显。

