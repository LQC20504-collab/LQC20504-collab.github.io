---
title: "LandScan Population Data Explained: Know Which Product You Need First"
description: "Do you need to specify a LandScan product before writing about or downloading it? Yes. Classic LandScan Global (30 arc-second ambient population), 3-arc-second building-modelled LandScan Mosaic Global, the 1975–2025 Mosaic Time Series, and the now-archived LandScan HD and LandScan USA are different datasets. Based on real downloads and raster checks on 26 Dec 2026, this guide covers product selection, population metrics, NoData and area pitfalls, v1/v2 series incompatibility, download API quirks, licensing and citation."
date: 2026-12-26
tags: ["Geospatial Data", "Population"]
comments: true
ShowToc: true
TocOpen: false
math: true
---

If you judge by tutorial headlines, “LandScan population data” sounds like one single dataset: made by Oak Ridge National Laboratory (ORNL), free to download, gridded people. That assumption is where many users go wrong on step one. Someone looking for 1 km ambient population accidentally downloads a 28.23 GiB ZIP of 3-arc-second `float32` grids. Someone following a five-year-old tutorial hunts for LandScan HD without realising it is now labelled as a legacy dataset no longer actively updated. Someone else writes `for y in range(2000, 2027)` to batch-fetch classic LandScan Global and crashes on 2025 — a year that does not exist in the classic series.

So, **do you need to confirm which LandScan product you want before writing about or using it? Yes — more so than for most gridded datasets.** LandScan is no longer a single product. Its members differ not only by a factor of ten in pixel size, but fundamentally in **what population metric they estimate** (24-hour average presence vs. nighttime residence vs. separate daytime and nighttime grids), **how they model it** (top-down allocation of administrative totals vs. bottom-up Monte Carlo occupancy of individual buildings), and **whether ORNL is still updating them**.

This post covers the LandScan family landscape, a deep dive into classic **LandScan Global**, the mechanics of **LandScan Mosaic** and **Mosaic Time Series**, hands-on download API behaviour, common pitfalls, and licensing and map-compliance notes.

**Scope and evidence:**
- Everything labelled “measured” below — raster metadata, pixel counts, window sums, ZIP directory structures, download API responses, and TLS certificate dates — was verified by me on **26 December 2026** directly against the official portal frontend, AWS download endpoint, pre-signed S3 responses, and real GeoTIFF files (using Python 3.14, rasterio 1.5.0, numpy, and pyproj). Global 2024 and 2026 were tallied over every pixel via tiled reads. Spatial pixel comparisons for Mosaic and HD use a common longitude–latitude box of **115.7–117.3°E, 39.4–40.9°N**.
- That box is an arbitrary coordinate rectangle, **not an administrative boundary**; its summed pixel counts are not official populations of any city or district. All figures in this post are self-drawn schematics or cell-value heatmaps, **with no administrative borders or foreign map tile basemaps drawn**.
- Methods, version history, and accuracy figures come from the peer-reviewed papers and official technical reports cited by DOI at the end, and are kept separate from my own checks. Validation metrics from a paper’s case study are not global per-pixel accuracy guarantees.

## 1. Quick reference: what is in the LandScan family today

Here is the single most important structural fact I confirmed on the live portal: **as of 26 December 2026, the main download modal offers only three product options** — LandScan Global, LandScan Mosaic Time Series, and a product labelled `LandScan Mosaic Global` (whose internal frontend value is `LandScan Global Mosaic` and whose API code is `mosaic_global`). LandScan HD and LandScan USA live under the Historical Datasets download section near the bottom of the About page.

The official About page states it plainly, though much secondary writing still misses it:

> “LandScan HD and LandScan USA are legacy datasets that are no longer actively updated … They have been succeeded by LandScan Global and LandScan Mosaic.”

![LandScan family overview and temporal coverage](/images/landscan/landscan-family-en.png)

| Product | Nominal resolution | Population metric | Current portal years (checked dropdowns) | dtype / NoData (measured) | Package size scale | Maintenance & role |
|---|---|---|---|---|---|---|
| **LandScan Global (LSG)** | 30 arc-sec (~1 km; equator cell ≈ 0.86 km²) | **Ambient population** (24-hour average presence) | **2000–2024 + 2026 (no 2025)**, default 2026 | `int32` / **`-2147483647`** | ~**123 MiB / year** (ZIP) | **Actively updated flagship.** Top-down multivariate allocation |
| **LandScan Mosaic Global** | 3 arc-sec (~90–100 m) | **Ambient, day, night** grids plus **confidence** raster | **2025** only | `float32` / **`-9999`** (confidence too) | **28.23 GiB** ZIP (4 COGs) | **Active next-gen global product.** Bottom-up building Monte Carlo |
| **Mosaic Time Series (LSM-TS)** | 3 arc-sec | v1.0 ambient only; **v2.0 day / night / ambient** | Dropdown **1975–2025** | `float32` COG / **`-9999`** (LERC_ZSTD lossless) | Single-year ZIP measured **12.94–15.01 GiB**; full v2.0 archive listed as **729 GiB** | **Active hindcast series.** v1.0 and v2.0 are distinct releases |
| **LandScan HD** | 3 arc-sec (~90 m) | Primarily ambient population using building use & PDT | Not in main modal; country packs in archive (`v1`/`v2`) | China v1 measured: `int16` / **`-32768`** | China v1 remote ZIP ~**246.5 MiB** | **Legacy archive, no longer actively updated** |
| **LandScan USA** | 3 arc-sec (~90 m) | Separate **day / night** (US states & territories in nested packs) | Archive **2016–2021** (default 2021) | Separate day/night downloads via POST parameter | Nested sub-ZIPs by region | **Legacy archive, no longer actively updated** |

All products share the same licence: **CC BY 4.0 International**, confirmed both on the official `/licensing` page and in DataCite `rightsList` metadata (details in Section 8).

### 1.1 How to choose quickly

