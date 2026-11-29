---
title: "Z9 内存卡连拍实测：两卡近似同速，双卡同写更早降速"
date: 2026-09-18 16:42:56
categories:
  - 摄影器材
tags:
  - Nikon Z9
  - CFexpress
  - 存储卡
  - 连拍测试
description: Nikon Z9 两张 CFexpress Type B 存储卡的六个工况连拍实测，比较单卡换槽与双卡备份在前 30 秒内的帧率、首次延迟和曝光数量。
---

*测试日期：2026 年 9 月 17 日｜整理日期：2026 年 9 月 18 日｜HE RAW、20 fps，统一比较前 30 秒*

1. 两张存储卡放进 Z9 后，连拍表现是否不同；
2. 同一张卡换一个槽位，表现是否改变；
3. 开启双卡备份，需要付出多少连拍速度的代价。

单卡，超出缓存后，平均帧率为 19.04–19.12 fps。

双卡 Backup，超出缓存后，平均帧率为 16.79 fps、16.54 fps。

**单写差距很小，双卡同写带来的变化更明显。**

<!-- more -->

![Z9 六个工况的前 30 秒连拍记录范围，黄色菱形标记首次超过 60 ms 的帧间隔](/downloads/z9-memory-card-burst-test-20260917/assets/burst_timeline_60ms.png)

*图 1：蓝条表示窗口内首张至末张的实际记录跨度，黑点表示末张位置；菱形位于首次长间隔的起点。*

测试使用 Nikon Z9，固件记录为 5.32。

两张卡分别是：

**CHIPFANCIER CFexpress TYPE B Platinum PSLC640G** 

**达墨玉轮 325G**
 

<div class="article-table-scroll" tabindex="0" role="region" aria-label="可横向滚动的数据表 1">

| 项目 | 本次设置 |
|---|---|
| 图像格式 | RAW (without JPEG/HEIF)，HE RAW（不带 *） |
| 画幅与分辨率 | FX，8256 × 5504 |
| 连拍 | CH，20 fps |
| 曝光 | M，1/2000 秒，f/1.8，固定 ISO 3200 |
| 对焦 | MF |
| 其他控制 | 自动 ISO 关闭，固定白平衡，关闭闪烁抑制、降噪 |
| 单张文件大小 | 平均约 23.37 MB |

</div>


<div class="article-table-scroll" tabindex="0" role="region" aria-label="可横向滚动的数据表 2">

| 装卡状态 | 在该状态下进行的测试  |
|---|---|
| CHIP 槽 1，玉轮槽 2 | CHIP 槽 1 单写；双卡同写  |
| 槽 1 空，玉轮槽 2 | 玉轮槽 2 单写  |
| 玉轮槽 1，CHIP 槽 2 | 玉轮槽 1 单写；双卡同写  |
| 槽 1 空，CHIP槽 2 | CHIP 槽 2 单写  |

</div>


<div class="article-table-scroll" tabindex="0" role="region" aria-label="可横向滚动的数据表 3">

| 工况 | 本文采用的数据 | 
|---|---|
| CHIP 槽 1 单写 | 三轮完整记录的前 30 秒 | 
| CHIP 槽 2 单写 | 三轮完整记录的前 30 秒 | 
| 玉轮槽 1 单写 | 三轮完整记录的前 30 秒 | 
| 玉轮槽 2 单写 | 三轮完整记录的前 30 秒 | 
| CHIPFANCIER 槽 1＋玉轮槽 2 同写 | 跨度 36.73 秒 | 
| 玉轮槽 1＋CHIPFANCIER 槽 2 同写 | 跨度 38.80 秒 | 

</div>

把**第一个严格超过 60 ms 的帧间隔**定义为掉速行为。


<div class="article-table-scroll" tabindex="0" role="region" aria-label="可横向滚动的数据表 4">

| 工况 | 满血帧率 | 首次掉速 | 掉速后平均帧率 | 30 秒照片数 |
|---|---:|---:|---:|---:|
| CHIPFANCIER 槽 1 单写 | 19.96 fps | 17.46 s | 19.06 fps | 588 |
| CHIPFANCIER 槽 2 单写 | 19.96 fps | 19.32 s | 19.10 fps | 590 |
| 玉轮槽 1 单写 | 19.95 fps | 19.91 s | 19.12 fps | 591 |
| 玉轮槽 2 单写 | 19.97 fps | 17.86 s | 19.04 fps | 589 |
| CHIPFANCIER 槽 1＋玉轮槽 2 同写 | 20.00 fps | 7.09 s | 16.79 fps | 527 |
| 玉轮槽 1＋CHIPFANCIER 槽 2 同写 | 19.97 fps | 6.80 s | 16.54 fps | 520 |

</div>


<div class="article-table-scroll" tabindex="0" role="region" aria-label="可横向滚动的数据表 5">

| 汇总对象 | 掉速后平均帧率 | 前 30 秒平均曝光数 |
|---|---:|---:|
| CHIPFANCIER | 19.080 fps | 589.33 张 |
| 玉轮 | 19.084 fps | 589.67 张 |
| 槽 1 | 19.093 fps | 589.50 张 |
| 槽 2 | 19.071 fps | 589.50 张 |

</div>

就这两个应用指标而言，两张卡和两个槽位可以视为近似同速。尼康将 Z9 的双槽描述为匹配的、彼此独立的 CFexpress Type B 插槽，并兼容 XQD。这支持“两槽具有相同接口类型”的说法。[尼康 Z9 双槽介绍](https://www.nikonusa.com/p/z-9/1669/overview)

<p class="article-downloads">{% url_for "Markdown 原文" /downloads/z9-memory-card-burst-test-20260917/index.md %} · {% url_for "SVG 主图" /downloads/z9-memory-card-burst-test-20260917/assets/burst_timeline_60ms.svg %} · {% url_for "数据摘要" /downloads/z9-memory-card-burst-test-20260917/data/summary.json %}</p>
