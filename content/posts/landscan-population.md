---
title: "LandScan 人口数据全解：先确认是哪个产品，再谈怎么下载和使用"
description: "用 LandScan 之前确实需要确认产品——经典 LandScan Global（30″ 环境人口）、3″ 建筑概率建模的 LandScan Mosaic Global、1975–2025 回溯序列 Mosaic Time Series，以及已转为历史归档的 HD 和 USA 根本不是同一套数据。本文基于 2026-12-26 的真实下载与栅格实测，讲清产品选型、人口口径、NoData 与面积换算陷阱、v1/v2 序列不可比、下载 API 的四个怪癖与许可合规。"
date: 2026-12-26
tags: ["地理数据", "人口"]
comments: true
ShowToc: true
TocOpen: false
math: true
---

如果只看教程标题，“LandScan 人口数据”似乎指的是同一样东西：橡树岭国家实验室（ORNL）出品、免费下载、人口栅格。于是很多第一步就出错了——有人想找 1 km 环境人口，结果下回了 28.23 GiB 的 3″ 浮点栅格；有人照着几年前的教程去找 LandScan HD，没意识到它已经在官网转为“不再主动更新”的历史数据集；还有人下载经典 LandScan Global 时顺手写了一个 `range(2000, 2027)` 的循环，跑到 2025 年才发现官网根本没有这一档。

所以，**写（以及使用）LandScan 之前，确实需要进一步确认是哪一个产品**。在 LandScan 家族里，分辨率差 10 倍只是表面差异，更本质的区别在于**人口口径**（你统计的是一天 24 小时平均在场的人，还是夜间居住的人）、**建模路线**（自上而下分配行政总量，还是自下而上给每栋楼抽样估算住户），以及**维护状态**（哪些仍在更新，哪些只是归档）。

这篇笔记把 LandScan 家族的全景、经典主力 **LandScan Global** 的深读、新产品 **LandScan Mosaic** 与 **Mosaic Time Series** 的机制、下载 API 实测、常见坑和合规要求放在一起讲清楚。

**先声明事实边界：**
- 文中标为“实测”的栅格参数、像元计数、窗口求和、压缩包结构、下载接口行为和证书有效期，均由我于 **2026 年 12 月 26 日**直接读取官网前端、AWS 下载接口、预签名 S3 响应和真实 GeoTIFF 得到（读取环境为 Python 3.14 + rasterio 1.5.0 + numpy + pyproj）。Global 2024/2026 做了全球全图分块累加；Mosaic 与 HD 的像元空间统计基于统一经纬窗口 **115.7–117.3°E，39.4–40.9°N**。
- 该窗口是一个人为指定的矩形范围，**不是行政区边界**，窗口内人口求和只是矩形内像元合计，不等于任何城市或区县人口。所有配图均为自绘原理图或像元数值热图，**未叠加行政边界或境外地图瓦片**。
- 方法原理、历史方法分期和精度指标引自原始论文与官方技术文档（文末列出 DOI），与我的个人实测分开标注。论文中的验证案例指标不等于全球逐像元精度承诺。

## 一、一页速查：LandScan 家族现在有哪些产品

先给结论：**截至 2026 年 12 月 26 日，官网主下载弹窗里只有 3 个产品选项**：LandScan Global、LandScan Mosaic Time Series，以及标签显示为 `LandScan Mosaic Global` 的 Mosaic 全球栅格。LandScan HD 和 LandScan USA 被移到了 About 页底部的 Historical Datasets 区域。

官网 About 页有一句非常明确、但中文资料很少提到的话：

> “LandScan HD and LandScan USA are legacy datasets that are no longer actively updated … They have been succeeded by LandScan Global and LandScan Mosaic.”
> （LandScan HD 与 LandScan USA 是历史归档数据集，不再主动更新……它们已由 LandScan Global 与 LandScan Mosaic 接替。）

![LandScan 家族产品与年份覆盖全景](/images/landscan/landscan-family-zh.png)

下表汇总了各产品的核心属性（带“实测”的行来自真实下载文件，其余来自官网门户与官方元数据）：

| 产品 | 标称分辨率 | 人口口径 | 官网当前年份范围（实测下拉框） | 数据类型 / NoData（实测） | 包体积量级 | 维护状态与定位 |
|---|---|---|---|---|---|---|
| **LandScan Global (LSG)** | 30 弧秒（约 1 km；赤道单格约 0.86 km²） | **环境人口**（ambient，24 小时平均在场人数） | **2000–2024 + 2026（无 2025）**，当前默认 2026 | `int32` / **`-2147483647`** | 约 **123 MiB / 年**（ZIP） | **在更主力**。自上而下多变量分配，全球年度覆盖 |
| **LandScan Mosaic Global** | 3 弧秒（约 90–100 m） | **环境 / 昼间 / 夜间**三个独立栅格，外加 **confidence** 置信度栅格 | 仅 **2025** | `float32` / **`-9999`**（confidence 同为 `-9999`） | 整包 **28.23 GiB**（含 4 个 COG） | **在更新一代旗舰**，自下而上建筑概率建模 + 蒙特卡洛不确定性 |
| **Mosaic Time Series (LSM-TS)** | 3 弧秒 | v1.0 仅环境人口；**v2.0 提供昼 / 夜 / 环境** | 门户年份下拉框 **1975–2025** | `float32` COG / **`-9999`**（LERC_ZSTD 无损） | 单年 ZIP 实测 **12.94–15.01 GiB**；v2.0 全序列官方标称 **729 GiB** | **在更历史回溯序列**。注意 v1.0 与 v2.0 是两个独立版本 |
| **LandScan HD** | 3 弧秒（约 90 m） | 环境人口为主（结合建筑用途 / PDT） | 主弹窗无；归档区按国家与 v1/v2 分发 | 实测 China v1：`int16` / **`-32768`** | 实测 China v1 远端 ZIP 约 **246.5 MiB** | **历史归档，不再主动更新** |
| **LandScan USA** | 3 弧秒（约 90 m） | **昼间 / 夜间**分开建模（美国本土及海外领地等子包） | 归档年份 **2016–2021**（默认 2021） | 分昼 / 夜下载（门户 POST 参数区分） | 按区域嵌套子压缩包分发 | **历史归档，不再主动更新** |

**许可**方面倒是非常统一：官网 `/licensing` 页面和 DataCite 元数据 `rightsList` 均标明为 **CC BY 4.0 International**（下文第八节展开）。

### 1. 快速选型建议

- **要做全球或跨国年度对比、灾害暴露基线、网格化环境人口，且能接受约 1 km 网格** → 选 **LandScan Global**，重点读第三节的口径与不可比边界。
- **关心昼夜间人口潮汐（就业中心白天膨胀、居住区夜晚回流），或者需要 100 m 级空间细节和逐像元不确定性参考** → 选 **Mosaic Global 2025**，但要准备足够的存储与内存（单个栅格未压缩矩阵约 93.3 GB `float32`，必须窗口化或分块读取）。
- **一定要 1975 年以来的百米级长序列** → 选 **Mosaic Time Series v2.0**，先接受“它是用现代建筑基底回推历史”的方法假设，且不要把 v1.0 和 v2.0 拼在一条曲线里。
- **只是想复现某篇旧文献的结果** → 按文献当年的产品名和年份去归档区找 HD / USA 或对应年份的 Global，不要拿同名新产品悄悄替换。

## 二、先搞懂人口口径：栅格里装的是“哪一种人”？

人口栅格最容易被忽略的概念差异，就是它数的是**居住的人**还是**在场的人**。