- **Global or multi-country annual comparisons, disaster exposure baselines, ~1 km grids** → **LandScan Global**, reading the version-evolution caveats in Section 3 first.
- **Daytime–nighttime population shifts (job centres swelling by day, suburbs by night), 100 m-scale detail, or per-pixel uncertainty indicators** → **LandScan Mosaic Global 2025**. Budget disk space and RAM: a single uncompressed `float32` global grid is ~93.3 GB in memory, so always read by window or block.
- **A 3-arc-second series back to 1975** → **LandScan Mosaic Time Series v2.0**, once you accept that history is backcast from a modern building footprint baseline. Never concatenate v1.0 and v2.0 into one time series.
- **Reproducing a specific older paper** → use the exact archived product and year it cites (HD country pack, USA 2016–2021, or a specific year of Global), rather than silently substituting the modern flagship.

## 2. Population metrics: who exactly is counted in a cell?

The most consequential distinction in gridded population data is between **where people sleep** and **where people are present**.

LandScan’s signature concept is **unwarned population** (or **ambient population**): the 24-hour average spatial distribution of people as they go about routine activities. Classic LandScan Global models this **24-hour ambient population**. You cannot split a single Global raster into “daytime” and “nighttime”, and a downtown commercial cell with a moderate Global value does not mean thousands of people sleep in office towers.

Newer **LandScan Mosaic** and legacy **LandScan USA** separate day and night. For Mosaic, the package gives `night`, `day`, and `ambient` rasters as separate model outputs — they are not simply two-way averages of one another (in our test window their sums are 24,336,543; 24,347,085; and 24,496,391 respectively).

Two conventions apply across the family:

1. **Pixel values are counts (people per cell), not densities (people per km²).** The Mosaic package `README.txt` states this explicitly, and Global works the same way. Treating raw values as density and comparing across latitudes distorts results (see Section 4).
2. **Pixel-is-area.** The GeoTIFF tag `AREA_OR_POINT = Area` means each value covers the rectangular footprint of that pixel; it is not a point measurement at the upper-left corner.

![Population metrics and modeling paradigms](/images/landscan/landscan-methods-en.png)

The toy example in the upper panel makes the metric concrete: Residential A has 1,000 people at night and 300 by day after 700 commute out, giving a 24-hour average around 650. Job hub B has 100 residents and 800 daytime occupants, averaging around 450. **Global’s ambient grid is neither pure residential population nor peak daytime occupancy.** Conversely, using residential-only grids to model midday heatwave or flood exposure in central business districts systematically misplaces people.

This is also the key difference from **WorldPop**, whose mainstream products are mostly **residential** population grids (constrained or unconstrained). Neither is universally better — they answer different questions. Subtracting WorldPop residential grids from LandScan Global ambient grids will manufacture “phantom population” in commercial cores and apparent “depopulation” in dormitory suburbs.

## 3. Deep dive: LandScan Global (the classic ~1 km product)

### 3.1 Top-down allocation and four method regimes

Global is built on **top-down dasymetric allocation**. For an administrative unit $A$ with an authoritative population total $P_A$, the model assigns a non-negative spatial weight $w_i$ to each pixel $i$ inside $A$ from over 40 geospatial input layers (building footprints, night-time lights, land cover, POIs, etc.), then redistributes the total proportionally to those weights:

$$p_i = P_A \cdot \frac{w_i}{\sum_{j \in A} w_j}$$

From the official methods paper (Lebakula et al., *Scientific Data*, 2025) and the 2026 dataset abstract, Global has **not** been one unchanging pipeline over 25 years:

- **2000–2014 and 2015–2022 belong to two distinct methodological architectures** in the paper’s workflow diagrams. From 2015 onward, building footprint data became a major spatial input. Treating 2014→2015 pixel-level differences purely as real population movement risks mistaking a model upgrade for demographic change.
- Input layers include OpenStreetMap, MGCP, Microsoft/Google building footprints, GHSL, VIIRS night-time lights, ESA WorldCover, SRTM elevation, MapSpace/PlanetSense POIs, and LSIB/GAUL boundaries among others.
- **2024 release:** ORNL describes selecting **one final output out of 55 machine-learning predictions**.
- **2026 release** (current portal default): the official abstract states predictions are averaged across **100 models** (trained on 2024 data), further combined with administrative-unit 2026 population totals. Inside the 2026 ZIP, file timestamps read `2026-09-21` (OSTI release date 2026-07-01); inside the 2024 ZIP they read `2025-10-06` (OSTI release date 2025-08-01). Both archives were repackaged after initial release — **do not use local file modification times to infer dataset versions**.

### 3.2 Why there is no Global 2025 on the portal

This is the most common surprise when visiting the portal today. Separating verified fact from interpretation:

- **Measured fact:** in the portal’s JavaScript bundle, `yearOptions` for Global contains **2000–2024 and 2026**, with `2026` active. Querying DataCite for `10.48690` LandScan DOIs returns a 2024 dataset DOI (`10.48690/1532445`) and a 2026 dataset DOI (`10.48690/LSG/0EXD-MK45`), but **no standalone Global 2025 dataset DOI**. Meanwhile, the 3-arc-second Mosaic Global product offers exactly one year: **2025**.
- **Interpretation:** given the release timing and the 2026 abstract explicitly citing training on 2024 data, 2025 looks like the transition year when ORNL’s global flagship release at ~100 m shifted to the new Mosaic line while classic Global jumped straight from 2024 to 2026. **That is an inference from portal state and abstracts, not a quote from a formal ORNL statement.** I found no standalone official notice explaining why Global 2025 was skipped. Whether a 2025 Global layer appears later remains an open question.

For batch scripts covering 2000–2026, write `list(range(2000, 2025)) + [2026]` explicitly and state the 2025 gap in your study design.

### 3.3 Annual dataset DOIs (do not assume consecutive numbers)

DOIs under `10.48690` are mostly sequential in early years, but with one out-of-order exception and format changes later on:

| Year | DOI | Year | DOI |
|---|---|---|---|
| 2000–2011 | `10.48690/1524196` through `10.48690/1524206` (sequential) | 2019 | `10.48690/1524214` |
| 2012 | **`10.48690/1524215`** (out-of-sequence number) | 2020 | `10.48690/1523378` |
| 2013–2018 | `10.48690/1524208` through `10.48690/1524213` | 2021 | `10.48690/1527702` |
| 2023 | `10.48690/1531770` (DataCite title is just *LandScan Silver Edition*) | 2022 | `10.48690/1529167` |
| 2024 | `10.48690/1532445` | 2026 | `10.48690/LSG/0EXD-MK45` (new hyphenated suffix style) |

