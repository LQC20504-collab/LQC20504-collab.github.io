---
title: "CLCD: The 30-Metre Basemap for Four Decades of Land Change in China"
description: "A deep guide to Wuhan University's China Land Cover Dataset (CLCD): the latest v1.0.5 runs through 2025, yet 1986–1989 do not exist as annual rasters; what the famous 79.31% accuracy figure really means; and a hands-on field manual covering the class palette, spatiotemporal filter, area statistics and transition matrices."
date: 2026-12-25
tags: ["Geospatial Data", "Land Cover"]
comments: true
ShowToc: true
TocOpen: false
math: true
---

If you work on urban expansion, ecological restoration, or land-use change in China, you have almost certainly used or cited **CLCD** — the China Land Cover Dataset. Thirty-metre resolution, annual updates, nationwide coverage, open download, produced by Jie Yang and Xin Huang's team at Wuhan University. For Chinese land-cover work, it has become the default starting point.

It is also misused in remarkably consistent ways.

Many papers and tutorials describe it as "41 consecutive epochs from 1985 to 2025." In fact, the official release **contains no rasters for 1986–1989 at all**. Many others cite an "overall accuracy of about 80%" without realising that on a third-party validation set in the original paper, overall accuracy drops to **54.57%**. And plenty of users count pixels on an unprojected latitude/longitude grid to compute area, apply bilinear interpolation when reprojecting categorical rasters, or hard-code standard pinyin province names and then fail to find files for Liaoning or Guangdong.

This guide is not another "30 m, random forest, high accuracy" summary. It walks through CLCD's **temporal coverage, version history, classes and colour table, production pipeline, accuracy limits, and working code** in enough detail to use it without surprises.

**Scope and evidence: the file manifests, projection parameters, TIFF internals, pixel counts and code below were all verified by me directly against the official Zenodo API, the classification spreadsheet, and real GeoTIFF files on 25 December 2026. Methods, accuracy figures and 1985–2019 land-change statistics come from the peer-reviewed companion paper (Yang & Huang, ESSD, 2021). Original findings from the paper and my own hands-on checks are labelled separately throughout.**

## 1. Quick reference: what CLCD is