LandScan 官方对核心口径的定义是 **unwarned population（环境 / 日常活动人口，ambient population）**：一个人在 24 小时里的平均位置分布——白天在工作或上学的地方，晚上回到睡觉的地方。经典 LandScan Global 给的就是这种**24 小时平均环境人口**。一个 CBD 写字楼格子在 Global 里可能有不少人口（那是按权重分配到该格上的环境人口，而不是夜间睡在办公室里的人数），但你也无法从 Global 的一个栅格里拆出“白天多少人、夜里多少人”。

新一代 **LandScan Mosaic** 和旧的 **LandScan USA** 把昼夜拆开了。以 Mosaic 为例，压缩包里同时给三个数：`night`（夜间）、`day`（昼间）、`ambient`（环境）。注意这不是简单的 `ambient = (day + night) / 2` 字面值平均——它们是各自独立模拟输出的结果（实测窗口内三者求和分别为 2433.7 万、2434.7 万、2449.6 万，存在细微差别）。

还有两个共同约定：

1. **像元存的是人口数（count，人 / 像元），不是人口密度（人 / km²）**。Mosaic 包内 `README.txt` 明确写了这一点，Global 同理。直接把 `float32` 或 `int32` 值当成“人 / km²”去比较不同纬度，会系统性地扭曲结果（第四节讲换算）。
2. **像元归属是 Pixel-is-area**：GeoTIFF 标签 `AREA_OR_POINT = Area`，表示像元值覆盖该像元所代表的矩形面积，而不是左上角坐标点的一个点采样值。

![人口口径与两种建模路线示意](/images/landscan/landscan-methods-zh.png)

上图上半部分的玩具例子很直观：居住区 A 夜里 1000 人、白天流出 700 人剩 300 人，它的 24 小时平均环境人口约 650 人；就业区 B 常住 100 人、白天涌入 700 人，环境人口约 450 人。**用 Global 去估计“夜间真正住在家里的人口”是不合适的；反过来，用纯居住型人口数据去估计“白天街道上有多少人可能暴露在热浪或灾害下”同样不合适。**

这里顺带厘清和 WorldPop 等常见数据的区别：WorldPop 主流产品多为**住宅 / 居住人口（residential）**口径（区分 constrained / unconstrained），强调夜晚人们睡在哪里；LandScan Global 强调日常活动的平均在场分布。两者不是谁对谁错，而是回答的问题不同。把 WorldPop 住宅人口与 LandScan Global 环境人口直接叠差值，在商业中心会得出“凭空多出人口”、在纯睡城会得出“人口流失”的假象。

## 三、重点深读 LandScan Global：经典 1 km 环境人口

### 1. 自上而下的分配逻辑与四次方法分期

Global 的核心是**自上而下（top-down）的 dasymetric（分区密度加权）空间分配**。思路可以写成一个极简公式：某个行政单元 $A$ 有权威统计或估计的人口总量 $P_A$，模型先给单元内每个像元 $i$ 算一个非负空间权重 $w_i$（综合建筑轮廓、夜间灯光、土地利用、POI 等 40 多个地理空间输入图层），再按权重把总量摊回像元：

$$p_i = P_A \cdot \frac{w_i}{\sum_{j \in A} w_j}$$

根据官方方法论文（Lebakula et al., *Scientific Data*, 2025）以及 2026 版官方摘要，Global 的生产流程并不是二十年不变的一条流水线：

- **2000–2014 年与 2015–2022 年分属两套主要方法架构**。2015 年起大规模引入建筑轮廓（building footprints）等更高精度空间约束（对应论文中的两套流程图）。这意味着在 **2014/2015 年前后**做逐像元变化分析时，方法切换本身就会制造空间格局突变。
- 官方使用的辅助数据超过 40 类，包括 OpenStreetMap、MGCP、Microsoft/Google 建筑轮廓、GHSL、VIIRS 夜间灯光、ESA WorldCover、SRTM 地形、MapSpace / PlanetSense POI、LSIB / GAUL 边界等。
- **2024 版**：官方说明从 **55 个机器学习预测输出中选出 1 个**作为最终产品。
- **2026 版**（当前门户默认年份）：改为对 **100 个模型预测取平均**（官方摘要注明训练基于 2024 年数据），并进一步融合行政单元的 2026 年人口总量约束。包内文件时间戳为 `2026-09-21`（OSTI 记录发布日期为 2026-07-01），而 2024 版包内文件时间戳为 `2025-10-06`（OSTI 发布日期 2025-08-01）——两个包都在最初发布后经历过重新打包，所以**不要用解压后文件修改时间判断数据版本**。

### 2. 为什么官网没有 Global 2025？

这是 2026 年访问官网最容易让人困惑的一点。这里严格区分“实测事实”和“解释推断”：

- **实测事实**：门户前端 JS 里 Global 的年份下拉数组 `yearOptions` 为 **2000–2024 加上 2026**，当前激活值为 `2026`。通过 DataCite API 查询 `10.48690` 前缀下所有 LandScan 相关 DOI，能找到 2024 版（`10.48690/1532445`）和 2026 版（`10.48690/LSG/0EXD-MK45`），**没有找到 Global 2025 的独立数据集 DOI**。与此同时，3″ 的 LandScan Mosaic Global 提供的唯一年份恰好是 **2025**。
- **解释推断**：从排期和官方 2026 摘要（训练集直接用 2024 年数据）来看，2025 年更像官方全球人口产品线换代衔接的位置——这一年推出的高精度全球栅格由 Mosaic Global 承担，而经典 Global 跳过了 2025 直接发布了 2026。**但这只是基于门户状态和方法摘要的推断，我没有查到官方单独发布过一份“为什么取消 Global 2025”的声明。** 后续官方是否会补发 2025，只能以官网后续更新为准。

因此，做 2000–2026 长序列批处理时，年份列表请显式写成 `list(range(2000, 2025)) + [2026]`（以当前实测为准），并在研究设计中说明 2025 年的缺口。

### 3. 历年 DOI 速查（别按连号规律瞎猜）

Global 每年的数据集 DOI 由 OSTI / DataCite 分配，大部分靠前连号，但有明显的“插队号”和格式变化：

| 年份 | DOI | 年份 | DOI |
|---|---|---|---|
| 2000–2011 | `10.48690/1524196` 至 `10.48690/1524206`（连续） | 2019 | `10.48690/1524214` |
| 2012 | **`10.48690/1524215`**（唯一插队号） | 2020 | `10.48690/1523378` |
| 2013–2018 | `10.48690/1524208` 至 `10.48690/1524213` | 2021 | `10.48690/1527702` |
| 2023 | `10.48690/1531770`（DataCite 标题仅写 *LandScan Silver Edition*） | 2022 | `10.48690/1529167` |
| 2024 | `10.48690/1532445` | 2026 | `10.48690/LSG/0EXD-MK45`（新版带斜杠格式） |

两个元数据小坑（实测）：
- 2024 年压缩包内的 `lsglobal_2024_metadata.xml` 里，DOI 链接被写成了少一个斜杠的 `https://doi.org10.48690/1532445`。直接点击或复制会打不开，手动补上 `/` 即可。
- 以 2024 年度 ZIP 实测为例，压缩包里共 5 个文件：原始数值栅格 `landscan-global-2024.tif`、着色可视化版 `landscan-global-2024-colorized.tif`、元数据 `lsglobal_2024_metadata.xml`、色表说明 `readme_global_colorized.txt` 以及引文文件 `LandScan Global 2024 Citation.ris`。**引用文献时可以直接读包内附带的 `.ris` 文件导入 Zotero / EndNote**，最不容易写错作者和机构名。