Two small metadata traps observed in real files:
- Inside the 2024 ZIP, `lsglobal_2024_metadata.xml` writes the DOI link as `https://doi.org10.48690/1532445` — missing the slash after `doi.org`. Add `/` manually before opening it.
- Each annual ZIP contains exactly 5 entries (verified on 2024): `landscan-global-2024.tif` (raw counts), `landscan-global-2024-colorized.tif` (visual RGBA), `lsglobal_2024_metadata.xml`, `readme_global_colorized.txt`, and `LandScan Global 2024 Citation.ris`. **Import the bundled `.ris` file into Zotero or EndNote** rather than typing dataset authors by hand.

### 3.4 Measured raster specifications

Opening `landscan-global-2024.tif` and `landscan-global-2026.tif` with `rasterio` gives identical structural parameters:

| Attribute | Measured value | Practical implication |
|---|---|---|
| Bands & dtype | 1 band, `int32` | Integer people count, not floating-point density |
| NoData | **`-2147483647`** (`-2147483647.0` as float from rasterio) | **Not `-9999` and not `0`.** Zero is a valid unpopulated pixel |
| Shape (rows, cols) | `(21600, 43200)` | One single global lat/lon grid |
| CRS & resolution | `EPSG:4326`; `1/120°` (= 30 arc-seconds) | Units are decimal degrees, not metres |
| Bounds | `(-180, -90, 180, 90)` | Global extent, crosses the antimeridian seamlessly |
| Compression & tiling | `deflate`, internal tiles `512 × 512` | Efficient windowed reads |
| Internal overviews | **`[]` (none on the raw raster!)** | Zoomed-out rendering in GIS may feel slow; build overviews or use colorized for display |
| Pixel convention | `AREA_OR_POINT=Area` | Pixel-is-area |

### 3.5 65.88% of pixels are NoData: measured sums and means

I read both 2024 and 2026 rasters block by block (512×512 tiles) and accumulated sums in 64-bit integers after masking NoData. Full-image results (not sample estimates):

| Statistic | Global 2024 | Global 2026 |
|---|---|---|
| Global population sum (NoData masked) | **8,057,445,205** (~8.057B) | **8,296,929,537** (~8.297B) |
| Maximum population in one pixel | **143,777** | **148,138** |
| Pixels with population > 0 (share) | **45,902,969** (4.92%) | **45,722,273** (4.90%) |
| Pixels with population = 0 (share) | **272,470,451** (29.20%) | **272,651,147** (29.22%) |
| NoData pixels (share) | **614,746,580** (**65.88%**) | **65.88%** (same mask) |
| Total non-NoData pixels | **318,373,420** | **318,373,420** |

The non-NoData domain size is **identical** in both years (318,373,420 pixels) and matches the 2022 count reported in Table 4 of the 2025 Sci Data paper — meaning Global’s global land/sea mask is **held fixed across years**. The real variation occurs on roughly 4.9% of Earth’s total pixel grid (plus boundary cells shifting between 0 and small positive counts).

![NoData pitfall](/images/landscan/landscan-nodata-trap-en.png)

If you cast the raw array to `float` and call `.mean()` without masking `-2147483647`, you get about **`-1,414,778,613.2` people per pixel** (minus 1.41 billion!). Masked properly, the mean over the non-NoData domain is `25.308` people/pixel (2024), while the conditional mean over `> 0` pixels is `175.53`. Be clear which denominator your paper is using.

Verified tiled summary code (keeps memory low and avoids overflow):

```python
import numpy as np
import rasterio

path = "landscan-global-2024.tif"
with rasterio.open(path) as ds:
    nodata = ds.nodata
    total = n_valid = n_pos = sum_pos = 0
    for _, win in ds.block_windows(1):
        a = ds.read(1, window=win)          # int32 tile
        valid = a != nodata                 # mask -2147483647
        total += int(a[valid].sum(dtype=np.int64))
        n_valid += int(valid.sum())
        pos = valid & (a > 0)
        n_pos += int(pos.sum())
        sum_pos += int(a[pos].sum(dtype=np.int64))

print(f"Global population: {total:,}")
print(f"Non-NoData pixels: {n_valid:,}, pop > 0: {n_pos:,}")
print(f"Conditional mean (>0 px): {sum_pos / n_pos:.2f}")
# Measured output:
# Global population: 8,057,445,205
# Non-NoData pixels: 318,373,420, pop > 0: 45,902,969
# Conditional mean (>0 px): 175.53
```

### 3.6 The colorized file is for viewing, not analysis

Every Global ZIP also contains `landscan-global-YYYY-colorized.tif`. Because it looks polished and has built-in pyramids, it gets misused as an analysis raster. Measured properties:

- It is a **4-band RGBA `uint8` image, not a palettised single-band raster**. `ds.colormap(1)` raises `ValueError: NULL color table` because colours are baked into R, G, B channels. Never average or sum RGB values.
- `nodata=None` and it **does** carry overviews (`[2, 4, 8, 16, 32, 64, 128]`) — it is purpose-built for display.
- **`alpha == 0` hides both zero-population pixels and NoData pixels.** ORNL documentation notes that starting 2022-11-17, 0-value pixels in the colorized product switched from grey to transparent. I verified this in two places:
  - In our test window: colorized 2024 has `5,729` fully transparent pixels, matching the raw raster’s `5,729` zero-population pixels (no NoData in this window). For 2026 the counts are both `5,758`.
  - Over a Pacific Ocean patch (145–146°E, 15–16°N): raw NoData count `14,135` plus raw zero count `98` equals `14,233`, which matches colorized `alpha == 0` count `14,233` exactly.
- `readme_global_colorized.txt` defines 8 colour bins: `1–5`, `6–25`, `26–50`, `51–100`, `101–500`, `501–2500`, `2501–5000`, and `5001–185000` people/cell. Colour bins differ by product — HD’s scale caps at `251–30000` and USA’s at `251–35000` — so even visual colour comparison across products is unsafe without checking the legend.

Rule of thumb: **numbers come from `landscan-global-YYYY.tif`; `colorized` belongs on slides only.**

## 4. Area and density conversion: 30 arc-seconds is not 1 km²

