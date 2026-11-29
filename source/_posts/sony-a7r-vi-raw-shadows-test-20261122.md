---
title: "索尼 α7R VI 低 ISO 暗部实测｜快门、ISO 640 和三种 RAW"
date: "2026-11-22T17:03:01+09:00"
categories:
  - 摄影器材
tags:
  - Sony
  - α7R VI
  - RAW
  - 暗部测试
  - 电子快门
description: 索尼 α7R VI 的低 ISO 黑场与实景暗部实测，对比机械快门、电子前帘、电子快门及三种 RAW 格式，并观察 ISO 500 到 640 的噪声变化。
---

2026 年 11 月 22 日 · ILCE-7RM6 v1.01 · FE 35mm F1.4 GM

ISO 100，Lossless RAW 从机械快门换成电子快门，噪声约变为原来的 **3.3 倍**。

电子快门，从 ISO 500 升到 640，黑场里的噪声下降约 **55%**。

<!-- more -->

## 测试内容

<div class="article-table-scroll article-table-compact" tabindex="0" role="region" aria-label="测试内容表，可横向滚动">

| 样本 | 拍摄条件 | 用途 |
| --- | --- | --- |
| 黑场 | F1.4、1/1000 秒，ISO 100 / 500 / 640 | 对比快门、压缩格式的噪声底 |
| 实景 | F2.8、1/5000 秒，ISO 100 | 对比深暗部、台面反光和 LED 亮暗交界 |

</div>


## ISO 100，机械快门的差别有多大

下表采用 Adobe DNG 路径测得的四个 Bayer 通道平均噪声，统一为 **14 bit 等效 DN**。DN 是 RAW 数字码值。数值越低，表示同组帧之间的波动越小。

<div class="article-table-scroll" tabindex="0" role="region" aria-label="ISO 100 黑场噪声对照表，可横向滚动">

| 快门和拍摄模式 | 原始 ARW 位深标签 | 无损压缩 | 压缩 HQ | 普通压缩 |
| --- | ---: | ---: | ---: | ---: |
| 机械快门 | 14 bit | 0.743 | 0.733 | 0.855 |
| 机械快门 + 电子前帘 | 14 bit | 0.742 | 0.732 | 0.861 |
| 电子快门 Single | 14 bit | 2.419 | 2.479 | 2.527 |
| 电子快门 30fps | 12 bit | 未测试 | 未测试 | 4.045 |

</div>


## 快门从 ISO 500 升到 640，读出噪声下降

| ISO | 快门类型 | 压缩模式 | 读出噪声 | 
| --- | ---: | ---: | ---: | 
| 500 | 电子快门 | 无损压缩 | 10.178 DN | 
| 640 | 电子快门 | 无损压缩 | 4.529 DN | 


| ISO | 快门类型 | 压缩模式 | 读出噪声 | 
| --- | ---: | ---: | ---: | 
| 640 | 机械快门 | 无损压缩 | 3.385 DN | 
| 640 | 电子快门 | 无损压缩 | 4.529 DN | 
| 640 | 电子快门 | 普通压缩 | 6.328 DN | 


## 暗部拉亮

![](/downloads/sony-a7r-vi-raw-shadows-test-20261122/part2_scene_overview_0ev_vs_5ev.png)

*图 1｜左侧为 0 EV，右侧为 +5 EV。*

![](/downloads/sony-a7r-vi-raw-shadows-test-20261122/part2_shadow_pull_100pct_comparison.png)

*图 2｜原像素 1:1 裁切，关闭降噪。*


<div class="article-table-scroll" tabindex="0" role="region" aria-label="实景暗部测量表，可横向滚动">

| 实景组合，约 10 张/秒 | 深暗部 | 中暗部 | 对齐亮度后的深暗部 |
| --- | ---: | ---: | ---: |
| 机械快门，无损压缩 | 0.873 | 5.509 | 0.893 |
| 机械快门，压缩 HQ | 0.887 | 5.582 | 0.807 |
| 机械快门，普通压缩 | 1.019 | 5.744 | 0.956 |
| 电子快门，无损压缩 | 2.416 | 5.612 | 3.064 |
| 电子快门，普通压缩 | 2.527 | 5.720 | 3.119 |

</div>

同样的机身曝光设定下，两组电子快门在灯光参考位置的 RAW 信号约低 **0.3 EV**。

同用无损压缩时电子快门的暗部波动约为机械快门的 **3.4 倍**。


## 拍摄时怎么选

- **低 ISO，要大幅提亮暗部。** 先选机械快门。需要大光圈高速拍摄时，留意电子前帘对焦外光斑和曝光均匀性的影响。 [索尼电子前帘说明](https://helpguide.sony.net/ilc/2620/v1/en/contents/0414_electronic_front_curtain.html)

- **想省空间。** HQ 在这组机械快门实景的暗区和无损相近。 [索尼 RAW 文件类型说明](https://helpguide.sony.net/ilc/2620/v1/en/contents/251h_raw_file_type.html)

- **要静音或预拍摄。** 使用电子快门，而且直接使用普通压缩。