### 4. 原始栅格实测参数

对 `landscan-global-2024.tif` 与 `landscan-global-2026.tif` 用 `rasterio` 打开，结构参数完全一致：

| 属性 | 实测值 | 使用提示 |
|---|---|---|
| 波段与数据类型 | 单波段，`int32` | 存整数人数，不是浮点密度 |
| NoData | **`-2147483647`**（rasterio 读为 `-2147483647.0`） | **不是 `-9999`，更不是 `0`**。0 是合法的零人口像元 |
| 尺寸与形状 | `(21600, 43200)`（行 × 列） | 全球一幅完整经纬网 |
| 坐标系与分辨率 | `EPSG:4326`；`1/120°`（即 30 弧秒） | 单位是经纬度“度”，不是米 |
| 地理范围 | 左下 `(-180, -90)`，右上 `(180, 90)` | 跨 180° 经线，全球无分幅 |
| 压缩与分块 | `deflate`，内部 tile 分块 `512 × 512` | 支持高效窗口读取 |
| 内嵌金字塔（overviews） | **`[]`（原始版没有！）** | 在 GIS 软件里把全球图缩到很小查看时可能卡；可视化可自建金字塔或选 colorized |
| 存储标签 | `AREA_OR_POINT=Area` | 按面积覆盖解释像元 |

### 5. 65.88% 的像元是 NoData：求和与求均值的实测

我对 2024 和 2026 两幅原始栅格按官方 `512 × 512` 块逐块读取、先掩膜 NoData 再做 64 位整数累加，得到以下全球统计（非抽样估计）：

| 统计项 | Global 2024 | Global 2026 |
|---|---|---|
| 全球总人口（掩膜后求和） | **8,057,445,205**（约 80.57 亿） | **8,296,929,537**（约 82.97 亿） |
| 单像元最大人口数 | **143,777** | **148,138** |
| 人口 > 0 像元数（占比） | **45,902,969**（4.92%） | **45,722,273**（4.90%） |
| 人口 = 0 像元数（占比） | **272,470,451**（29.20%） | **272,651,147**（29.22%） |
| NoData 像元数（占比） | **614,746,580**（**65.88%**） | 同样为 **65.88%** |
| 非 NoData 域像元总数 | **318,373,420** | **318,373,420** |

非 NoData 像元总数两年分毫不差（都是 3.1837 亿），而且与官方 2025 年 Sci Data 论文表 4 里 2022 年版的非 NoData 域像元数完全一致——说明 **Global 的全球陆海掩膜是跨年份固定的**。真正有差异的像元空间只有占全球 4.9% 左右的“人口 > 0”区域（以及少量 0 与 >0 之间的边界转换）。

![NoData 陷阱实测](/images/landscan/landscan-nodata-trap-zh.png)

如果你直接把数组转成 `float` 然后求全局均值而不剔除 `-2147483647`，算出来的结果是约 **`-1,414,778,613.2` 人 / 像元（负 14 亿人）**。先掩膜 NoData 后，非 NoData 域均值是 `25.308` 人/像元（2024），而在“人口 > 0”像元上的条件均值是 `175.53` 人/像元。这三个数字口径完全不同，论文里写“平均人口密度”之前先想清楚分母是哪一个。

实测跑通的分块统计代码如下（不一次性把 21600×43200 数组全部塞进内存，也不用手算转换）：

```python
import numpy as np
import rasterio

path = "landscan-global-2024.tif"
with rasterio.open(path) as ds:
    nodata = ds.nodata
    total = n_valid = n_pos = sum_pos = 0
    for _, win in ds.block_windows(1):
        a = ds.read(1, window=win)          # int32 原始块
        valid = a != nodata                 # 掩膜 -2147483647
        total += int(a[valid].sum(dtype=np.int64))
        n_valid += int(valid.sum())
        pos = valid & (a > 0)
        n_pos += int(pos.sum())
        sum_pos += int(a[pos].sum(dtype=np.int64))

print(f"全球总人口: {total:,}")
print(f"非 NoData 像元: {n_valid:,}, 其中人口>0: {n_pos:,} ({n_pos/(21600*43200)*100:.2f}% of all)")
print(f"人口>0 条件均值: {sum_pos / n_pos:.2f} 人/像元")
# 实测输出：
# 全球总人口: 8,057,445,205
# 非 NoData 像元: 318,373,420, 其中人口>0: 45,902,969 (4.92% of all)
# 人口>0 条件均值: 175.53 人/像元
```

### 6. colorized 版只能看，不能拿来算

每个 Global 包里还有一份 `landscan-global-YYYY-colorized.tif`，很多人看它自带金字塔、颜色鲜艳，就直接拿去做叠加分析——这是另一个高频错误。实测它的真实结构是：

- **4 波段 RGBA `uint8` 图像，不是带调色板的单波段索引图**。调用 `ds.colormap(1)` 会直接报 `ValueError: NULL color table`，颜色已经固化在 R、G、B 通道里。因此**不能对 RGB 值求平均或求和**。
- `nodata=None`，内嵌金字塔 `overviews=[2, 4, 8, 16, 32, 64, 128]`（它本来就是为快速显示优化的），而原始数值版没有金字塔。
- **透明通道（alpha）同时隐藏了“人口 = 0”和“NoData”**。官方说明里提到自 2022-11-17 起，早期 colorized 图中 0 值由灰色显示改为透明。我在两个样本上验证了这一点：
  - 测试窗口内：2024 版 `alpha == 0` 的像元数 `5,729`，恰等于原始版 `人口 == 0` 的像元数 `5,729`（原始版窗口内无 NoData）；2026 版同理为 `5,758`。
  - 太平洋纯海域样本（145–146°E，15–16°N）：原始版 NoData 像元 `14,135` 个、`人口 == 0` 像元 `98` 个，两者相加 `14,233`，与 colorized 版 `alpha == 0` 的 `14,233` 完全相等。
- 配套 `readme_global_colorized.txt` 里的 8 级色阶为：`1–5`、`6–25`、`26–50`、`51–100`、`101–500`、`501–2500`、`2501–5000`、`5001–185000` 人/像元（最后一级色值为 `(115, 0, 0)`）。注意不同产品的色阶分段并不一样——HD 的色表上限是 `251–30000`，USA 是 `251–35000`。所以即便只截图对比颜色，不同产品之间的色标也不能混用。

一句话：**做数值分析请打开 `landscan-global-YYYY.tif`，colorized 只用于 PPT 或报告里快速出图。**

## 四、面积与密度换算：30 弧秒不等于 1 平方公里

“30 弧秒就是 1 km，所以 1 个像元就是 1 km²，像元值不就是密度吗？”——这是经纬度网格人口数据最常见也最贵的一个直觉错误。

地球是近似球体。1 弧秒在赤道上的经向长度约为 `30.89 m`，所以 30 弧秒像元的边长在赤道约为 `926.63 m`（不到 1 km），一个像元的面积在**赤道约为 `0.8586 km²`**，到了北纬 40° 就缩小到约 **`0.6578 km²`**（乘了 $\cos\varphi$）。在测试窗口所在的纬度范围（39.4–40.9°N），每一行 30″ 像元的真实球面面积在 `0.649–0.663 km²` 之间变化。

要把“人 / 像元”正确换算成“人 / km²”，应该逐行计算纬度 $\varphi_N$、$\varphi_S$ 之间梯形格网的面积：

$$A_{\text{row}} = R^2 \cdot \Delta\lambda \cdot (\sin\varphi_N - \sin\varphi_S), \qquad \rho_i = \frac{p_i}{A_{\text{row},i}}$$