“30 arc-seconds is about 1 km, so one pixel is one square kilometre, so the count is basically density.” That intuition breaks over most of the world.

At the equator, one arc-second of longitude is about `30.89 m` of ground length, so a 30-arc-second cell is about **`926.63 m` on a side** — area **`0.8586 km²`**, not `1.0 km²`. At 40°N it shrinks to **`0.6578 km²`** because east–west width scales with $\cos\varphi$. Across our test window (39.4–40.9°N), row-wise spherical areas for 30″ cells range from `0.649` to `0.663 km²`.

To convert counts to density properly, compute row area between latitudes $\varphi_N$ and $\varphi_S$ using the spherical trapezoid formula:

$$A_{\text{row}} = R^2 \cdot \Delta\lambda \cdot (\sin\varphi_N - \sin\varphi_S), \qquad \rho_i = \frac{p_i}{A_{\text{row},i}}$$

with $\Delta\lambda$ in radians and $R = 6{,}371{,}008.8\ \text{m}$. The script below ran directly on the real raster window:

```python
import numpy as np
import rasterio
from pyproj import Geod

with rasterio.open("landscan-global-2024.tif") as ds:
    win = rasterio.windows.Window(
        col_off=int(round((115.7 - ds.bounds.left) / ds.res[0])),
        row_off=int(round((ds.bounds.top - 40.9) / abs(ds.res[1]))),
        width=192, height=180,
    )
    a = ds.read(1, window=win).astype(np.float64)
    a[a == ds.nodata] = 0.0
    tr = ds.window_transform(win)

R = 6371008.8
dlam = np.deg2rad(tr.a)
dphi = np.deg2rad(abs(tr.e))
lat_n = np.deg2rad(tr.f - np.arange(a.shape[0]) * abs(tr.e))
lat_s = np.deg2rad(tr.f - (np.arange(a.shape[0]) + 1) * abs(tr.e))

area_row = (R**2 * dlam * (np.sin(lat_n) - np.sin(lat_s)) / 1e6)[:, None]
density = a / area_row
box_area = area_row.sum() * a.shape[1]
print(f"Window sum: {a.sum():,.0f}, spherical area: {box_area:,.2f} km², mean density: {a.sum()/box_area:,.1f}")

# Cross-check against exact WGS84 ellipsoidal area (keyword args are lons / lats)
lon0, lon1 = tr.c, tr.c + a.shape[1] * tr.a
lat0, lat1 = tr.f, tr.f - a.shape[0] * abs(tr.e)
geod = Geod(ellps="WGS84")
wgs_area_m2, _ = geod.polygon_area_perimeter(
    lons=[lon0, lon1, lon1, lon0], lats=[lat1, lat1, lat0, lat0]
)
print(f"WGS84 area: {abs(wgs_area_m2)/1e6:,.2f} km²")
```

Measured results:
- Window population sum: **24,853,701**. Spherical formula area: **22,681.27 km²**; exact WGS84 ellipsoidal area via `pyproj.Geod`: **22,705.72 km²** — a relative difference of only **0.108%**. Spherical row areas are more than accurate enough for pixel density mapping; reserve `pyproj.Geod` for strict geodetic accounting.
- Assuming “1 cell = 1 km²” inflates the window area to `192 × 180 = 34,560 km²`, an overestimate of **`+52.2%`** relative to WGS84 area. Average density drops from a true **1,094.6 people/km²** to an erroneous 719.3.
- Using exact row areas, maximum single-pixel equivalent densities inside our window are **59,194 people/km²** for Global 2024, **725,381** for HD China, and **400,648** for Mosaic ambient. A 3-arc-second cell can concentrate people into a tiny building footprint, so peak single-cell densities far exceed 1 km grids — that is resolution physics, not a claim that a neighbourhood housed 725,000 people/km² year-round.

Resampling note: when aggregating count grids, use **`Resampling.sum`** (or sum first, then divide by target area) — **never bilinear interpolation** on population counts. In the comparisons below, I aggregated 3″ grids to the 30″ Global grid with exact `10 × 10` block sums (equivalent to integer-multiple `rasterio.warp.reproject(..., resampling=Resampling.sum)`).

## 5. Side-by-side measured comparison on the test window

All numbers below come from reading the real rasters inside **115.7–117.3°E, 39.4–40.9°N** (an urban-to-mountain-fringe transition rectangle in northern China’s North China Plain edge; coordinate box, not an administrative unit).

| Grid | Window shape | dtype / NoData | Window sum | Max cell | Ratio to G24 sum |
|---|---|---|---|---|---|
| Global 2024 (30″) | `(180, 192)` | `int32` / `-2147483647` (0 NoData in window) | **24,853,701** | **38,985** | 1.000 |
| Global 2026 (30″) | `(180, 192)` | `int32` / `-2147483647` (0 NoData in window) | **24,805,416** | **33,168** | 0.998 |
| HD China v1 (3″, legacy) | `(1800, 1920)` | `int16` / `-32768` (0 NoData in window) | **27,121,737** | **4,777** | 1.091 |
| Mosaic 2025 ambient (3″) | `(1800, 1920)` | `float32` / `-9999` | **24,336,543.16** | **2,639.15** | 0.979 |
| Mosaic 2025 day (3″) | `(1800, 1920)` | `float32` / `-9999` | **24,347,085.01** | **3,079.80** | 0.980 |
| Mosaic 2025 night (3″) | `(1800, 1920)` | `float32` / `-9999` | **24,496,390.66** | **2,192.31** | 0.986 |

![Global 2024 vs 2026 measured window](/images/landscan/landscan-global-real-en.png)

Global 2024 vs. 2026 illustrates how stable box totals hide cell-level churn. Net window sum changes by just `-48,285` people (`-0.19%`), yet the maximum cell drops from 38,985 to 33,168, and the 99th percentile of absolute cell change reaches **977 people/cell** (maximum absolute change **5,817**). This is consistent with the 2025 methods paper’s advice not to read single-cell year-to-year differences as literal local migration.

Cross-product comparison (plotted on a common equivalent-density scale):

![Equivalent density and confidence across products](/images/landscan/landscan-compare-en.png)

Three findings stand out:

1. **Similar totals do not mean similar spatial maps.** Mosaic ambient sums to `0.979` times Global 2024’s window total (within 2.1%), and HD China v1 sums to `1.091` times G24. But after aggregating the 3″ grids to 30″ and correlating cells where `G24 > 0 or aggregated > 0`, Pearson’s `r` is only **`0.728`** for Mosaic vs. Global 2024 and **`0.709`** for HD vs. Global 2024. Roughly 2.27 × 10⁴ km² holds nearly the same total number of modelled people in Global and Mosaic, **placed in noticeably different cells**. Global spreads weights smoothly within administrative units; Mosaic concentrates them into mapped building footprints.
2. **The 3″ grids contain far more explicit zeros.** In the HD and Mosaic panels, light grey denotes zero population (light grey = 0 here, not NoData). In sparsely built mountain or agricultural cells, building-driven bottom-up models output zero or tiny floats, whereas Global’s smoother weights can produce the “peanut butter smear” effect cautioned about by the authors themselves.
3. **Confidence is not a global 0-to-1 mask; it is essentially provided only on populated cells.** Confidence is derived from the inverse of the 95th-to-5th percentile spread, normalised to `[0, 1]` (closer to 1 = tighter Monte Carlo distribution). Measured on this window:
   - **918,756** cells have `confidence != -9999` — **every single one of them has `ambient > 0`**. Zero unpopulated cells carry a non-`-9999` confidence value.
   - **2,537,244** cells have `confidence == -9999`: **2,537,194** of them have `ambient == 0`, plus just **50** cells with `ambient > 0` (edge exceptions).
   - In practice, the huge `-9999` areas in a confidence map are mostly “cells with zero modelled ambient population, where no interval is given”, not merely “low-confidence places”. In the fourth panel above they are coloured light grey separately (valid confidence range `0.0` to `0.9301`, median `0.557`).

### 5.1 Diurnal splits and confidence distribution

![Mosaic diurnal and confidence checks](/images/landscan/landscan-diurnal-en.png)

Measured on Mosaic’s rasters in the same box:

- **Day/night ratio:** on **703,744** pixels with `night >= 1`, `ambient >= 1`, and `confidence != -9999`, the median `day / night` ratio is **0.448**. The 25th–75th percentile interval is `[0.197, 3.077]` and the 5th–95th interval is `[0.185, 5.435]`. Pixels with ratio `< 0.5` (night-dominant) make up **50.9%**, and pixels with ratio `> 2` (day-dominant) make up **34.9%** — over 85% of the sample lies well away from a balanced 1:1 day/night split. This tidal signal is averaged away inside an ambient-only product.
- **Log-space correlation is modest:** restricting further to `day >= 1` so logs are finite (**684,455** pixels), Pearson `r` between `log10(night)` and `log10(day)` is **`0.463`**. Night population alone is a poor linear predictor of daytime presence at 3-arc-second scale.
- **Confidence by ambient population quartile:** splitting pixels with `ambient >= 1` and valid confidence into quartiles (~196,588 pixels per group):

| Ambient population bin (people per 3″ cell) | Pixels | Mean confidence | Median confidence |
|---|---|---|---|
| Q1: 1.0 – 5.7 | 196,588 | 0.313 | 0.186 |
| Q2: 5.7 – 16.1 | 196,588 | 0.488 | 0.577 |
| Q3: 16.1 – 34.2 | 196,588 | 0.605 | 0.707 |
| Q4: 34.2 – 2639.2 | 196,589 | 0.602 | 0.688 |

In this mixed urban–rural box, the lowest-population fringe quartile has markedly lower confidence (median 0.19), while confidence plateaus around a median near 0.70 above the second quartile. Treat that as an **empirical observation specific to this landscape**, not a universal global law. Likewise, the floor-estimation RMSE of 2.04 (MAE 0.63), residential F1 of 0.98, and 10,000 Monte Carlo simulations highlighted in the official Mosaic paper (Adams et al., *Scientific Reports*, 2025) come from its **Iloilo City, Philippines** validation case — not a promise of per-cell accuracy everywhere on Earth.

## 6. Deep waters: Mosaic, Mosaic Time Series, HD and USA versions

### 6.1 LandScan Mosaic Global 2025: huge ZIP, genuine COGs inside

The `product='mosaic_global'`, year `2025` download is a **28.23 GiB** ZIP. Reading its remote ZIP central directory over HTTP Range (without downloading the archive) revealed 12 entries:

- `landscan-mosaic-2025/ambient/landscan-mosaic-2025-ambient.tif` (**7.24 GiB** uncompressed size inside ZIP)
- `landscan-mosaic-2025/day/...-day.tif` (**7.24 GiB**)
- `landscan-mosaic-2025/night/...-night.tif` (**7.28 GiB**)
- `landscan-mosaic-2025/confidence/landscan-mosaic-2025-confidence.tif` (**6.48 GiB**)
- One `.xml` and one ArcGIS `.lyrx` file per TIF.

Two hands-on details worth knowing:

- **Inside the ZIP, all four TIFs are stored with `comp=0` (`STORED`, zero outer ZIP compression)** because they are already compressed internally. Internally, each GeoTIFF is `float32`, shape `(216000, 432000)` (432,000 columns × 216,000 rows — 100 times as many pixels as Global), `EPSG:4326`, resolution `1/1200°`, NoData `-9999`, **internal ZSTD compression (tag 50000) with Predictor=3, `512 × 512` tiles, and internal overviews `[2, 4, 8, 16, 32, 64]`**. They exceed 4 GiB so they are BigTIFFs, and they are genuine COGs that GDAL/rasterio windows read efficiently.
- **Dates and version labels do not line up neatly on first glance.** ORNL’s About page says Mosaic launched globally in **December 2025**, and the Sci Rep paper was published **2025-12-24**. The XML inside the current download points to DOI `10.48690/LSM/1MHC-AQ17`, Version `1.0`, date `2026-08-07`, while DataCite lists Issued year 2026 with Coverage year 2025. All four XML sidecars are byte-identical in size (15,019 bytes), share the same abstract, and contain a small keyword typo `uncertainly confidence`. **Cite the dataset DOI plus the version recorded in your downloaded XML**, not just “Mosaic 2025”.

Computationally, one full `float32` band at `(216000, 432000)` is ~93.3 GB uncompressed in RAM. Do not call `read(1)` on the whole array — window, clip by region, or aggregate to 30″ first.