| Item | Specification (based on the current release, v1.0.5) |
|---|---|
| Full name | China Land Cover Dataset (CLCD) |
| Developers | Jie Yang and Xin Huang, Wuhan University |
| Spatial resolution | 30 m × 30 m (one pixel = 900 m² = 0.09 ha) |
| Temporal coverage | Labelled **1985–2025**; in practice **1985 plus annual 1990–2025**, i.e. **37 epochs** (1986–1989 missing) |
| Classification scheme | **9 level-1 classes**: Cropland, Forest, Shrub, Grassland, Water, Snow/Ice, Barren, Impervious, Wetland |
| Pixel values | Integers `1`–`9` for the nine classes; **`0` is NoData** (background / outside target area) |
| Projection | **Albers Equal Area Conic** (WGS84 datum, central meridian 105°E, standard parallels 25°N / 47°N), units in metres |
| File format | In v1.0.5 all national rasters are GeoTIFF exported as **Cloud Optimized GeoTIFF (COG)** with built-in colour tables and overviews |
| Licence | **CC BY 4.0** (free to use and adapt with attribution) |
| Official distribution | [Zenodo v1.0.5 record](https://zenodo.org/records/18180184), version DOI `10.5281/zenodo.18180184` |
| Concept DOI (always latest) | `10.5281/zenodo.4417809` (verified to redirect to the newest version record) |
| Companion method paper | Yang, J. & Huang, X. (2021), *Earth System Science Data*, 13, 3907–3925. DOI `10.5194/essd-13-3907-2021` |

In one sentence: **CLCD is one of the most convenient open basemaps for long-term, 30 m, level-1 land-cover dynamics in China — but it maps land cover, not administrative land-use designation, and it is not a crop or tree-species product.**

The distinction between land *cover* and land *use* matters. Whether a parcel is legally designated permanent basic farmland, or whether a building is an industrial warehouse or an office tower, is a question of function and regulation. A CLCD pixel label answers only what physically covers the ground. Its class `8` is called *Impervious* — a physical surface that resists water infiltration. It is not an urban construction-land permit map, and it does not separate factories from apartments.

## 2. Temporal coverage: 1985–2025 is not 41 continuous years

This is the single most common misstatement about CLCD. I checked the complete file manifest of Zenodo v1.0.5: 76 files totalling roughly 60.6 GB. Of these, 74 are year-specific raster deliverables:

- **37 national GeoTIFFs**: `CLCD_v01_1985_albert.tif`, followed by `CLCD_v01_1990_albert.tif` through `CLCD_v01_2025_albert.tif`;
- **37 provincial ZIP archives**: matching the exact same 37 years;
- Plus one classification workbook (`CLCD_classificationsystem.xlsx`) and one overview figure (`CLCD.jpg`).

The available year set is therefore **`{1985} ∪ {1990, 1991, …, 2025}` — 1 + 36 = 37 epochs**. If you write `for y in range(1985, 2026)` to batch-read files, it will crash at 1986. You did not miss a download; those four years were never published as annual maps.

### 2.1 Why 1986–1989 are missing — and why "1985" is not strictly 1985

The paper explains both points in Sections 2.1 and 4.4, and both trace back to **the uneven archive of early Landsat 5 imagery**:

- Before Landsat 7 launched in 1999, Landsat 5 was virtually the only operational platform. It had **no onboard tape recorder**, relay communications via satellite were lost in 1992, and acquisitions before 1990 followed a commercial pre-order scheme — ground stations had to place an order for an image to be recorded.
- As a result, Landsat 5 coverage over China becomes reasonably regular in northern China only around **1986**, and over parts of the northwest not until **1988**. Cutting a strict calendar-year composite for 1985 would leave large parts of western China data-sparse or empty.
- The authors' solution: **combine all available pre-1990 Landsat surface-reflectance acquisitions to build a single baseline map labelled `1985`**, and produce annual maps from 1990 onward. The Zenodo release accordingly ships that 1985 baseline and the annual series from 1990 onward — no separate 1986–1989 annual products.

For time-series modelling this has real consequences: **`1985.tif` blends surface information from roughly the late 1980s leading up to 1990**, not purely 1985 observations. When plotting trajectories or fitting trends, respect the true spacing on the time axis (five years separate 1985 and 1990, not one), or explicitly describe your starting epoch as a "nominal 1985 baseline".

### 2.2 The paper stops at 2019 — so what are the 2020–2025 maps?

CLCD has one peer-reviewed companion methods paper: the ESSD article published in August 2021, which documents and validates the initial release (**1985 and 1990–2019**). Since then, the authors have extended the series through rolling **Zenodo version updates**; to date there is no second ESSD paper covering 2020–2025.

Here is the official release history I verified from Zenodo's version records:

| Version | Published | Coverage through | Key change | Version DOI |
|---|---|---|---|---|
| Initial deposit | 2021-01-05 | 1985, 1990–2019 | Original archive linked in the ESSD paper (DOI `10.5281/zenodo.4417810`) | `10.5281/zenodo.4417810` |
| v1.0.0 | 2021-08-28 | 2020 | Filenames distinguish geographic WGS84 from `_albert` projected rasters | `10.5281/zenodo.5210928` |
| v1.0.1 | 2022-08-09 | 2021 | Province-boundary gap filling, internal overviews; parallels stated as 25°/47° | `10.5281/zenodo.5816591` |
| v1.0.2 | 2023-08-01 | 2022 | **Switched updates to Landsat Collection 2 SR**; exported as **COG** with colour tables and overviews | `10.5281/zenodo.8176941` |
| v1.0.3 | 2024-08-01 | 2023 | Annual rolling update | `10.5281/zenodo.12779975` |
| v1.0.4 | 2025-07-10 | 2024 | Annual rolling update | `10.5281/zenodo.15853565` |
| **v1.0.5** | **2026-01-08** | **2025** | **Current latest version**, retaining COG, colour tables and Collection 2 SR updates | **`10.5281/zenodo.18180184`** |

Two practical rules follow from this table:

1. **For multi-year analysis, pull all of your years from a single Zenodo version.** New releases re-export files, standardise packaging and adjust projection metadata or fill seams. Combining 1990–2015 from a 2021 archive with 2016–2025 from the 2026 archive mixes version-processing differences into your land-cover change signal.
2. **In papers, cite the specific version DOI, not only a drifting "latest" link or the concept DOI.** The concept DOI `10.5281/zenodo.4417809` is handy for a "download the latest version here" link. Reproducibility, however, depends on whether you used v1.0.4 or v1.0.5 — state the version number and its specific DOI in your methods and references.

![CLCD temporal coverage and version history](/images/clcd/clcd-coverage-en.png)

*Figure 1: Year coverage and official release history of CLCD v1.0.5. Note the 1986–1989 gap, and the distinction between the paper-validated period (through 2019) and later rolling Zenodo updates. (Drawn by the author from official Zenodo records.)*

## 3. Nine classes and the official colour table: details you miss by eyeballing

CLCD uses nine level-1 classes encoded as integers `1`–`9`, with `0` as NoData background. I downloaded `CLCD_classificationsystem.xlsx` from the official record and also parsed the ColorMap tag embedded inside a real GeoTIFF: **the two match exactly**, and GIS software such as QGIS or ArcGIS renders the official palette automatically.

| Value | Official name | Chinese name | Official RGB | Swatch |
|---|---|---|---|---|
| 1 | Cropland | 耕地 | `(250, 227, 156)` `#FAE39C` | <span style="display:inline-block;width:28px;height:15px;background:#FAE39C;border:1px solid #999;border-radius:3px;"></span> |
| 2 | Forest | 林地 | `(68, 111, 51)` `#446F33` | <span style="display:inline-block;width:28px;height:15px;background:#446F33;border:1px solid #999;border-radius:3px;"></span> |
| 3 | Shrub | 灌木 | `(51, 160, 44)` `#33A02C` | <span style="display:inline-block;width:28px;height:15px;background:#33A02C;border:1px solid #999;border-radius:3px;"></span> |
| 4 | Grassland | 草地 | `(171, 211, 123)` `#ABD37B` | <span style="display:inline-block;width:28px;height:15px;background:#ABD37B;border:1px solid #999;border-radius:3px;"></span> |
| 5 | Water | 水体 | `(30, 105, 180)` `#1E69B4` | <span style="display:inline-block;width:28px;height:15px;background:#1E69B4;border:1px solid #999;border-radius:3px;"></span> |
| 6 | Snow/Ice | 冰雪 | `(166, 206, 227)` `#A6CEE3` | <span style="display:inline-block;width:28px;height:15px;background:#A6CEE3;border:1px solid #999;border-radius:3px;"></span> |
| 7 | Barren | 裸地 | `(207, 189, 163)` `#CFBDA3` | <span style="display:inline-block;width:28px;height:15px;background:#CFBDA3;border:1px solid #999;border-radius:3px;"></span> |
| 8 | Impervious | 不透水面 | `(226, 66, 144)` `#E24290` | <span style="display:inline-block;width:28px;height:15px;background:#E24290;border:1px solid #999;border-radius:3px;"></span> |
| 9 | Wetland | 湿地 | `(40, 155, 232)` `#289BE8` | <span style="display:inline-block;width:28px;height:15px;background:#289BE8;border:1px solid #999;border-radius:3px;"></span> |
| 0 | — (background / NoData) | 背景 / 缺测 | `(0, 0, 0)` (first colormap entry) | Must be excluded from area totals |

Four things are worth knowing before you open a map:

- **Impervious surfaces are magenta-pink, not grey.** Many people assume built-up areas are dark grey or reddish brown and end up confusing class `8` with class `7` (Barren, light khaki-brown). Urban expansion in CLCD lives in code `8`, colour `#E24290`.
- **Water (5) and Wetland (9) are neighbouring shades of blue.** Water is a medium azure `(30, 105, 180)`; wetland is a brighter cyan-blue `(40, 155, 232)`. On a national map they are nearly indistinguishable visually. If you study floodplains, marshes or lake margins, never delineate areas by eye — query the pixel values.
- The official spreadsheet contains a tiny typo in row 6: `Sonw/Ice` instead of `Snow/Ice`. When writing scripts that read class names from the workbook, join on the `ID` column rather than exact strings.
- **Nine level-1 classes are necessarily coarse and boundaries are fuzzy.** Open woodland with grass beneath: forest or grassland? Tree crops and orchards sit awkwardly between forest and cropland at this hierarchy level. Use CLCD for level-1 dynamics; do not expect it to separate coniferous from broadleaved forest, and do not treat it as a crop map.

Below is the official overview figure included in the Zenodo release. It shows national maps for 1985, 1999, 2009 and 2019, plus a series of individual annual maps on the right — notice how consistently the magenta impervious surface tracks the North China Plain and coastal urban corridors:

![Official CLCD overview figure](/images/clcd/clcd-overview-official.jpg)

*Figure 2: Official CLCD overview figure (file `CLCD.jpg`, credit: Jie Yang & Xin Huang, Zenodo v1.0.5, CC BY 4.0 licence; original map approval number GS(2016)1569, with South China Sea islands inset as supplied by the authors).*

## 4. How it is made: turning 335,709 Landsat scenes into annual maps

The technical specifications in this section come from the 2021 ESSD paper and describe the initial production chain. Later updates follow the same general framework, but switched the Landsat input collection from Collection 1 to **Collection 2 Surface Reflectance (C2 SR)** because USGS no longer maintains Collection 1.

### 4.1 Imagery and preprocessing

- **Platform**: Google Earth Engine (GEE), running pixel-wise cloud computation without downloading raw scenes locally.
- **Image volume**: **335,709 Landsat scenes** in total for the initial product.
- **Sensor cohorts**: Spectral band widths differ slightly across Landsat sensors. To limit band-width mismatch, the authors used **Landsat 8 OLI only after 2013**, and combined **Landsat 5 TM with Landsat 7 ETM+ before 2013** (citing good spectral consistency between TM and ETM+).
- **Cloud and cloud-shadow masking**: USGS surface-reflectance products with clouds and shadows screened by the **CFmask** algorithm, plus SRTM terrain variables as inputs (which help separate terrain-driven shadow from land-cover classes).

### 4.2 Thirty-six input features: far more than a mean NDVI

If you classify land cover from "annual maximum NDVI" alone, evergreen forest and seasonal crops can look identical because both reach high greenness during their peak growing phase. CLCD instead builds **pixel-wise temporal composites** — summarising each pixel's behaviour across the whole year and combining that with terrain and location.

| Feature group | Count | Composition | Source |
|---|---|---|---|
| Spectral bands | 12 | Six bands (blue, green, red, NIR, SWIR1, SWIR2) as the within-year **50th-percentile** reflectance, plus the six band values on the date of **maximum NDVI** | Landsat |
| Normalised spectral indices | 16 | Eight indices (combining SWIR, NIR and visible bands, including a vegetation index) as summary values and at the maximum-NDVI observation | Landsat |
| Temporal variability | 3 | Within-year **standard deviation of NDVI, MNDWI (modified water index) and NDBI (built-up index)** — capturing phenological amplitude | Landsat |
| Topography | 3 | **Elevation, slope and aspect** (slope and aspect derived from DEM) | SRTM |
| Location | 2 | Pixel **latitude and longitude** (land-cover patterns carry strong spatial priors) | Coordinates |
| **Total** | **36** | | |

Why include the **standard deviations** of NDVI, MNDWI and NDBI? Because the sharpest difference between cropland and forest often lies not in how green they get, but in **how much they swing through the year** — a harvested field drops abruptly, whereas a mature forest's seasonal curve is smoother. Spectral standard deviation packs that phenological rhythm into the classifier.

### 4.3 Training samples: where 45,000 samples came from

For continental-scale supervised mapping, the bottleneck is rarely the classifier — it is obtaining **abundant, unbiased training labels**. CLCD combines automated extraction with manual interpretation:

1. **Stable samples from CLUD (27,000)**: China's Land-Use/Cover Datasets (CLUD) provide seven epochs of human–computer interactive interpretation (1980s, 1990, 1995, 2000, 2005, 2010, 2015). The authors kept only pixels whose class **never changed across all seven CLUD epochs** as a candidate pool, overlaid **1,665 hexagons with 0.5° side length** across China, generated 20 random points per hexagon for spatial balance, and drew 27,000 training samples.
2. **Visually interpreted unchanged sites (2,200 sites = 18,000 Landsat pixels)**: CLUD stops at 2015, so to cover the series up to 2019 and beyond the authors manually interpreted 2,200 long-term stable sites across China. Interpretation drew on **1985–2019 Landsat NDVI time series, 2001–2019 MODIS EVI/NDVI curves, high-resolution Google Earth imagery, and even Google Maps photo spheres (Street View panoramas)**.

The paper gives a telling anecdote: a candidate point near 42.54°N, 117.15° E looks completely smooth in Google Earth, making it hard to tell **bare soil** from **withered grassland** by texture alone. Only a ground-level Google Maps photo sphere confirmed it was **grassland**. That is also a reminder of how CLCD handles spectrally ambiguous pairs (bare soil vs dry grass, urban green space vs cropland): they depend heavily on curated priors.

### 4.4 Random forest classification

- The classifier is a **Random Forest** with **200 trees**.
- To reduce single-year cloud gaps and weather anomalies, classifiers were trained on feature composites built not only from the target year, but from **the target year plus its two adjacent years**.
- The output is a preliminary national class map for each year, which then passes through post-processing — the subject of the next section.

## 5. Post-processing is where much of the value sits: 3×3×3 filtering and logical reasoning

Classifying each year in isolation produces a classic artefact: a parcel labelled cropland in 2005, impervious surface in 2006, and cropland again in 2007. Cities rarely build a neighbourhood and bulldoze it back into wheat a year later; most such one-year jumps are classification noise.

CLCD applies a post-processing chain with two components: **spatiotemporal filtering** and **logical reasoning**. This is a major reason why its trajectories look smoother than raw one-off random-forest maps.

### 5.1 Spatiotemporal filtering: majority vote inside a 3×3×3 window

The authors combine a spatial neighbourhood (3×3 pixels) with a temporal neighbourhood (3 years, `t−1` to `t+1`) into a $3 \times 3 \times 3 = 27$-voxel cube. When a pixel $i$'s label $L_{i,t}$ in year $t$ differs from its label $L_{i,t-1}$ in the previous year, they compute a consistency probability $P_{i,t}$ for the new label inside that window:

$$
P_{i,t} = \frac{1}{27} \sum_{k=t-1}^{t+1} \sum_{x=x_0-1}^{x_0+1} \sum_{y=y_0-1}^{y_0+1} \mathbf{1}\left(L_{x,y,k} = L_{i,t}\right)
$$

The decision rule is straightforward:

- **$P_{i,t} > 0.5$**: the new label is supported by the majority of the spatiotemporal neighbourhood, so the change is treated as real and kept;
- **$P_{i,t} \le 0.5$**: too few neighbours share the new label, so it is treated as a classification error and the pixel's year-$t$ label is **reverted to $L_{i,t-1}$**.

On top of that sits a temporal prior: **a genuine land-cover conversion should persist for more than two years** (citing Defourny et al., 2017), so changes that flicker on and off within a single year are suppressed.

### 5.2 Logical reasoning: not every transition makes physical sense

Drawing on earlier work and China's observed conversion patterns, the authors defined a prior **transition matrix (Supplementary Table S2)** to veto or permit specific transitions. Two examples illustrate its logic:

- **Barren → Cropland**: treated as implausible to complete abruptly within a single year, and therefore restricted;
- **Cropland → Water**: often penalised by generic rule sets, but **explicitly allowed** here — China built numerous reservoirs and dams over the past few decades, submerging cropland on a large scale.

In the paper's ablation test, **removing the spatiotemporal filter dropped overall accuracy by 0.71 percentage points** (from roughly 79.31% to about 78.60%).

Now consider the other side of the coin — the cost I marked explicitly in the diagram below. **The same rules that suppress one-year noise and isolated patches also suppress real short-lived events.** In the paper's water comparison, the authors openly note that CLCD captures **less seasonal water** than the monthly Global Surface Water dataset (GSW, Pekel et al., 2016). Annual CLCD plus spatiotemporal filtering is well suited to multi-year engineering changes like reservoir impoundment; for flood inundation, seasonal lake fluctuations, or one-year fallow, an annual filtered product is structurally blind by design.

![CLCD post-processing schematic](/images/clcd/clcd-postprocess-en.png)

*Figure 3: Illustration of the 3×3×3 spatiotemporal voting rule and logical reasoning (drawn by the author after Yang & Huang, 2021, Section 3.4; colours from the official CLCD palette).*

## 6. Accuracy: why 79.31%, 54.57% and 65.46% are all correct numbers

Read only the abstract and you will remember "overall accuracy 79.31%". Read the confusion matrices in Section 4.1 and you discover that accuracy depends heavily on **which reference set you test against**.

The paper used three independent test sets:

| Reference set | Sample size and composition | Sampling and reference labelling | CLCD Overall Accuracy (OA) | Comparator products' OA |
|---|---|---|---|---|
| **Authors' visually interpreted test set** | **5,463** samples across 7 epochs (1985, 1992, 1997, 2002, 2007, 2012, 2017), ~750 per epoch | Sampling strategy similar to training; labels interpreted from Google Earth, Landsat imagery and MODIS EVI time series | **79.31%** (text reports mean 79.30% ± 1.99% across the 7 years, annual range **76.45%–82.51%**) | Exceeded MCD12Q1 and ESACCI_LC in every year tested on this set |
| **Geo-Wiki crowdsourced set** | **3,000** China samples flagged "sure" or "quite sure" | Global crowdsourced reference points, not strictly matched to each map year | **54.57%** | ESACCI_LC 50.87%, MCD12Q1 51.97%, FROM_GLC 49.23% |
| **GLCVSS (Global Land Cover Validation Sample Set)** | **2,131** samples falling inside China (5,131 third-party samples in total) | Globally random sample design (scheme aligned with FROM_GLC) | **65.46%** (Table 3 value; text states 65.64%, a minor internal typo in the paper) | GlobeLand30 63.12%, MCD12Q1 61.66%, ESACCI_LC 57.16% |

### 6.1 By class: strong on major cover types, weak on shrubs and marginal classes

On the 5,463 visually interpreted samples, **mean F1 scores** lead with Water **87.06%**, Forest **85.49%**, Snow/Ice **83.51%** and Barren **81.85%**; Grassland and Impervious both average above 72%.

On the third-party sets' per-class metrics, the picture changes sharply:

- **Shrub almost disappears.** On Geo-Wiki, producer's accuracy (PA) is 43.48% but user's accuracy (UA) collapses to **2.82%** (F1 = **5.30%**) — pixels mapped as shrub are rarely shrub at the reference sites, suggesting heavy commission from other classes. On GLCVSS, shrub PA and F1 are **0**. China simply has limited contiguous, pure 30 m shrub cover, and shrub sits between grassland, sparse woodland and semi-arid bare ground.
- **Grassland suffers strong omission on Geo-Wiki**: PA is only **15.95%** (UA 48.28%, F1 23.98%). On GLCVSS grassland improves to PA 33.83% and UA 72.70%, for an F1 of 46.17%.
- **Snow/ice shows low user's accuracy in third-party sets**: F1 is 83.51% on the visual test set, yet on Geo-Wiki UA is just **18.89%** (PA 80.95%), and on GLCVSS UA is 21.25% — pointing to substantial commission of snow/ice labels over other cover types in seasonal-snow and glacier-margin areas.

One more detail worth noting: **those two third-party comparison tables report only eight classes (Cropland through Impervious); Wetland is omitted from the per-class breakdown.** "80% accuracy" cannot be extrapolated to shrub, wetland or other small classes of interest to you.

### 6.2 Why does OA fall from 79% to 55% on a different set of points?

The paper does not offer a single-cause explanation, so here is what is verifiable versus interpretation:

- **Verifiable differences**: (1) The visually interpreted test set was labelled by the authors for specific target years using consistent high-resolution imagery and time-series rules, aligning reference labels tightly with a 30 m pixel and the map year. (2) Geo-Wiki points come from a crowdsourced campaign — reference observations do not always match the map year, and Geo-Wiki's class mix does not match China's true land-cover area proportions. (3) Reclassifying external schemes (FROM_GLC / IGBP) into CLCD's nine classes introduces definitional mismatches.
- **My interpretation**: 79.31% measures **model discrimination skill when reference labels are temporally and thematically well aligned with the pixel grid**; 54.57% better reflects **the combined mismatch a user encounters when comparing maps against independently collected reference data with differing dates, spatial footprints and definitions**. The former is more informative for macro area trends; the latter is a healthy warning against treating CLCD's class area for a county as an exact match to official yearbook land-use figures.

Finally, a matter of time coverage: **79.31% belongs to the initial release (1985, 1990–2019) validated in 2021.** For the 2020–2025 years added in v1.0.5, the Zenodo page does not publish an independent, newly sampled validation campaign of comparable scale. If your analysis leans heavily on 2023–2025 conversions, spend half an hour checking a few dozen high-resolution reference points yourself.

## 7. What changed in China: the 1985–2019 account in the paper

Yang & Huang (2021) reported national area changes for 1985–2019 using the then-current version. **All figures below are the paper's published results, not my recomputation on v1.0.5** — recomputing historical years from v1.0.5 may give slightly different numbers.

A quick warning on percentages: **`+148.71%` and `+4.34%` in the abstract are relative growth rates compared with that class's own 1985 area — not percentage-point changes in share of China's total land area.**

- **Impervious surface grew by 148.71%**: exceeding **24.5 million ha** (over 245,000 km²) by 2019, roughly 2.5 times its 1985 extent. In absolute square kilometres added, impervious expansion exceeded the second-largest contributor (net forest gain) by **46.56%**. **84.36% of new impervious area came from cropland**, reflecting urban expansion across the North China Plain and eastern coastal corridors.
- **Water increased by 18.39%**: a net gain of **2.37 million ha**, **78.40% of which occurred after 1995**. The authors link this to hydropower and reservoir construction (accelerated after the Ninth Five-Year Plan) and to lake expansion on the Tibetan Plateau — glacier melt and increased precipitation expanding inland lakes onto former barren and grassland pixels.
- **Forest increased by 4.34%**: a net gain of **10.02 million ha**. That 4.34% relative growth translates to only about one percentage point (or slightly more) of national land cover, not 4.34 percentage points of forest-cover ratio. The authors associate this with the Three-North Shelterbelt programme (from the 1980s) and the Grain for Green / cropland-to-forest conversion programme (after 2000; rendered "Gain for Green" in the paper).
- **Cropland and grassland contracted**: cropland by **−4.85%**, grassland by **−3.29%**. The body of the paper makes a notable split observation: **4.57%** of cropland was lost during 1985–2010, versus **0.03%** after 2010 following the cropland "red line" policy (this is the authors' interpretation; net change figures still mask spatial offset between occupied and newly reclaimed cropland). Grassland loss likewise slowed after 2000 (from 6.23 Mha, or −2.15%, before 2000 to 3.28 Mha, or −1.16%, over 2000–2019).
- **Shrub and barren**: shrub area declined by **2.59 million ha** (a trend also seen in ESACCI_LC). Barren land edged up 0.80% during 1985–2000, then fell 2.62% during 2000–2019, which the authors relate to grazing-ban and ecological restoration programmes in places such as the Mu Us Desert.

### How much churn hides behind net change?

Net change is just gains minus losses. The gross conversion matrices in Tables 4 and 5 reveal far more turnover:

- Across all land-cover conversions, **cropland loss accounts for 33.50%** of the total flux, followed by **grassland loss at 29.55%**.
- The two main destinations of converted cropland are **forest (35.07%)** and **impervious surface (32.03%)** — afforestation and urban sprawl happening on the same base simultaneously.
- Of China's 1985 cropland area, **11.75% had become forest by 2019** — while **11.87% of 1985 forest area had become cropland** over the same span (mostly reclamation in northeast and northwest China, with mapped examples in the Sanjiang Plain and Aksu). Net forest growth of +4.34% is therefore the small residual of two much larger opposing flows.
- **Impervious surface behaves like a one-way valve**: only **0.06%** of 1985 impervious pixels had reverted to cropland by 2019. Once hardened into urban fabric, land almost never returns to farming.

For carbon, hydrology or policy studies, **the transition matrix (who became whom) often explains process mechanisms far better than net end-of-period area**.

## 8. Downloading and file engineering: four "fake pinyin" filenames in the ZIP

### 8.1 Where to download and which files to choose

The official channel is [the Zenodo record](https://zenodo.org/records/18180184) (CC BY 4.0, open download, large individual files).

- **National single-year raster**: `CLCD_v01_2025_albert.tif` — verified sizes in v1.0.5 are about **795.9 MB** for 2025, 813.2 MB for 2022, and 880.5 MB for 1985.
  - Note that **in v1.0.5 every national `.tif` is an `_albert.tif` projected file**. The older releases also shipped unprojected geographic files like `CLCD_v01_YYYY.tif` (no `_albert` suffix); v1.0.5 does not. Older tutorials often tell readers to grab `CLCD_v01_YYYY.tif` and wonder why it is not in the file list.
- **Provincial ZIP archive**: `CLCD_v01_YYYY_albert_province.zip`, roughly 800–950 MB, containing **34 province-level `.tif` files** — 31 mainland provincial-level divisions plus `hongkong`, `macao` and `taiwan`. They are not split by prefecture or county. If your study area is within one or two provinces, download just that province ZIP (or use a small range-request script) instead of a national raster. Inside the ZIP, files are stored already internally LZW-compressed: Beijing's 2025 GeoTIFF is only **2.07 MB**.
- **COG internals (verified via HTTP range reads on the real Beijing GeoTIFF from v1.0.5)**: data type `uint8`, LZW compression, **palette-indexed photometric tag (Photometric = 3) with embedded ColorMap matching the official RGBs**, **512 × 512** tiles, overviews `[2, 4, 8, 16]` on the province raster (`[2, 4, ..., 512]` on the national raster), and **`GDAL_NODATA` = `0`**.
  - Because the colour table is embedded, QGIS/ArcGIS opens it with official colours out of the box. Because pixels outside the province polygon are already set to NoData (`0`) inside a rectangular bounding box, **counting non-zero pixels on a provincial raster directly measures that province's mapped land cover** without needing a separate province boundary mask — though using an explicit boundary vector is cleaner for precise administrative tabulation.
- **COG means windowed cloud access**: you do not have to download 796 MB to look at one county — GDAL/rasterio can stream just the relevant compressed tiles via HTTP range requests using `/vsicurl/` (see Section 9).
- **What about Google Earth Engine assets?** The authors' official distribution and maintenance channel is Zenodo. You can find CLCD collections uploaded to GEE by individual users, but those are unofficial community assets with no guarantee on naming, band layout or long-term availability. For formal research, cite and use the Zenodo originals to avoid provenance issues.

### 8.2 Projection: "albert" is not a person's name

`_albert` stands for **Albers Equal Area Conic projection**. In v1.0.5 both the official description and the GeoTIFF tags give this proj4 string:

```text
+proj=aea +lat_1=25 +lat_2=47 +lat_0=0 +lon_0=105 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs
```

Central meridian **105°E**, standard parallels **25°N and 47°N**, WGS84 ellipsoid, **metre** units.

Two projection traps:

1. **Older versions used different standard parallels.** The v1.0.0 record published on 28 August 2021 (Zenodo `5210928`) states parallels of **27°N / 45°N** in its description, whereas v1.0.1 onward and the actual v1.0.5 GeoTIFF tags use **25°N / 47°N**. Two files can both carry `_albert` in their names and still have different CRS definitions. Always inspect `src.crs` programmatically and align explicitly when combining versions.
2. **Compute area in an equal-area projection, never on raw degrees.** In EPSG:4326, a 30 m pixel's angular width is roughly `0.000269°`, and its ground area shrinks with cos(latitude) from Hainan to Heilongjiang. On CLCD's Albers grid, however, pixel area is strictly $30 \times 30 = 900\ \mathrm{m}^2$, so pixel counting gives true equal-area totals (verified against Beijing's official area in the next section). Prefer reprojecting other datasets **into CLCD's Albers grid**, rather than pulling CLCD into latitude/longitude or Web Mercator.

### 8.3 Official typos in province pinyin filenames

I read the full central directory of `CLCD_v01_2025_albert_province.zip` and listed all 34 entries, named `CLCD_v01_2025_albert_<province>.tif`. Most follow standard pinyin, but **four contain obvious spelling slips** by the dataset creators, plus several non-obvious abbreviations. If you hard-code standard pinyin, these four will fail to match:

| Province | Actual filename suffix inside the ZIP | What you probably guessed (wrong!) |
|---|---|---|
| **Guangdong** | **`guangzhou`** (named after Guangzhou city) | ~~guangdong~~ |
| **Jilin** | **`jining`** | ~~jilin~~ |
| **Liaoning** | **`niaoning`** | ~~liaoning~~ |
| **Sichuan** | **`sichuang`** | ~~sichuan~~ |

Other non-standard spellings that are easy to get wrong: Inner Mongolia is **`neimeng`** (not `neimenggu`), Shaanxi is **`shaanxi`** with a double `a` (distinguishing it from Shanxi `shanxi`), Tibet is **`xizang`**, Hong Kong and Macao are **`hongkong`** and **`macao`** (not `macau`).

Never construct file paths from a pinyin dictionary blindly. List the archive's actual contents first and match against them:

```python
import zipfile

zip_path = "CLCD_v01_2025_albert_province.zip"
with zipfile.ZipFile(zip_path) as zf:
    for name in zf.namelist():
        print(name)
```

## 9. Hands-on code: area statistics, grid alignment and transition matrices

I ran both Python snippets below with `rasterio` and `numpy` — area statistics on the real v1.0.5 Beijing provincial raster, and the transition-matrix functions on both shifted synthetic grids and real rasters. Dependencies are just `numpy` and `rasterio` (add `geopandas` if you want to read Shapefile boundaries).

### 9.1 Reading a local raster and computing class areas

How big is the full national 30 m raster? Reading the national COG header returned a grid of **135,079 × 161,378 pixels** — about 21.8 billion pixels. **One uncompressed `uint8` band in RAM takes roughly 20.3 GiB (21.8 GB)**; add a reprojected second layer and intermediate arrays and a typical 32 GB workstation can grind to a halt. Rule of thumb: **work on provincial rasters, or read national rasters in windows/blocks**.

Computing class areas on a provincial raster:

```python
import numpy as np
import rasterio

CLASSES = {
    1: "Cropland", 2: "Forest", 3: "Shrub", 4: "Grassland", 5: "Water",
    6: "Snow/Ice", 7: "Barren", 8: "Impervious", 9: "Wetland",
}

path = "CLCD_v01_2025_albert_beijing.tif"  # extracted from the provincial ZIP

with rasterio.open(path) as src:
    print("CRS proj4:", src.crs.to_proj4())
    print("dtype:", src.dtypes, "nodata:", src.nodata)
    print("shape:", src.shape, "resolution:", src.res)
    assert src.crs.is_projected, "Reproject to an equal-area CRS before pixel counting!"
    assert np.allclose(src.res, (30.0, 30.0))

    arr = src.read(1)  # province rasters fit easily in RAM; block-process national rasters
    pixel_area_m2 = abs(src.transform.a * src.transform.e)

areas_km2 = {name: int(np.count_nonzero(arr == code)) * pixel_area_m2 / 1e6
             for code, name in CLASSES.items()}  # 0 is NoData and never counted
total_km2 = sum(areas_km2.values())

for name, km2 in areas_km2.items():
    share = km2 / total_km2 * 100 if total_km2 > 0 else 0.0
    print(f"{name:<12} {km2:10.2f} km²  ({share:5.2f}%)")
print(f"Total valid land-cover area: {total_km2:.2f} km²")
```

**Measured results on the v1.0.5 Beijing provincial raster (my computation, not official statistical yearbook figures):**

| Class | Pixel count | Area (km²) | Share of valid land-cover pixels |
|---|---:|---:|---:|
| 1 Cropland | 4,569,862 | 4,112.88 | 25.07% |
| 2 Forest | 8,901,952 | 8,011.76 | 48.84% |
| 3 Shrub | 55,292 | 49.76 | 0.30% |
| 4 Grassland | 371,051 | 333.95 | 2.04% |
| 5 Water | 281,463 | 253.32 | 1.54% |
| 6 Snow/Ice | 0 | 0.00 | 0.00% |
| 7 Barren | 1,800 | 1.62 | 0.01% |
| 8 Impervious | 4,046,635 | 3,641.97 | 22.20% |
| 9 Wetland | 0 | 0.00 | 0.00% |
| **Total valid pixels** | — | **16,405.25** | **100.00%** |

Two observations from this real run: first, **Snow/Ice (6) and Wetland (9) have literally zero pixels** in Beijing 2025 (Barren is down to 1,800 pixels, or 1.62 km²), so never assume every class is non-empty when writing downstream code. Second, summing the nine classes gives **16,405.25 km²**, whereas Beijing's officially published administrative land area is about **16,410 km²** — a relative discrepancy of just **~0.03%**. That is a striking confirmation of how accurate pixel counting is on an equal-area projection. Still, the class shares above are **remote-sensing cover estimates**: 25.07% "cropland" need not equal year-end cultivated-land statistics because of seasonal fallow, orchard definitions and mixed boundary pixels. State the data source and classification basis when citing them.

If you clip with your own vector boundary (e.g., county polygons in WGS84 latitude/longitude), **always transform the geometry into the raster's CRS first** — never pass degree coordinates directly against metre-based Albers coordinates:

```python
from rasterio.mask import mask
from rasterio.warp import transform_geom

# geom_wgs84: a GeoJSON geometry dict in EPSG:4326 (lon/lat degrees)
with rasterio.open(path) as src:
    geom_target = transform_geom("EPSG:4326", src.crs, geom_wgs84)
    out_arr, out_transform = mask(
        src, [geom_target], crop=True, filled=True, nodata=0
    )
    out_crs = src.crs
```

### 9.2 Aligning two epochs and building a transition matrix (never use bilinear resampling!)

Two traps ruin most multi-year transition matrices:

1. **Assuming rasters share a grid.** Two years or two downloaded subsets can differ slightly in shape, origin (`transform`) or CRS. Comparing `a == b` directly treats a half-pixel shift as millions of square metres of fictitious change.
2. **Reprojecting with `Resampling.bilinear` or `cubic`.** Land cover is a **nominal class label (1–9), not a continuous physical variable**. Interpolating between `1` (cropland) and `8` (impervious) gives `4.5`, which rounds to `4` or `5` — conjuring grassland or water out of nowhere. For categorical rasters, use **nearest neighbour (`nearest`) only**.

The functions below align a second epoch onto a reference grid with `reproject`, then compute the full 9×9 transition matrix via `np.bincount` — far lighter on memory than a giant pandas cross-tabulation:

```python
import numpy as np
import rasterio
from rasterio.warp import reproject, Resampling

# All 37 officially published epochs: 1985 + 1990–2025 (skips 1986–1989 automatically)
YEARS = [1985] + list(range(1990, 2026))


def load_aligned(path, ref_profile):
    """Align any CLCD raster to the reference epoch's CRS, shape and transform."""
    dst = np.zeros((ref_profile["height"], ref_profile["width"]), dtype="uint8")
    with rasterio.open(path) as src:
        reproject(
            source=rasterio.band(src, 1),
            destination=dst,
            src_transform=src.transform,
            src_crs=src.crs,
            dst_transform=ref_profile["transform"],
            dst_crs=ref_profile["crs"],
            src_nodata=0,
            dst_nodata=0,
            resampling=Resampling.nearest,  # categorical data: nearest ONLY
        )
    return dst


def transition_matrix(a, b, nclass=9):
    """Rows = initial class (1..9), columns = final class (1..9), pixel counts.
    Pixels where either epoch is 0 (NoData) are excluded."""
    valid = (a >= 1) & (a <= nclass) & (b >= 1) & (b <= nclass)
    flat_idx = (a[valid].astype(np.int64) - 1) * nclass + (b[valid].astype(np.int64) - 1)
    counts = np.bincount(flat_idx, minlength=nclass * nclass)
    return counts.reshape(nclass, nclass)


if __name__ == "__main__":
    # Provincial rasters of the same province are recommended; clip national rasters first
    p0 = "CLCD_v01_2020_albert_beijing.tif"
    p1 = "CLCD_v01_2025_albert_beijing.tif"

    with rasterio.open(p0) as s0:
        ref_profile = s0.profile
        arr0 = s0.read(1)

    arr1 = load_aligned(p1, ref_profile)
    m_pix = transition_matrix(arr0, arr1)
    m_km2 = m_pix * (900.0 / 1e6)  # equal-area pixel area: 0.09 ha, converted to km²

    labels = ["Cropland", "Forest", "Shrub", "Grassland", "Water",
              "Snow/Ice", "Barren", "Impervious", "Wetland"]
    print("Cropland (2020) -> Impervious (2025):", round(m_km2[0, 7], 2), "km²")
    print("Cropland (2020) -> Forest (2025):", round(m_km2[0, 1], 2), "km²")
    unchanged_km2 = np.trace(m_pix) * 900 / 1e6
    changed_km2 = (m_pix.sum() - np.trace(m_pix)) * 900 / 1e6
    print(f"Unchanged: {unchanged_km2:.2f} km² | Gross converted: {changed_km2:.2f} km²")
```

I tested this code on a pair of rasters where the second grid was deliberately shifted by 0.3 of a pixel and trimmed by 10 rows and columns. After nearest-neighbour alignment, every output value remained a valid integer class, and the transition matrix sum exactly matched the number of jointly valid pixels (~16,405 km² in the Beijing test) — zero synthetic intermediate classes.

### 9.3 Bonus: preview a patch from the cloud without downloading 796 MB

Because v1.0.5 is a genuine COG, if you can reach Zenodo you can point GDAL's `/vsicurl/` driver at the HTTPS content URL and let it fetch only the compressed tiles covering your window. Below is a tested snippet centred on central Beijing (Albers coordinates roughly X = 872,863 m, Y = 4,334,327 m) that reads a 4,000 × 4,000 window decimated to 500 × 500 via the internal overview pyramid:

```python
import rasterio
from rasterio.windows import Window
from rasterio.warp import Resampling

# COG content endpoint for the 2025 national raster
url = "/vsicurl/https://zenodo.org/api/records/18180184/files/CLCD_v01_2025_albert.tif/content"

with rasterio.open(url) as src:
    print("National grid shape and overviews:", src.shape, src.overviews(1))
    # Verified col/row of Beijing centre in the national Albers grid ≈ (116750, 52997)
    win = Window(col_off=114750, row_off=50997, width=4000, height=4000)
    preview = src.read(1, window=win, out_shape=(500, 500), resampling=Resampling.nearest)
    print("Window shape:", preview.shape, "classes present:", sorted(set(preview.tolist())))
```

When I ran this, it returned a 500 × 500 array containing classes `{1, 2, 3, 4, 5, 7, 8}` (urban core plus surrounding cropland and forest), downloading only small internal tiles instead of the full 796 MB file. Treat this as a **downsampled preview**; for exact area or pixel-level change mapping, keep `out_shape` equal to `(win.height, win.width)` to read native 30 m resolution, or process local blocks systematically.

## 10. Quick checklist and product choice: when NOT to use CLCD

### Eight checks before you start

1. **There are 37 epochs, not 41**: `1985` plus `1990–2025`; `1986–1989` are absent. Loop over the explicit list `[1985] + list(range(1990, 2026))`.
2. **`1985` is a multi-year composite baseline**, blending pre-1990 Landsat 5 imagery (mostly 1986 onward in the north, up to 1988 in parts of the northwest) — do not treat it as a strict single-year observation.
3. **NoData is `0`**, valid classes are `1–9`. Exclude `0` from denominators so background margins around a bounding box never dilute area percentages.
4. **Use `nearest` resampling only** for categorical rasters. Reproject external data into CLCD's Albers grid and compute area there by pixel count.
5. **Pull all years from one Zenodo version** to avoid mixing older 27°/45° Albers parallels with current 25°/47° or other processing changes. In papers cite the **specific version DOI** (currently v1.0.5: `10.5281/zenodo.18180184`) **plus the 2021 ESSD paper DOI** (`10.5194/essd-13-3907-2021`).
6. **Province filenames have spelling slips**: `guangzhou` for Guangdong, `jining` for Jilin, `niaoning` for Liaoning, `sichuang` for Sichuan. List the ZIP contents first.
7. **Loading a full national band into RAM takes ~20.3 GiB uncompressed**. Use provincial tiles, block windows, or COG range reads for national analyses.
8. **"Impervious = construction land" and "CLCD area = national land-survey area" are over-interpretations.** CLCD maps physical land cover; it is neither a cadastral/zoning dataset nor an official annual land-change inventory.

### CLCD vs GlobeLand30, GLC_FCS30D, MCD12Q1 and ESA WorldCover

| Dimension | CLCD | GlobeLand30 | GLC_FCS30D | MODIS MCD12Q1 | ESA WorldCover |
|---|---|---|---|---|---|
| Spatial resolution | 30 m | 30 m | 30 m | 500 m | 10 m |
| Temporal span & frequency | **1985 + 1990–2025 annual** (37 epochs) | Discrete epochs (2000, 2010, 2020) | 1985–2022 (~5-yearly before 2000, annual from 2000) | Annual from 2001 | 2020 and 2021 only |
| Classes | 9 level-1 classes | 10 level-1 classes | **35 sub-classes** (fine land-cover system) | IGBP scheme (17 classes), etc. | 11 classes |
| Coverage | China | Global | Global | Global | Global |
| Strengths | China-specific long annual series, local training samples, free CC BY 4.0 | Authoritative Chinese national mapping product, global standardised mapping | Finest thematic hierarchy (forest types, irrigated/rainfed cropland, etc.) | Globally consistent long-running annual series | High-resolution 10 m recent basemap from Sentinel-1/2 |
| Limitations | China only; coarse classes; weak shrub/wetland; no 1986–89 | Not annual — large temporal gaps | Finer classes trade off against inter-class confusion; **special usage policy**: authors request contacting them before scientific-paper use and acknowledging/co-citing their contribution — not a simple unconditional CC licence | 500 m too coarse for city/county work, heavy mixed pixels | Only 2020 and 2021 — cannot reach the 1990s or 2010s |

Three quick selection rules:

- **Long-run national or regional dynamics in China (urban sprawl, cropland shifts, ecological projects over 30–40 years)**: start with CLCD. When you need finer subclasses (conifer vs broadleaf, paddy vs upland), use CLCD as the backbone and bring in GLC_FCS30D or single-theme products (GISA/GAIA for impervious area, JRC GSW for water, Hansen GFC for forest change), following each product's usage terms carefully.
- **Cross-country global comparisons**: do not pit China's CLCD directly against other countries' global maps without harmonising legends. Either remap comparator products onto a common level-1 legend (as the CLCD paper did when comparing MCD12Q1 and ESACCI), or use a single global product across all countries for consistency.
- **Parcel-scale, village-scale or fine urban-patch work (sub-hundred-metre detail)**: 30 m pixels are coarse, and CLCD's spatiotemporal filter intentionally blurs small or short-lived changes. Use 10 m Sentinel-2-derived products, ESA WorldCover (for 2020/2021 only), or your own high-resolution classification — and treat CLCD as the historical reference layer.

---

## References and citation formats

1. **Methods paper (essential, 2021)**:
   Yang, J., & Huang, X. (2021). The 30 m annual land cover dataset and its dynamics in China from 1990 to 2019. *Earth System Science Data*, 13, 3907–3925. [https://doi.org/10.5194/essd-13-3907-2021](https://doi.org/10.5194/essd-13-3907-2021)
2. **Dataset release (current latest v1.0.5, published January 2026, includes 2025)**:
   Yang, J., & Huang, X. (2026). *The 30 m annual land cover datasets and its dynamics in China from 1985 to 2025* (Version 1.0.5) [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.18180184](https://doi.org/10.5281/zenodo.18180184)
   - Permanent link resolving to the latest version (Concept DOI): [https://doi.org/10.5281/zenodo.4417809](https://doi.org/10.5281/zenodo.4417809)
   - Initial release cited by the 2021 paper: [https://doi.org/10.5281/zenodo.4417810](https://doi.org/10.5281/zenodo.4417810)
3. **Underlying and comparator datasets discussed in the paper** (separate products with their own citations): training labels drew on China's Land-Use/Cover Datasets (CLUD, Liu et al., 2003, 2014); terrain from SRTM; validation and comparison against MODIS MCD12Q1, ESA CCI Land Cover, FROM_GLC, GlobeLand30, Global Forest Change, JRC Global Surface Water, and the GISA / GAIA / GAUD impervious-surface products. Full bibliographic details are listed in Yang & Huang (2021).

Ready-to-copy BibTeX (adjust year and version DOI to match the exact release you downloaded):

```bibtex
@article{yang2021clcd,
  author  = {Yang, Jie and Huang, Xin},
  title   = {The 30 m annual land cover dataset and its dynamics in China from 1990 to 2019},
  journal = {Earth System Science Data},
  year    = {2021},
  volume  = {13},
  pages   = {3907--3925},
  doi     = {10.5194/essd-13-3907-2021}
}

@misc{yang2026clcd_v105,
  author    = {Yang, Jie and Huang, Xin},
  title     = {The 30 m annual land cover datasets and its dynamics in China from 1985 to 2025},
  year      = {2026},
  publisher = {Zenodo},
  version   = {1.0.5},
  doi       = {10.5281/zenodo.18180184},
  url       = {https://doi.org/10.5281/zenodo.18180184}
}
```

> **Citation pitfall**: secondary blog posts sometimes cite CLCD's dataset entry as if it were printed on pages 3907–3925 of *Earth System Science Data* volume 13 (those are the 2021 paper's pages, not the dataset record), or cite `10.5194/essd-15-4545-2023` as a supposed "2022 expansion paper". I queried the official Crossref API: **that DOI does not exist (Resource not found)**. Keep the **dataset citation (Zenodo version DOI)** and the **methods paper citation (ESSD 2021)** separate.

---

**Verification and image credits**:
- Time coverage, version history, DOIs, file sizes and ZIP member names were retrieved from the official Zenodo API and `CLCD_v01_2025_albert_province.zip` on **25 December 2026**. If a v1.0.6 or newer release appears later, defer to the new record.
- Beijing class areas, internal GeoTIFF properties (colour map, LZW, NoData=0, overview levels) and all Python snippets in this post were run locally by me on real files. My own measurements are marked as such and serve for cross-checking and demonstration; authoritative specifications remain those of the dataset authors.
- Figures 1 and 3 are original schematics drawn for this article from official metadata and the 2021 paper. Figure 2 is the official image `CLCD.jpg` bundled in the Zenodo release (credit: Jie Yang & Xin Huang, CC BY 4.0; original approval number GS(2016)1569 printed on the figure).