其中经度差 $\Delta\lambda$ 用弧度表示，$R = 6{,}371{,}008.8\ \text{m}$（平均地球半径），$\rho_i$ 才是该像元对应的人口密度。下面这段代码已在本窗口真实数据上跑通：

```python
import numpy as np
import rasterio
from pyproj import Geod

with rasterio.open("landscan-global-2024.tif") as ds:
    # 窗口：115.7–117.3°E, 39.4–40.9°N（向外对齐到 30″ 整数网格）
    win = rasterio.windows.Window(
        col_off=int(round((115.7 - ds.bounds.left) / ds.res[0])),
        row_off=int(round((ds.bounds.top - 40.9) / abs(ds.res[1]))),
        width=192, height=180,
    )
    a = ds.read(1, window=win).astype(np.float64)
    a[a == ds.nodata] = 0.0
    tr = ds.window_transform(win)

R = 6371008.8  # 平均地球半径（m）
dlam = np.deg2rad(tr.a)
dphi = np.deg2rad(abs(tr.e))
lat_n = np.deg2rad(tr.f - np.arange(a.shape[0]) * abs(tr.e))
lat_s = np.deg2rad(tr.f - (np.arange(a.shape[0]) + 1) * abs(tr.e))

# 球面梯形公式逐行面积（km²），广播到每一列
area_row = (R**2 * dlam * (np.sin(lat_n) - np.sin(lat_s)) / 1e6)[:, None]
density = a / area_row

print(f"窗口人口合计: {a.sum():,.0f}")
print(f"球面公式面积: {area_row.sum() * a.shape[1]:,.2f} km², 平均密度: {a.sum() / (area_row.sum() * a.shape[1]):,.1f} 人/km²")

# 用 WGS84 椭球精确面积交叉校验整个矩形（注意参数名是 lons / lats）
lon0, lon1 = tr.c, tr.c + a.shape[1] * tr.a
lat0, lat1 = tr.f, tr.f - a.shape[0] * abs(tr.e)
geod = Geod(ellps="WGS84")
wgs_area_m2, _ = geod.polygon_area_perimeter(
    lons=[lon0, lon1, lon1, lon0], lats=[lat1, lat1, lat0, lat0]
)
print(f"WGS84 精确椭球面积: {abs(wgs_area_m2)/1e6:,.2f} km²")
```

实测输出与交叉核对结果：

- 窗口人口合计：**24,853,701**（与 Global 2024 窗口整幅统计一致）。
- 球面梯形公式总面积：**22,681.27 km²**；WGS84 椭球精确面积：**22,705.72 km²**，两者相对偏差仅 **0.108%**。日常做像元密度换算用球面公式足够精确，又快又无需第三方投影库；写高精度面积平衡核算时用 `pyproj.Geod` 即可。
- 如果偷懒按“1 像元 = 1 km²”计算，窗口面积会变成 `192 × 180 = 34,560 km²`，比 WGS84 真实面积**高估了 `+52.2%`**。平均密度则从正确的约 **1,094.6 人/km²** 被错误压成 719.3 人/km²。
- 同理，经过纬度面积换算后，本窗口内单像元最大等效密度约为：Global 2024 **59,194 人/km²**、HD China **725,381 人/km²**、Mosaic ambient **400,648 人/km²**。3″ 产品能把人集中到极小的建筑 footprint 格子里，单格密度上限远高于 1 km 产品，这是分辨率效应，不代表当地真的住了 72 万人/km² 一整年。

另外提醒重采样方式：**人口数栅格聚合求和请用 `Resampling.sum`（或先聚合再除以目标面积），不要用双线性插值（bilinear）**。本文把 Mosaic 和 HD 的 3″ 栅格聚合到 Global 的 30″ 网格做同尺度比较时，用的是精确的 `10 × 10` 块求和（对应 `rasterio.warp.reproject(..., resampling=Resampling.sum)` 的整数倍聚合）。反过来做人口下尺度或掩膜裁剪统计面积时，若裁剪边界切过像元，按像元面积加权比按像元计数简单相加更严谨。

## 五、同窗口实测：Global、HD、Mosaic 放在一起长什么样

理论说得再多，不如把真实数据摆在一起。我在统一窗口 **115.7–117.3°E，39.4–40.9°N**（华北平原北部边缘至山前地带的城乡混合矩形，非行政区）读取了四个真实栅格，结果如下。

| 栅格 | 窗口内数组形状 | dtype / NoData | 窗口像元求和 | 单像元最大值 | 相对 G24 总量比 |
|---|---|---|---|---|---|
| Global 2024（30″） | `(180, 192)` | `int32` / `-2147483647`（窗口内 0 个 NoData） | **24,853,701** | **38,985** | 1.000 |
| Global 2026（30″） | `(180, 192)` | `int32` / `-2147483647`（窗口内 0 个 NoData） | **24,805,416** | **33,168** | 0.998 |
| HD China v1（3″，归档） | `(1800, 1920)` | `int16` / `-32768`（窗口内 0 个 NoData） | **27,121,737** | **4,777** | 1.091 |
| Mosaic 2025 ambient（3″） | `(1800, 1920)` | `float32` / `-9999` | **24,336,543.16** | **2,639.15** | 0.979 |
| Mosaic 2025 day（3″） | `(1800, 1920)` | `float32` / `-9999` | **24,347,085.01** | **3,079.80** | 0.980 |
| Mosaic 2025 night（3″） | `(1800, 1920)` | `float32` / `-9999` | **24,496,390.66** | **2,192.31** | 0.986 |

![Global 2024 与 2026 同窗口实测对比](/images/landscan/landscan-global-real-zh.png)

第一幅对比图（Global 2024、2026 及差值）很能说明“总量稳定掩盖局部重分配”：两期窗口总求和只差 `-48,285` 人（`-0.19%`），但单像元最大人口数从 38,985 降到 33,168，像元级绝对差值的 99% 分位数达到 **977 人/像元**，最大差值达 **5,817 人/像元**。差值图上能看到一片城市核心在增加、另一片在减少——这再次印证官方 2025 年方法论文的提醒：Global 相邻年份间存在模型与权重扰动，**不宜把单个像元的年际差值直接解释为真实的人口迁入迁出**。

再看不同产品之间的对比（全部换算成等效人口密度后画同一色标）：

![多产品等效人口密度与置信度对比](/images/landscan/landscan-compare-zh.png)

有三个值得注意的现象：

1. **总量相近不等于空间分布一致**。Mosaic ambient 与 Global 2024 的窗口总量比是 `0.979`（只差 2.1%），HD China v1 总量是 G24 的 `1.091` 倍。但当把两个 3″ 栅格聚合到 30″ 后，在 `G24 > 0 或聚合值 > 0` 的像元上计算 Pearson 相关系数，Mosaic 对 G24 只有 **`r = 0.728`**，HD 对 G24 只有 **`r = 0.709`**。也就是说，**Mosaic 和 Global 在一个约 2.27 万 km² 的矩形里装进了总量几乎一样的人口，却把这些人摆在了明显不同的位置上**。原因不难理解：Global 在行政单元内用夜光、土地利用等平滑权重摊分，而 Mosaic 优先把人口塞进有建筑轮廓和用途预测的格子里。
2. **3″ 栅格的 0 值底色明显更多**。左下（Mosaic）和中上（HD）图里大片浅灰色区域是人口为 0 的像元（浅灰 = 0，不是 NoData），在建筑稀疏的山地、农田或边缘地带，Mosaic 的纯建筑驱动模型会给 0 或极小的浮点数，而 Global 的平滑权重容易产生“涂抹感（peanut butter smears）”。官方方法论文自己也用了这个词来提醒用户。
3. **Confidence 不是全覆盖的，它基本只出现在有人口的地方**。Mosaic 的 confidence 定义为 95% 与 5% 分位数间距的倒数经归一化映射到 `[0, 1]`（越接近 1 说明蒙特卡洛模拟结果越集中、相对不确定性越低）。在本窗口实测中：
   - `confidence != -9999` 的像元共 **918,756** 个，**它们的 `ambient` 全部 `> 0`**（没有一个 `ambient == 0` 像元带有非 -9999 的置信度）；
   - `confidence == -9999` 的像元共 **2,537,244** 个，其中 **2,537,194** 个 `ambient == 0`，另有 **50** 个像元 `ambient > 0` 也是 `-9999`（少量边界特例）。
   - 换句话说，你在 GIS 里把 confidence 当掩膜或直接拉伸显示时，大片 -9999 区域不是“模型很没把握的地方”，而是“模型认为没有环境人口、因而不给出置信度区间的地方”。上图第四幅已把这些 `-9999` 用浅灰单独标出（有效值范围 `0.0` 到 `0.9301`，中位数 `0.557`）。