### 6.2 Mosaic Time Series (LSM-TS): v1.0 and v2.0 are not interchangeable

LSM-TS is the product people turn to for long-term 3″ history, and the one most prone to version confusion. The portal’s `mosaicTimeSeriesYearOptions` spans **1975–2025**, but behind it sit two distinct dataset releases with different DOIs and anchor years:

| Dimension | LSM-TS v1.0 | **LSM-TS v2.0 (current release)** |
|---|---|---|
| Dataset DOI | `10.48690/lsm/zew2-1n91` | **`10.48690/he9y-d243`** |
| Years | 1975–2024 (50 years) | **1975–2025 (51 years)** |
| Population metric | Ambient only | **Day, night, and ambient** |
| Spatial anchor year | **2024** Mosaic baseline | **2025** Mosaic baseline |
| Full archive size | DataCite size ~380 GB | Release note lists **729 GiB**: 51 annual folders, 153 COGs, 561 files |
| Single-year package measured | — | 2025 ZIP **15.01 GiB**; 1975 ZIP **12.94 GiB**; inner `lsm-ts-YYYY-{ambient,day,night}.tif` ~5.0 GiB each, plus XML, `.aux.xml`, `.lyrx`, `README.txt`, and `lsm-ts-v2.0-release-note.pdf` |

**Official warning from the v2.0 release note: v2.0 is a completely new version, not a one-year extension of v1.0.** Because the spatial anchor changed from 2024 to 2025 and the hindcast model and constraints were updated, overlapping years differ between v1.0 and v2.0 — **and differences between the two versions must never be interpreted as population change**. Pin one version for your whole study and state its DOI.

Facts from the measured `README.txt` and release note inside a v2.0 package:
- All three grids are `float32` COGs with `NoData = -9999`; **`0` is a valid model value**; units are people (not density); `Pixel-is-area`. Compression is **`LERC_ZSTD` (lossless)** internally (and the outer ZIP then deflates them again, which is why extracted local `.tif` files behave as standard compressed COGs).
- Method phrasing appears as `centered-log-ratio share trajectories` (README) and `soft detailed-unit controls, hard canonical ADM1 closure` (release note: soft share controls on finer units, hard totals closure at ADM1 level).

How does ORNL backcast 2025 population to 1975? Based on the v2.0 release note, the companion EarthArXiv preprint (`10.31223/X5MV3R`, under review), and the ORNL technical report (`10.2172/3015559`, ORNL/TM-2026/4405):

1. **2025 Mosaic is the anchor** (the 2025 layer is a direct passthrough). Earlier years scale this spatial distribution using GHSL **built-surface change**, interpolating linearly between ~5-year GHSL epochs and averaging **4 half-cell offsets** to mitigate grid-alignment artefacts.
2. **Multi-level totals constraints:** national totals match **UN World Population Prospects (WPP) 2024 Medium** trajectories; subnational soft share targets come from aggregating LandScan Global; canonical ADM1 units are closed by hard constraint, with a **weak-support fallback** where building evidence is sparse.

Knowing this pipeline clarifies both its strength and its ceiling:
- It offers 51 annual epochs at 3″ with day/night/ambient splits and modern building-level spatial realism.
- Yet it is fundamentally a **modelled hindcast driven by modern building geometry, historical built-up area changes, and top-down population totals — not a 1975 survey of every building**. Sharp 3″ pixel geometry in 1975 does not mean historians measured population at 100 m resolution in 1975. Local historical shocks (conflicts, forced migration, village abandonment) that barely register in GHSL built-surface change can be smoothed away.

### 6.3 HD and USA: fine to use, but treat them as historical archives

**LandScan HD:**
- Listed by ORNL as a legacy dataset. The download API for HD uses `product='hd'`, `productModifier1` = country longname, and `productModifier2` = version (`'v1'`, `'v2'`).
- I downloaded the `HD China v1` raster: single-band `int16`, **NoData = `-32768`** (different from both Global and Mosaic), shape `(45440, 73907)`, `EPSG:4326`, `1/1200°` (3 arc-seconds), bounding box `73.498°E–135.088°E, 15.695°N–53.562°N`, `deflate` compression, no internal overviews. Its XML metadata lists DOI **`10.48690/1524248`**.
- Separate the **2025 global HD methods paper** from the **portal’s legacy HD downloads**. Tuccillo et al. (2025) in *Population and Environment* (47:42, DOI `10.1007/s11111-025-00514-6`, titled *LandScan HD: a high-resolution gridded ambient population methodology for the world*) combine top-down subnational totals with bottom-up building modelling at global scale, organised into 1° tiles of vector features. That paper advances the global methodology, while the country packs on the portal’s Historical Datasets section remain explicitly flagged by ORNL as not actively updated.

**LandScan USA:**
- Covers CONUS plus Alaska, Hawaii, and territories (PR, VI, AS, GU, MP, etc.). Downloaded ZIPs contain **nested regional sub-ZIPs** — after unzipping once, look inside for further archives rather than expecting a flat list of GeoTIFFs.
- Portal years are **2016–2021** (default 2021); POST requests need year plus `'day'` or `'night'`. The 2021 RIS file cites dataset DOI `10.48690/1527701` (2016–2020 correspond to `10.48690/1523377` down to `1523373`).
- The official 2021 abstract lists the modelled groups as Residents, Prisoners, Workers, Students, and Shoppers — **it does not include all tourists or business travellers**. That matters if you apply it to tourism-heavy islands or national parks.

## 7. Downloading in practice: TLS expiry, API quirks, and working code

### 7.1 The portal’s TLS certificate has expired

If your browser throws a red security warning when you open `https://landscan.ornl.gov` right now, your computer is fine.

I performed a live TLS handshake with `landscan.ornl.gov:443` on 26 December 2026 and inspected the certificate with `openssl x509`: it is issued by InCommon and valid from **2026-05-20 to 2026-12-04** (`notAfter=Dec 4 23:59:59 2026 GMT`). As of my check, the certificate had been **expired for 22 days**. Default `requests` calls (`SSLCertVerificationError`) and plain `curl` fail for the same reason.

This is an operations renewal lag, not a shutdown of the data. The download API and the S3 storage bucket run on separate AWS domains with **valid certificates**. Rather than making a habit of clicking past browser warnings or disabling TLS verification, you can bypass the portal host altogether and call the official backend download API directly.

### 7.2 Four counter-intuitive behaviours of the download API

Verified against the portal frontend JavaScript bundle (~1.8 MB) and live HTTP calls:

1. **Endpoint and payload:** `POST https://hm52ct46i7.execute-api.us-east-1.amazonaws.com/prod/download` with JSON fields `email`, `primary_use`, `sector`, `product`, `productModifier1` (and optional `productModifier2`). Valid `product` strings:
   - Classic Global: `'global'`, with `productModifier1` = year string (`'2024'`, `'2026'`, etc.).
   - Mosaic Global: `'mosaic_global'` (even though the frontend dropdown’s `value` string has been written as `"LandScan Global Mosaic"` with label `LandScan Mosaic Global`, the POST body must send `product: "mosaic_global"`; `productModifier1` = `'2025'`).
   - Mosaic Time Series: `'mosaic_timeseries'` (`productModifier1` = `'1975'`–`'2025'`).
   - Legacy products: `'hd'` (modifier1 = country longname, modifier2 = `'v1'`/`'v2'`) and `'usa'` (year + `'day'`/`'night'`).
2. **`Content-Type: application/json` with a bare string body:** the API returns HTTP 200 with a plain pre-signed S3 URL string in the body, labelled `application/json`. Calling `resp.json()` raises `JSONDecodeError: Expecting value`. Use `resp.text.strip().strip('"')`.
3. **It does not email you a link:** the frontend runs `window.open(url, "_top")` upon receiving the response — your browser starts downloading directly from S3. Entering an email address is usage registration, not delivery.
4. **Pre-signed URLs only allow GET, not HEAD:** S3 signs the HTTP method into the URL. I sent `requests.head(url)` to a freshly minted URL twice and got **403 Forbidden** both times. That breaks download managers or libraries that probe with `HEAD` before downloading. Plain `GET` works and supports `Range` requests: a test for `bytes=0-1023` returned **206 Partial Content** with exactly 1024 bytes.

Pre-signed URLs carry an `Expires` query parameter — **never hardcode or publish a full signed URL** (in a blog post, GitHub repo, or public chat); anyone holding it can download during its validity window. Request a fresh one each time.

### 7.3 Ready-to-run streaming downloader

This script touches only the AWS API and S3 endpoints, both with valid TLS certificates — **no `verify=False` needed**. It streams to a `.part` file and atomically renames on completion:

```python
import os
import requests

API_URL = "https://hm52ct46i7.execute-api.us-east-1.amazonaws.com/prod/download"

def download_landscan(out_path, product="global", m1="2024", m2=None,
                      email="your_name@example.org"):
    payload = {
        "email": email,
        "primary_use": "research",
        "sector": "academia",
        "product": product,          # global | mosaic_global | mosaic_timeseries
        "productModifier1": m1,      # year string (hd: country longname)
    }
    if m2 is not None:               # optional: usa day/night, hd v1/v2
        payload["productModifier2"] = m2

    # 1) Request a fresh pre-signed URL (valid AWS TLS cert; do not disable verification)
    r = requests.post(API_URL, json=payload, timeout=30)
    r.raise_for_status()
    url = r.text.strip().strip('"')  # response body is a bare URL string, not a JSON dict
    assert url.startswith("https://"), f"Unexpected response: {r.text[:200]}"

    # 2) Stream via GET (skip HEAD size probes: S3 signature rejects HEAD with 403)
    with requests.get(url, stream=True, timeout=(15, 120)) as resp:
        resp.raise_for_status()
        with open(out_path + ".part", "wb") as f:
            for chunk in resp.iter_content(chunk_size=8 * 1024 * 1024):
                if chunk:
                    f.write(chunk)

    os.replace(out_path + ".part", out_path)
    print("Saved to", out_path)

# Example: classic Global 2024 (~123 MiB)
download_landscan("landscan-global-2024.zip", product="global", m1="2024",
                  email="your_name@example.org")
# Example: Mosaic 2025 full package (28.23 GiB — check free disk space first)
# download_landscan("mosaic-2025.zip", product="mosaic_global", m1="2025",
#                   email="your_name@example.org")
```

(I tested the presign POST live while writing: HTTP 200 with a `https://ornl-backend-prod-...s3.amazonaws.com/...` URL, and verified `Range` GET returning HTTP 206.)

**Advanced tip: read only your study area without downloading 28 GiB.** Because S3 supports `Range` and Mosaic TIFs are `STORED` (uncompressed outer ZIP) COGs, you can locate a TIF’s byte offset via the remote ZIP central directory and read only the 512×512 COG tiles covering your region (I did exactly this for our window tests, routing GDAL `/vsicurl/` through a local HTTP Range proxy to S3 so GDAL handled BigTIFF + ZSTD + Predictor=3 decoding natively). For ordinary deflated ZIP members, fetching only that member’s byte range and decompressing its stream likewise lets you pull a single TIF out of a large archive without downloading the whole file. For one or two Global years (~123 MiB each), simple full downloads remain the easiest path.

## 8. Licence, map compliance, and proper citation

### 8.1 Licence: CC BY 4.0

Both the official `/licensing` page and DataCite `rightsList` specify **Creative Commons Attribution 4.0 International (CC BY 4.0)**. You may share and adapt the data, including for commercial purposes, provided you:
- Give appropriate attribution (dataset title, ORNL team, and the **specific dataset DOI**, not only a generic homepage URL).
- Indicate if you made changes (cropping, reprojection, aggregation, reclassification).
- Include a link to the licence (`https://creativecommons.org/licenses/by/4.0/`) and do not imply ORNL endorses your derivative product. The companion journal papers are likewise open access under CC BY 4.0.

### 8.2 Map compliance note