### 1. 昼夜人口与置信度的进一步实测

![Mosaic 昼夜人口与置信度实测](/images/landscan/landscan-diurnal-zh.png)

上图基于同一窗口的 Mosaic 三波段人口栅格和置信度栅格：

- **昼夜比（day / night）**：在 `night >= 1`、`ambient >= 1` 且 `confidence != -9999` 的 **703,744** 个像元上，昼 / 夜比的中位数只有 **0.448**，四分位区间很宽（25%–75% 分位为 `[0.197, 3.077]`，5%–95% 区间为 `[0.185, 5.435]`）。比值小于 0.5（夜间主导，偏居住）的像元占 **50.9%**，比值大于 2（白天主导，偏就业或活动）的像元占 **34.9%**——两者相加超过 85%，真正昼夜接近 1:1 的像元反而是少数。这正是“环境人口”会被掩盖掉的潮汐信号。
- **对数相关性并不强**：如果进一步要求 `day >= 1` 以便取对数（剩 **684,455** 个像元），`log10(night)` 与 `log10(day)` 的 Pearson 相关系数只有 **`0.463`**。同一块地方晚上有多少人，并不能简单线性外推白天有多少人。
- **置信度随人口规模呈非单调变化**：按 `ambient >= 1` 且 `confidence != -9999` 的像元分为四个人口四分位组（每组约 19.66 万像元）：

| 人口分组（ambient 人/3″ 格） | 像元数 | Confidence 均值 | Confidence 中位数 |
|---|---|---|---|
| Q1：1.0 – 5.7 | 196,588 | 0.313 | 0.186 |
| Q2：5.7 – 16.1 | 196,588 | 0.488 | 0.577 |
| Q3：16.1 – 34.2 | 196,588 | 0.605 | 0.707 |
| Q4：34.2 – 2639.2 | 196,589 | 0.602 | 0.688 |

在我们这个窗口里，低人口的边缘像元（Q1）置信度明显最低（均值 0.31、中位数仅 0.19），而人口密度上来以后置信度趋于稳定在 0.60 左右。这是一个很有意思的实证现象：它提醒我们**置信度分布特征依赖于研究区的城乡结构**，不能直接套用论文案例区的结论。官方 Mosaic 论文（Adams et al., *Scientific Reports*, 2025）展示的楼层估计 RMSE 2.04 / MAE 0.63、住宅用途 F1 0.98、10,000 次蒙特卡洛模拟等结果，均基于菲律宾伊洛伊洛市（Iloilo City）的本地验证案例，不应视为全球 3″ 栅格的通用精度指标。

## 六、Mosaic、Mosaic Time Series 与 HD / USA 的版本深水区

### 1. LandScan Mosaic Global 2025：包大，但里面是真 COG

通过下载接口拿到 `product='mosaic_global'`、年份 `2025` 后，返回的是一个 **28.23 GiB** 的 ZIP。用 HTTP Range 只读取远端 ZIP 的中央目录（不下载整包），可以看到里面共 12 个条目：

- `landscan-mosaic-2025/ambient/landscan-mosaic-2025-ambient.tif`（ZIP 内未压缩大小 **7.24 GiB**）
- `landscan-mosaic-2025/day/...-day.tif`（**7.24 GiB**）
- `landscan-mosaic-2025/night/...-night.tif`（**7.28 GiB**）
- `landscan-mosaic-2025/confidence/landscan-mosaic-2025-confidence.tif`（**6.48 GiB**）
- 每个 TIF 各配一个 `.xml` 元数据文件和一个 ArcGIS `.lyrx` 图层样式文件。

有两个实测细节值得知道：

- **ZIP 里这 4 个 TIF 的压缩方式都是 `STORED`（`comp=0`，零额外压缩）**，因为它们在 TIF 内部已经压缩过了。TIF 内部参数为：`float32`、尺寸 `(216000, 432000)`（注意是 43.2 万列 × 21.6 万行，全球像元数是 Global 的 100 倍）、`EPSG:4326`、分辨率 `1/1200°`、NoData `-9999`、**内部压缩 `ZSTD`（tag 50000）+ Predictor=3 + `512×512` 分块 + 内嵌金字塔 `overviews=[2, 4, 8, 16, 32, 64]`**。超过 4 GiB 所以是 BigTIFF，但具备完整的 COG（云优化 GeoTIFF）结构，用 GDAL / rasterio 做窗口读取非常顺畅。
- **版本号与发布日期在文档里不完全对齐**：官网 About 页写 Mosaic 于 **2025 年 12 月**全球发布，Sci Rep 论文发表日期为 **2025-12-24**；而门户当前下载包 XML 里标的 DOI 是 `10.48690/LSM/1MHC-AQ17`、Version `1.0`、日期 `2026-08-07`，DataCite 记录里 Issued 年份是 2026、空间覆盖时间（Coverage）是 2025。另外这 4 份 XML 的字节数完全相同（15,019 字节）、摘要文本也一样，关键词里还有一处小拼写错误 `uncertainly confidence`。**写论文引用时以 DOI 落地页和你实际下载的 XML 版本号为准，别只凭年份写引用。**

关于 3″ 浮点数据的计算量也提醒一句：`(216000, 432000)` 个 `float32` 单波段在内存里全展开大约是 `93.3 GB`（未压缩）。千万不要 `rasterio.open(...).read(1)` 一口气全读进来——按窗口、按行政区划切或先聚合到 30″ 再分析才是现实做法。

### 2. Mosaic Time Series（LSM-TS）：v1.0 和 v2.0 不能直接拼

LSM-TS 是想做 3″ 长时序人口的人最关心的产品，也是最容易踩版本坑的产品。门户下载年份下拉框 `mosaicTimeSeriesYearOptions` 覆盖 **1975–2025**，但它的背后有两个官方 DOI、两套基准年的产品：

| 维度 | LSM-TS v1.0 | **LSM-TS v2.0（当前版本）** |
|---|---|---|
| 数据集 DOI | `10.48690/lsm/zew2-1n91` | **`10.48690/he9y-d243`** |
| 年份覆盖 | 1975–2024（50 年） | **1975–2025（51 年）** |
| 人口类型 | 仅环境人口（ambient） | **昼间（day）、夜间（night）、环境（ambient）** |
| 空间基准年（anchor） | **2024 年** Mosaic 建筑 / 人口基底 | **2025 年** Mosaic 建筑 / 人口基底 |
| 全库规模 | DataCite 标称约 380 GB | 官方 release note 标称 **729 GiB**：51 个年度目录、153 个 COG、561 个文件 |
| 单年包实测结构 | — | 2025 年 ZIP **15.01 GiB**、1975 年 ZIP **12.94 GiB**；内部 `lsm-ts-YYYY-{ambient,day,night}.tif` 各约 5.0 GiB，外加 XML、`.aux.xml`、`.lyrx`、`README.txt` 和 `lsm-ts-v2.0-release-note.pdf` |