LandScan grids are numerical rasters in `EPSG:4326` and carry no country or provincial vector borders themselves. If you overlay them with administrative boundaries to produce published thematic maps:
- **For publication or public distribution inside China:** comply with Chinese surveying-and-mapping and map-review regulations. Use standard base maps from the Ministry of Natural Resources’ Standard Map Service with correct territorial representation (including Taiwan, the South China Sea islands, etc.) and cite an approval number (审图号) where required. Avoid overlaying unreviewed foreign boundary datasets as China’s national boundary, and avoid embedding unlicensed overseas online tile basemaps (e.g., direct Google Maps / OSM tile servers) in formally published maps.
- All figures in this post deliberately plot only pixel-value heatmaps or self-drawn diagrams with no administrative borders or external tile basemaps.

### 8.3 Citing dataset DOI + method DOI

Best practice is to cite **both the exact dataset DOI you downloaded and the matching method paper**. For example:
- Global 2024: dataset `10.48690/1532445` (or its bundled `.ris`) + Lebakula et al. (2025).
- Global 2026: dataset `10.48690/LSG/0EXD-MK45`; as of testing there is no separate 2026 journal methods article yet, so cite the official 2026 dataset abstract/version notes for the model change alongside the 2025 Global methods paper for general background.
- Mosaic Global 2025: dataset `10.48690/LSM/1MHC-AQ17` + Adams et al. (2025).
- LSM-TS v2.0: dataset `10.48690/he9y-d243` + ORNL technical report `10.2172/3015559` (plus the preprint `10.31223/X5MV3R`, clearly labelled as a preprint).

BibTeX for the three main journal papers (volume and article numbers checked against PMC/publisher XML and PDF):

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

## 9. One-table checklist of common pitfalls

| Symptom or mistake | Verified cause | Fix |
|---|---|---|
| Global mean comes out to `-1.41 billion` | NoData is `-2147483647` on 65.88% of all pixels | Mask with `a != ds.nodata` before statistics |
| Deleting `0` as missing data | `0` is a valid zero-population pixel (~29.2% of grid) | Mask only `ds.nodata` |
| Summing `colorized.tif` or using alpha to separate 0 from NoData | 4-band RGBA; `alpha = 0` merges zero population and NoData | Use raw numeric `.tif` for any numbers |
| `range(2000, 2027)` fails on Global 2025 | Global portal years are `2000–2024 + 2026` | Explicitly skip 2025 and state the gap |
| Treating Global as nighttime residential population | Global models 24-hour ambient population | Match metric to question, or use Mosaic day/night |
| Assuming 30″ pixel = 1 km² | At 40°N a 30″ cell covers ~0.65 km² | Compute row area via `sin φN − sin φS` |
| Using HD / USA as current-year releases | ORNL lists both as legacy, no longer actively updated | Switch to Global / Mosaic for current products |
| Stitching LSM-TS v1.0 and v2.0 into one curve | Different anchor years (2024 vs 2025) and re-run model | Use a single release and cite its DOI |
| `JSONDecodeError` parsing download API response | Bare URL string served with `application/json` header | Parse `resp.text.strip().strip('"')` |
| 403 on `HEAD` to pre-signed S3 URL | Signature covers `GET` only | Use `GET` (supports `Range`, returns 206) |
| Browser blocks `landscan.ornl.gov` with expired certificate | Portal cert expired 2026-12-04 (verified 22 days overdue on Dec 26) | Use the Python script against the AWS API; avoid careless `verify=False` |
| Quoting Iloilo RMSE/F1 as global accuracy | Case-study validation metrics only | Validate locally or report confidence distributions |

## 10. References and reproducibility notes

**Official portal and DOIs:**
- LandScan portal: [https://landscan.ornl.gov](https://landscan.ornl.gov) (About, Licensing `/licensing`, Historical Datasets; downloads resolved via the official AWS API Gateway endpoint).
- Lebakula, V. et al. (2025). *Scientific Data*, 12, 495: [https://doi.org/10.1038/s41597-025-04817-z](https://doi.org/10.1038/s41597-025-04817-z)
- Adams, D. S. et al. (2025). *Scientific Reports*, 15, 44493: [https://doi.org/10.1038/s41598-025-28125-z](https://doi.org/10.1038/s41598-025-28125-z)
- Tuccillo, J. V. et al. (2025). *Population and Environment*, 47, 42: [https://doi.org/10.1007/s11111-025-00514-6](https://doi.org/10.1007/s11111-025-00514-6)
- LSM-TS v2.0 dataset: [https://doi.org/10.48690/he9y-d243](https://doi.org/10.48690/he9y-d243); LSM-TS v1.0 dataset: [https://doi.org/10.48690/lsm/zew2-1n91](https://doi.org/10.48690/lsm/zew2-1n91)
- LSM-TS technical report (ORNL/TM-2026/4405): [https://doi.org/10.2172/3015559](https://doi.org/10.2172/3015559); hindcast preprint (EarthArXiv, under review): [https://doi.org/10.31223/X5MV3R](https://doi.org/10.31223/X5MV3R)
- LandScan Global 2024 dataset: [https://doi.org/10.48690/1532445](https://doi.org/10.48690/1532445); Global 2026: [https://doi.org/10.48690/LSG/0EXD-MK45](https://doi.org/10.48690/LSG/0EXD-MK45); Global 2023: [https://doi.org/10.48690/1531770](https://doi.org/10.48690/1531770)
- LandScan Mosaic Global 2025 dataset: [https://doi.org/10.48690/LSM/1MHC-AQ17](https://doi.org/10.48690/LSM/1MHC-AQ17)
- HD China v1 metadata DOI: `10.48690/1524248`; LandScan USA 2021 DOI: [https://doi.org/10.48690/1527701](https://doi.org/10.48690/1527701)

**Reproducibility environment:**
- Checked on **26 December 2026** with Python 3.14, `rasterio 1.5.0`, `numpy`, `pyproj`, and `requests`. Remote archives were inspected via HTTP Range requests against ZIP central directories and targeted byte ranges rather than downloading the 28.23 GiB Mosaic or 729 GiB LSM-TS archives in full. Mosaic window reads were decoded by GDAL (`/vsicurl/` via a local HTTP Range proxy to S3) and cross-checked against streamed local extracts so that ZSTD and floating-point predictor decoding matched GDAL natively.
- Portal year dropdown arrays, product option values, and historical-dataset notes were read from the live frontend bundle on that date; TLS expiry came from a direct socket handshake and X.509 parse. If you read this months or years later, re-check the portal dropdowns and run a fresh presign request — dataset releases and site operations change over time.