**最重要的官方警告（摘自 v2.0 release note）：v2.0 是一个全新版本，不是 v1.0 在末尾多加一年 2025 那么简单。** 因为空间基准年从 2024 换成了 2025、回溯模型和约束方式也更新了，**同一重叠年份在 v1.0 和 v2.0 里数值并不一样，两版之间的差异绝不能当成人口变化**。下载时务必认准版本号，论文里写明用的是 v2.0 还是 v1.0。

v2.0 包内 `README.txt` 实测给出的技术细节：
- 三个波段文件都是 `float32` COG，`NoData = -9999`，**`0` 是合法的模型值**，单位是人数（非密度），`Pixel-is-area`；内部采用 **`LERC_ZSTD` 无损压缩**（但外面 ZIP 又对它们做了一次 deflate 打包，所以本地解压后得到的 `.tif` 才是标准的压缩 COG）。
- 回溯方法关键词为 `centered-log-ratio share trajectories`（README）与 `soft detailed-unit controls, hard canonical ADM1 closure`（release note，即：精细单元采用软约束份额控制，一级行政区 ADM1 采用硬闭合约束）。

它是怎么把 2025 年的人口“推回”1975 年的？根据官方 release note 和配套回溯方法预印本（EarthArXiv，`10.31223/X5MV3R`，尚在审稿）及 ORNL 技术报告（`10.2172/3015559`，ORNL/TM-2026/4405）：

1. **以 2025 年 Mosaic 人口面为基准**（2025 年图层原样直通），利用 GHSL 历史建成区表面积变化（built-surface change）来缩放空间分布——GHSL 建成区数据是约 5 年间隔的节点，中间年份通过**线性插值**，并做**4 个半像元偏移平均**以减轻网格配准伪影。
2. **多层行政总量约束**：国家尺度对齐 **UN World Population Prospects (WPP) 2024 Medium** 预测/估计总量；次级行政区软份额参考由 LandScan Global 聚合得到的份额轨迹；最后在 ADM1 层面做硬闭合，并对建筑证据很弱的区域做回退（weak-support fallback）。

理解了这套机制，就能明白它的优势与边界：
- 优势是 51 年逐年、3″ 分辨率、昼 / 夜 / 环境三类齐全，且保持了现代建筑分布的空间精细感；
- 边界是**它本质上是一个“现代空间骨架 + 历史建成面变化 + 人口总量约束”的回推模型，而不是 1975 年每栋建筑的真实快照**。历史战争、饥荒、难民潮、政策驱动的人口迁移如果在现代 GHSL 建成面变化里留下的痕迹很弱，3″ 精度也不等于历史局部精度。把它用于长周期暴露趋势和区域宏观研究很合适，用来精确复盘某次局部历史事件的村落人口就需要格外小心。

### 3. HD 与 USA：用它们可以，但要当“历史归档”用

**LandScan HD**：
- 官方在 About 页明确将其列为 legacy。历史上下载接口需要 `product='hd'`，`productModifier1` 传国家英文名（longname），`productModifier2` 传版本号（如 `'v1'`、`'v2'`）。
- 我实测下载了 `HD China v1` 的栅格：单波段 `int16`，**NoData = `-32768`**（和 Global、Mosaic 都不一样），全幅尺寸 `(45440, 73907)`，`EPSG:4326`，分辨率 `1/1200°`（3 弧秒），外包矩形为 `73.498°E–135.088°E, 15.695°N–53.562°N`，`deflate` 压缩，无内嵌金字塔。其 XML 里给的数据集 DOI 为 **`10.48690/1524248`**。
- 注意区分“论文里的全球 HD 方法”和“门户上持续更新的全球 HD 产品”：Tuccillo 等 2025 年在 *Population and Environment*（47:42，DOI `10.1007/s11111-025-00514-6`）发表的 HD 全球基线方法论文，把自下而上建筑建模与自上而下子国家人口分配结合到了全球尺度（以 1° 瓦片组织矢量建筑特征，平衡了全球建模的可扩展性）。这是一篇方法论文，但门户上的 HD 国家包仍被官方标注为不再主动更新的历史数据集。

**LandScan USA**：
- 覆盖美国本土（CONUS）以及阿拉斯加、夏威夷和多个领地（如 PR、VI、AS、GU、MP 等）。下载后的外层 ZIP 里往往还嵌套着按区域组织的子压缩包，解压后记得再往里找一层，不是只有一层平铺 TIF。
- 门户年份范围 **2016–2021**（默认 2021），POST 时需要指定年份和 `'day'` 或 `'night'`。2021 版 RIS 引文给出的数据集 DOI 为 `10.48690/1527701`（2016–2020 对应 `10.48690/1523377` 至 `1523373`）。
- 2021 版官方摘要列出的建模群体包括 Residents（居民）、Prisoners（囚犯）、Workers（工人）、Students（学生）和 Shoppers（购物者），**明确不把所有游客和商务差旅流动人口都包进去**。做旅游热点地区（如夏威夷岛屿或国家公园）白天人口分析时，这一点尤其需要留意。

## 七、下载实操：证书问题、下载 API 的四个怪癖与可用脚本

### 1. 官网证书在测试时已过期

如果你最近几天点进 `https://landscan.ornl.gov` 看到浏览器的红色证书警告，不是你的电脑坏了。

我在 2026-12-26 直接对 `landscan.ornl.gov:443` 做 TLS 握手并用 `openssl x509` 检查，结果是：证书由 InCommon 签发，有效期为 **2026-05-20 至 2026-12-04**（UTC `notAfter=Dec 4 23:59:59 2026 GMT`）。也就是说，截至测试日这张证书**已经过期 22 天**。浏览器、Python `requests` 默认证书校验（报 `SSLCertVerificationError`）和标准 `curl` 都会拦截连接。

这属于网站运维侧的证书续期滞后，不代表数据停止分发。事实上，真正的下载文件和鉴权接口并不跑在这个过期域名下，而是跑在证书完全有效的 AWS 域名上——所以**在浏览器里遇到证书警告时，建议优先用下面的官方后端 API 脚本下载，而不是养成随手忽略 SSL 证书错误的习惯**。

### 2. 下载接口的四个“反直觉”实测行为

从官网前端 JS（约 1.8 MB 的 bundle）逆向确认并实测调通的下载流程如下：

1. **接口地址**：前端向 `POST https://hm52ct46i7.execute-api.us-east-1.amazonaws.com/prod/download` 发送 JSON。JSON 字段为 `email`、`primary_use`、`sector`、`product`、`productModifier1`（可选 `productModifier2`）。有效 `product` 值为：
   - 经典全球人口：`'global'`（`productModifier1` 为年份字符串，如 `'2024'`、`'2026'`）
   - 新一代 3″ 全球栅格：`'mosaic_global'`（注意门户下拉里 `value` 曾写作 `"LandScan Global Mosaic"` 而标签是 `LandScan Mosaic Global`，但 **POST body 里 `product` 字段必须是 `'mosaic_global'`**；`productModifier1` 为 `'2025'`）
   - 历史回溯序列：`'mosaic_timeseries'`（`productModifier1` 为 `'1975'` 至 `'2025'` 的年份字符串）
   - 归档产品：`'hd'`（modifier1 传国家 longname、modifier2 传 `'v1'`/`'v2'`）或 `'usa'`（年份 + `'day'`/`'night'`）
2. **响应 Content-Type 是 `application/json`，body 却是纯字符串 URL**：后端直接把预签名 S3 URL 字符串塞进响应体，并标上 `application/json`。所以直接写 `url = resp.json()` 会抛 `json.decoder.JSONDecodeError: Expecting value`。正确写法是 `resp.text.strip().strip('"')`。
3. **不发邮件，浏览器直接弹下载**：很多人填完邮箱一直在等邮件链接。实际上官网前端拿到 URL 后执行的是 `window.open(url, "_top")`——直接在当前页触发 S3 文件下载。填邮箱只是使用登记，链接不经过邮箱。
4. **预签名 URL 只能用 GET，不能用 HEAD**：S3 预签名把 HTTP 方法绑进了签名。实测对刚拿到的 URL 发 `requests.head(url)` 返回 **403 Forbidden**（导致一些默认先发 HEAD 检查文件大小的下载器或多线程下载工具直接报错退出）；而发 `GET` 正常，且支持 `Range` 断点/区间请求（实测请求 `bytes=0-1023` 返回 **206 Partial Content** 和精确的 1024 字节）。

另外，预签名 URL 带有 `Expires` 过期参数，**不要把它写死在代码里或博客文章里**，每次下载前动态申请即可。同理，不要把你自己刚生成的完整带签名链接贴到公开群或公网——在有效期内任何拿到链接的人都能下载。

### 3. 可直接运行的流式下载脚本

下面的脚本只访问证书有效的 AWS API 和 S3，**不需要跳过 SSL 验证**；使用流式写入 + `.part` 临时文件重命名，避免下到一半中断留下一个看似完整实则残缺的 ZIP：

```python
import requests

API_URL = "https://hm52ct46i7.execute-api.us-east-1.amazonaws.com/prod/download"

def download_landscan(out_path, product="global", m1="2024", m2=None,
                      email="your_name@example.org"):
    payload = {
        "email": email,
        "primary_use": "research",
        "sector": "academia",
        "product": product,          # global | mosaic_global | mosaic_timeseries
        "productModifier1": m1,      # 年份（如 '2024'），hd 产品时为国家英文名
    }
    if m2 is not None:               # 可选修饰符：如 usa 的 day/night，hd 的 v1/v2
        payload["productModifier2"] = m2

    # 1) 向后端申请新鲜预签名 URL（AWS 证书有效，切勿在这里加 verify=False）
    r = requests.post(API_URL, json=payload, timeout=30)
    r.raise_for_status()
    url = r.text.strip().strip('"')  # 关键：返回体是纯 URL 字符串，不是 JSON 字典
    assert url.startswith("https://"), f"Unexpected response: {r.text[:200]}"

    # 2) 流式 GET 下载（不要用 HEAD 预检大小，S3 签名不含 HEAD 会 403）
    with requests.get(url, stream=True, timeout=(15, 120)) as resp:
        resp.raise_for_status()
        with open(out_path + ".part", "wb") as f:
            for chunk in resp.iter_content(chunk_size=8 * 1024 * 1024):
                if chunk:
                    f.write(chunk)

    import os
    os.replace(out_path + ".part", out_path)
    print("Saved to", out_path)

# 示例：下载经典 Global 2024（约 123 MiB）
download_landscan("landscan-global-2024.zip", product="global", m1="2024",
                  email="your_name@example.org")
# 示例：下载 Mosaic 2025 昼/夜/环境/置信度整包（28.23 GiB，确认硬盘空间后再跑）
# download_landscan("mosaic-2025.zip", product="mosaic_global", m1="2025",
#                   email="your_name@example.org")
```

（上面 `download_landscan` 里的申请 URL 部分我已实测返回 HTTP 200 并得到 `https://ornl-backend-prod-...s3.amazonaws.com/...` 链接；后续 `Range GET` 实测返回 206 正常。）

**进阶提示：只取研究区，不必下整包**。因为 S3 支持 HTTP `Range`，而 Mosaic 的 TIF 在 ZIP 内又是零额外压缩（`STORED`）的 COG，理论上可以直接通过远程 ZIP 中央目录定位某个 TIF 的字节偏移，配合 GDAL `/vsicurl/` 只读取研究区对应的几块 512×512 tile。我实测就是这样在不下载 28.23 GiB 整包的情况下读完 4 个 COG 的窗口数据的；对于非 STORED（有二次 deflate）的普通 ZIP 成员，也可以用按偏移流式拉取该成员字节并解压的方式只抽取需要的文件（例如我只流式抽取了 HD China 包里所需的 TIF，而没有落下整个无关文件）。如果你要批量做多个小区域研究，这个思路比反复下几十 GB 压缩包高效得多；但如果只是下载一两个年份的 Global（每包才约 123 MiB），直接整包下载最省事。

## 八、许可、地图合规与规范引用

### 1. 许可：CC BY 4.0，允许商用但要署名

官网 `/licensing` 页面和 DataCite 元数据中的 `rightsList` 均明确写明许可为 **Creative Commons Attribution 4.0 International（CC BY 4.0）**。这意味着你可以自由复制、分发、改编（包括商业用途），核心义务是：
- **清晰署名**：给出原作品名称、ORNL 作者团队及对应**数据集 DOI**（不要只写一个官网首页链接，数据集每年 DOI 不同）。
- **标明改动**：如果你对栅格做了裁剪、重投影、聚合或重新配色，说明“已做修改”。
- **附上许可链接**（如 `https://creativecommons.org/licenses/by/4.0/`），且不要暗示 ORNL 官方为你修改后的衍生产品背书。三篇配套方法论文同样采用 CC BY 4.0 开放许可。

### 2. 地图合规提醒（面向国内公开发表）

LandScan 原始数据是 `EPSG:4326` 的全球规则网格，本身只包含像元数值、不带任何国界或省界矢量边界。但如果你要把人口结果叠加行政区划底图做成专题图在国内公开发表（论文、报告、公众号、展板等），务必注意：
- 涉及中国国界、省级边界、**台湾省、南海诸岛**等表达时，应使用符合国家标准和自然资源部《标准地图服务》规范的底图数据，公开发表的地图需按规定标注**审图号**，不要直接叠画来路不明的境外矢量边界或 GADM / Natural Earth 未经审定的国界表达中国版图。
- 不要直接在公开出版物中嵌入境外未获审图许可的在线瓦片服务（如直连 OSM、Google Maps 瓦片）作为底图。本文全部配图刻意只画纯数值像元热图和自绘原理框图，就是为了避开边界与底图合规风险。

### 3. 数据集与方法论文怎么一起引

规范的引用是“**所用具体数据集 DOI + 对应方法论文 DOI**”双引。例如：
- 用了 Global 2024：引用数据集 `10.48690/1532445`（或直接用 ZIP 内 `.ris` 文件）以及方法论文 Lebakula et al. (2025)。
- 用了 Global 2026：引用数据集 `10.48690/LSG/0EXD-MK45`；截至测试日尚无 2026 专属方法期刊论文，建议同时注明 Global 方法演进依据官方 2026 数据摘要，并可引 2025 年 Global 方法论文交代基础框架。
- 用了 Mosaic Global 2025：引用数据集 `10.48690/LSM/1MHC-AQ17` 与 Adams et al. (2025)。
- 用了 LSM-TS v2.0：引用数据集 `10.48690/he9y-d243`、官方技术报告 `10.2172/3015559`（以及回溯预印本 `10.31223/X5MV3R`，注意标注其为 preprint）。

核心论文的 BibTeX（卷期页码均从 PMC / 出版商 XML 与 PDF 核对）：

```bibtex
@article{lebakula2025landscan,
  author  = {Lebakula, Viswadeep and Sims, Kelly and Reith, Andrew and Rose, Amy and McKee, Jake and Coleman, Phil and Kaufman, Jason and Urban, Marie and others},
  title   = {LandScan Global 30 Arcsecond Annual Global Gridded Population Datasets from 2000 to 2022},
  journal = {Scientific Data},
  year    = {2025},
  volume  = {12},
  pages   = {495},
  doi     = {10.1038/s41597-025-04817-z}
}

@article{adams2025mosaic,
  author  = {Adams, Daniel S and Zimmer, Andrew and Tuccillo, Joseph and Moehl, Jessica and Stewart, Robert and Walters, Sarah and Bhaduri, Budhendra and Li, Peter and Urban, Marie},
  title   = {LandScan mosaic enables high-resolution gridded population estimates with explicit uncertainty},
  journal = {Scientific Reports},
  year    = {2025},
  volume  = {15},
  pages   = {44493},
  doi     = {10.1038/s41598-025-28125-z}
}

@article{tuccillo2025landscanhd,
  author  = {Tuccillo, Joseph V. and Moehl, Jessica and Adams, Daniel and Cunningham, Angela R. and others},
  title   = {LandScan HD: a high-resolution gridded ambient population methodology for the world},
  journal = {Population and Environment},
  year    = {2025},
  volume  = {47},
  pages   = {42},
  doi     = {10.1007/s11111-025-00514-6}
}
```

（注：HD 论文的题名与作者顺序按开放获取 PDF 首页核对；`47:42` 中 `47` 为卷号、`42` 为文章号。）

## 九、常见坑一页清单

| 现象 / 错误操作 | 真实原因（实测或官方说明） | 正确处理 |
|---|---|---|
| 算全图均值得到 `-14.1 亿` | Global 的 NoData 是 `-2147483647`，占全球像元 `65.88%` | 先 `a != ds.nodata` 掩膜，再统计 |
| 把 `0` 当 NoData 删掉 | 0 是合法的人口为 0 像元（占全球约 29.2%） | 只掩膜 `ds.nodata`，保留 0 |
| 对 `colorized.tif` 求和或拿 alpha 区分 0 和 NoData | 它是 4 波段 RGBA，且 alpha=0 同时合并了 0 和 NoData | 数值分析只用原始数值 `.tif` |
| `for y in range(2000, 2027)` 下载 Global 报找不到 2025 | Global 官方年份为 `2000–2024 + 2026`，2025 由 Mosaic 接替 | 显式跳过 2025 并说明缺口 |
| 把 Global 当夜间住宅人口与 WorldPop 住宅人口比 | Global 是 24 小时环境人口，口径不同 | 明确口径，或用 Mosaic day/night |
| 认为 30″ 像元面积 = 1 km² | 40°N 处 30″ 像元面积约 0.65 km² | 用 `sin φN − sin φS` 逐行算真实面积 |
| 把 HD / USA 当作当前最新年度数据 | 官网已将两者列为 legacy 不再主动更新 | 需要当前数据改用 Global / Mosaic |
| 把 LSM-TS v1.0 与 v2.0 拼成一条序列 | 基准年从 2024 变为 2025，模型重跑 | 整条研究只用同一个版本，认准 DOI |
| 用 `resp.json()` 解析下载接口报 `JSONDecodeError` | 后端返回 `application/json` 头但内容是裸 URL 文本 | 用 `resp.text.strip().strip('"')` |
| 下载器先 HEAD 请求预签名 URL 得到 403 | 预签名只绑定了 GET 方法 | 直接 GET（支持 `Range` 返回 206） |
| 浏览器打开官网报证书过期 | `landscan.ornl.gov` 证书于 2026-12-04 过期（截至 12-26 实测） | 用上面脚本走 AWS API 下载，不滥用 `verify=False` |
| 把论文伊洛伊洛精度指标当全球精度 | RMSE 2.04、F1 0.98 等只是特定案例区验证 | 用自己的 ground truth 验证，或参考 confidence 分布 |

## 十、参考资料与实测复现说明

**官方门户与文档：**
- LandScan 官方门户：[https://landscan.ornl.gov](https://landscan.ornl.gov)（产品 About、Licensing `/licensing`、Historical Datasets 说明；下载接口为官方前端调用的 AWS API Gateway 端点）
- 方法与技术报告 DOI（点击可跳转）：
  - Global 方法论文：Lebakula, V. et al. (2025). *Scientific Data*, 12, 495. [https://doi.org/10.1038/s41597-025-04817-z](https://doi.org/10.1038/s41597-025-04817-z)
  - Mosaic 方法论文：Adams, D. S. et al. (2025). *Scientific Reports*, 15, 44493. [https://doi.org/10.1038/s41598-025-28125-z](https://doi.org/10.1038/s41598-025-28125-z)
  - HD 全球基线方法论文：Tuccillo, J. V. et al. (2025). *Population and Environment*, 47, 42. [https://doi.org/10.1007/s11111-025-00514-6](https://doi.org/10.1007/s11111-025-00514-6)
  - LSM-TS v2.0 数据集 DOI：[https://doi.org/10.48690/he9y-d243](https://doi.org/10.48690/he9y-d243)；v1.0 DOI：[https://doi.org/10.48690/lsm/zew2-1n91](https://doi.org/10.48690/lsm/zew2-1n91)
  - LSM-TS 回溯技术报告（ORNL/TM-2026/4405）：[https://doi.org/10.2172/3015559](https://doi.org/10.2172/3015559)；回溯方法预印本（EarthArXiv，审稿中）：[https://doi.org/10.31223/X5MV3R](https://doi.org/10.31223/X5MV3R)
  - Global 2024 数据集：[https://doi.org/10.48690/1532445](https://doi.org/10.48690/1532445)；Global 2026 数据集：[https://doi.org/10.48690/LSG/0EXD-MK45](https://doi.org/10.48690/LSG/0EXD-MK45)；Global 2023：[https://doi.org/10.48690/1531770](https://doi.org/10.48690/1531770)
  - Mosaic Global 2025 数据集：[https://doi.org/10.48690/LSM/1MHC-AQ17](https://doi.org/10.48690/LSM/1MHC-AQ17)
  - HD China v1 元数据 DOI：`10.48690/1524248`；USA 2021 数据集 DOI：[https://doi.org/10.48690/1527701](https://doi.org/10.48690/1527701)

**实测环境记录（便于你日后复现时对照是否发生过版本更新）：**
- 核查日期：**2026-12-26**；软件：`rasterio 1.5.0`、`numpy`、`pyproj`、`requests`（Python 3.14）。远端大文件仅通过 HTTP Range 读取中央目录与所需窗口，未完整下载 28.23 GiB 的 Mosaic 包与 729 GiB 的 LSM-TS 序列；Mosaic 窗口读取结果已通过本地 HTTP Range 代理交由 GDAL `/vsicurl/` 原生解码（自动处理 ZSTD 与浮点 Predictor），并与本地流式抽取文件交叉核对一致。
- 官网年份下拉数组、产品选项列表来自当日官网前端打包脚本（bundle）内嵌配置；官网证书过期状态来自当日直接 TLS 握手与 X.509 证书解析。若你在数月或数年后阅读本文，建议先运行一次脚本里的申请请求并打开官网检查年份下拉框——人口数据集的版本和运维状态都在随时间变化。
