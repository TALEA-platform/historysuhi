# Historical Surface Urban Heat Island

**Historical Surface Urban Heat Island** (`historysuhi`) is the Talea Project web platform for reading Bologna's surface urban heat patterns from satellite-derived data products.

Live app: <https://talea.comune.bologna.it/historysuhi/#2.v1.yc.l0>

[English](#english) | [Italiano](#italiano)

## English

### Contents

- [Overview](#overview)
- [Repository Layout](#repository-layout)
- [Data And Methods](#data-and-methods)
- [Analysis Domain](#analysis-domain)
- [Core Indicators](#core-indicators)
- [Application Views](#application-views)
- [Data Inventory](#data-inventory)
- [Data Pipeline](#data-pipeline)
- [Localization And URL State](#localization-and-url-state)
- [Limitations](#limitations)

### Overview

The application turns a 2013-2026 Landsat 8/9 archive and a 2026 MODIS day-night product into citizen-readable maps, summaries, and area comparisons. It focuses on **land surface temperature**: the temperature of roofs, roads, vegetation, paved areas, and other surfaces observed from above.

The purpose is to move beyond a single thermal snapshot. The platform shows where Bologna is hot in absolute terms, where heat is persistent across years, where 2026 diverges from local historical behavior, and which physical drivers help explain the pattern.

The public interface is organized as a five-step narrative. Each step combines a map with focused controls, inspection tools, and supporting summaries so the same dataset can be read at pixel, district, and statistical-area scale.

### Repository Layout

| Path | Purpose |
| --- | --- |
| `webapp/` | React and Vite web application. |
| `webapp/src/components/views/` | The five narrative application views. |
| `webapp/src/components/map/` | MapLibre maps, raster map cards, legends, tooltips, and inspection UI. |
| `webapp/src/components/panels/` | Tables, scatter plots, detail cards, and area search. |
| `webapp/src/data/` | Layer metadata, view copy, and statistical-area metrics. |
| `webapp/src/i18n/` | Italian and English localization helpers and copy overrides. |
| `webapp/src/store/appStore.js` | Shared Zustand state for language, view, layer, year, thresholds, comparison, aggregation, and map controls. |
| `webapp/data/` | Static geospatial and tabular assets served by the app. |
| `webapp/scripts/` | Build and data-preparation helper scripts. |
| `webapp/docs/` | Talea logo assets imported by the app. |
| `code/00_data_pipeline.ipynb` | Data pipeline: writes the Earth Engine export script of a city and builds the files of `webapp/data/` from the exports. |
| `code/requirements.txt` | Python packages of the notebook, with the tested versions. |
| `LICENSE` | Project license file. |

### Data And Methods

Satellite composites are computed in Google Earth Engine and exported; the notebook `code/00_data_pipeline.ipynb` derives every indicator from them and writes the files of `webapp/data/`, which the React/Vite frontend serves as static assets. The webapp does not recompute the geospatial pipeline; it renders the exported rasters and vectors, with lightweight browser-side display transforms where needed.

The Landsat-derived thermal layers use 30 m summer composites for 2013-2026. These support annual LST maps, climatology, anomaly, z-score, hotspot, persistence, and the temperature component of the synthetic indices. The 2026 NDVI and albedo layers are derived from Sentinel-2 at 10 m; UHEI, HVI and HRI remain at 30 m because they include Landsat temperature: albedo is area-averaged from 10 m onto the thermal grid and NDVI is resampled bilinearly. The MODIS-derived layer uses a 1 km 2026 day-night product to describe the surface thermal range between daytime and nighttime observations.

The seasonal window is June 1 to August 31. Unusable observations are masked: Landsat pixels flagged as dilated cloud, cirrus, cloud, cloud shadow or snow in `QA_PIXEL`, and Sentinel-2 pixels with a Cloud Score+ value below 0.6.

### Analysis Domain

City-relative statistics use only the pixels whose centre lies inside the municipal boundary of Bologna. This is the rule of the clip of the published rasters, so every pixel that enters a statistic is a pixel shown on the map.

- **Water included:** the 90th-percentile threshold of the structural hotspots, the mean and standard deviation of the spatial z-score, and the yearly hotspot shares in `csv_info/temporal_hotspot_summary.csv`. Water really lowers surface temperature, so it stays part of the city.
- **Water excluded:** the minimum and maximum of the normalization of LST, NDVI and albedo for UHEI, HVI and HRI (see View 3).
- Temporal anomalies compare each pixel with its own 2013-2026 history and do not depend on the domain.

The indicators are therefore relative to the municipality: they show where it is hotter within Bologna, not the heat island against the surrounding countryside, and their values are not comparable in absolute terms with other cities.

### Core Indicators

| Indicator | What it describes | Resolution / scope | Main source |
| --- | --- | --- | --- |
| LST | Median summer land surface temperature. | Landsat 30 m, 2013-2026. | `data/gee_lst/Bologna_LST_{year}_summer_median_30m.tif` |
| Spatial z-score | Within-year deviation from the mean of the municipality. | Landsat 30 m, each year. | Computed from yearly LST rasters. |
| Climatology | Mean summer LST across 2013-2026. | Landsat 30 m. | `data/webapp_rasters/climatology_mean_2013_2026_30m.tif` |
| 2026 anomaly | 2026 LST compared with each pixel's own baseline. | Landsat 30 m. | `data/webapp_rasters/anomaly_2026_summer_30m.tif` |
| Temporal persistence | Count of summers where a pixel is anomalous against its own history. | Landsat 30 m, count 0-14 (observed maximum 6). | `data/webapp_rasters/hotspot_temporal_persistence_2013_2026.tif` |
| Structural persistence | Count of summers where a pixel is in the citywide top 10% LST. | Landsat 30 m, count 0-14. | `data/webapp_rasters/hotspot_structural_persistence_2013_2026.tif` |
| UHEI / HVI / HRI | Synthetic indices linking heat, vegetation, and albedo. Water pixels have no value. | 30 m, 2026. | `data/webapp_rasters/UHEI_2026_summer_30m.tif`, `HVI`, `HRI` |
| NDVI | Vegetation presence and density: ratio of the summer median reflectances B8 and B4. | Sentinel-2 10 m, 2026; resampled to 30 m for the indices. | `data/webapp_rasters/NDVI_2026_summer_10m.tif` |
| Albedo | Broadband surface albedo (Bonafoni & Sekertekin 2020), summer mean of the per-scene albedo. Only the SWIR bands B11 and B12, native at 20 m, are interpolated to 10 m. | Sentinel-2 10 m, 2026; area-averaged to 30 m for the indices. | `data/webapp_rasters/Albedo_2026_summer_10m.tif` |
| Day-night delta | Surface temperature range between day and night. | MODIS 1 km, 2026. | `data/webapp_rasters/DeltaLST_2026_summer_1km.tif` |
| Zonal metrics | Mean values by district or statistical area. | 6 districts, 90 statistical areas. | `data/webapp_vectors/districts_enriched_2026.geojson`, `src/data/statisticalAreas.js` |

### Application Views

| View | Question answered | Main content |
| --- | --- | --- |
| 1. Dove fa caldo | Where is the surface hottest in the selected year? | Annual LST, spatial z-score, year slider, compare modal, temporal-hotspot overlay. |
| 2. Cosa è normale, cosa è cambiato | What is habitual, persistent, or anomalous in the 2013-2026 record? | Climatology, 2026 anomaly, temporal and structural persistence, chronic/anomalous categories. |
| 3. Perché fa caldo qui | Which physical conditions help explain heat concentration? | UHEI, HVI, HRI, NDVI, and Albedo on the 2026 baseline. |
| 4. Giorno e notte | Where does the surface cool more or less between day and night? | MODIS day-night delta map and scatter relationships with albedo or NDVI. |
| 5. Zoom sui quartieri | How do districts and statistical areas compare? | District/statistical-area aggregation, sortable table, search, map inspection, detail card. |

#### View 1: Where It Gets Hot

This view reads the annual surface temperature archive. Its logic is: first show the absolute temperature of the selected summer, then offer a standardized view of internal urban differences, then optionally highlight places that were anomalous against their own history.

**Annual LST layer**

- Calculates the selected year's summer median land surface temperature at each pixel.
- Formula:  
  $$L(x,y,t)$$
- High values identify surfaces that were hottest in absolute terms in year `t`. The compare modal keeps the same LST scale across two years so the visual comparison remains consistent.

**Spatial z-score layer**

- Calculates how far each pixel is above or below Bologna's average in the same year.
- Formula:  
  $$z_s(x,y,t) = \frac{L(x,y,t) - \mu_C(t)}{\sigma_C(t)}$$
- $\mu_C(t)$ and $\sigma_C(t)$ are the mean and standard deviation of the year's LST over the pixels of the municipality, water included.
- `0` means close to the citywide mean for that year, positive values are warmer than the city average, and negative values are cooler. This is not a temperature in degrees.

**Temporal anomaly overlay**

- Calculates whether a pixel is unusually hot compared with its own 2013-2026 behavior.
- Formula:  
  $$z_t(x,y,t) = \frac{L(x,y,t) - \mu_P(x,y)}{\sigma_P(x,y)}$$
  $$H_t(x,y,t) = \mathbb{1}\left[z_t(x,y,t) > 1.0\right]$$
- The overlay does not simply mark the hottest surfaces. It marks places where the selected year is high relative to that same pixel's normal behavior.

Main data: `data/gee_lst/Bologna_LST_{year}_summer_median_30m.tif`, `data/hotspots/hotspot_temporal_{year}_zgt1p0.tif`, and `data/csv_info/LST_yearly_input_summary_median_30m.csv`.

#### View 2: What Is Normal, What Changed

This view shifts from single-year reading to the full 2013-2026 history. The sequence is baseline first, 2026 departure second, recurrence third, and combined interpretation last.

**Climatology**

- Calculates the long-term summer mean LST of each pixel.
- Formula:  
  $$\mu_P(x,y) = \frac{1}{N(x,y)} \sum_{t \in T(x,y)} L(x,y,t)$$
- $T(x,y)$ are the summers 2013-2026 with a valid observation of the pixel and $N(x,y)$ their number; pixels with fewer than 3 valid summers have no climatology. $\sigma_P(x,y)$ is the standard deviation over the same summers.
- A hot value means a surface is habitually hot, not necessarily anomalous.

**2026 anomaly**

- Calculates the 2026 departure from the same pixel's climatology.
- Formula:  
  $$A_{2026}(x,y) = L(x,y,2026) - \mu_P(x,y)$$
- Positive values mean 2026 was warmer than that pixel's normal behavior; negative values mean it was cooler.

**Structural persistence**

- Counts how many years a pixel was in the hottest 10% of Bologna for that year.
- Formula:  
  $$H_s(x,y,t) = \mathbb{1}\left[L(x,y,t) > P_{90}(L(\cdot,\cdot,t))\right]$$
- $P_{90}$ is the 90th percentile of the year's LST over the pixels of the municipality, water included, so every year flags 10% of the city.
  $$P_s(x,y) = \sum_{t=2013}^{2026} H_s(x,y,t)$$
- High values identify chronic heat locations that repeatedly rank among the city's hottest surfaces.

**Temporal persistence**

- Counts how many years a pixel was unusually hot compared with its own history.
- Formula:  
  $$H_t(x,y,t) = \mathbb{1}\left[z_t(x,y,t) > 1.0\right]$$
  $$P_t(x,y) = \sum_{t=2013}^{2026} H_t(x,y,t)$$
- A place can be structurally hot but not temporally anomalous if it is hot in a stable, recurring way.

Main data: `data/webapp_rasters/climatology_mean_2013_2026_30m.tif`, `data/webapp_rasters/anomaly_2026_summer_30m.tif`, persistence rasters, hotspot combination rasters, and supporting CSV summaries in `data/csv_info/`.

#### View 3: Why It Gets Hot Here

This view explains the 2026 physical context behind heat accumulation. All layers use the same summer 2026 baseline, so surface temperature, vegetation, and reflectance can be compared without mixing years.

The standalone NDVI and albedo maps keep the native 10 m grid. UHEI, HVI and HRI stay on the 30 m Landsat thermal grid: before the indices are calculated, the 10 m albedo cells are aggregated with an area mean and NDVI is resampled bilinearly. This avoids presenting the temperature component as if it had 10 m information.

**Normalization**

- Rescales each input layer to a common 0-1 range before combining them. $\Omega$ is the set of pixels of the municipality, water excluded.
- Formula:  
  $$X_{\mathrm{norm}}(x,y) = \frac{X(x,y) - \min_{\Omega} X}{\max_{\Omega} X - \min_{\Omega} X}$$
- Normalization makes LST, NDVI, and Albedo comparable as index inputs. It does not turn them into physical units.
- **Water excluded:** 30 m pixels at least half covered by water (ESA WorldCover v200, class 80) are removed before normalization, so they neither set the min/max nor receive a UHEI, HVI or HRI value; district averages of these indices count land only. Water has no vegetation and low reflectance and would otherwise look highly exposed although it is not a hot spot; its cooling effect remains visible in the LST of the shores. The mask is published as `webapp_rasters/water_mask_2026_30m.tif` (1 = water) and labelled on the View 3 maps.

**UHEI: combined exposure**

- Combines high surface temperature, low vegetation, and low reflectance.
- Formula:  
  $$\mathrm{UHEI}(x,y) = L_{\mathrm{norm}}(x,y) + \left(1 - \mathrm{NDVI}_{\mathrm{norm}}(x,y)\right) + \left(1 - \alpha_{\mathrm{norm}}(x,y)\right)$$
- Higher values mark places where the three physical conditions reinforce one another. UHEI is an index, not a temperature.

**HVI and HRI**

- Formula:  
  $$\mathrm{HVI}(x,y) = L_{\mathrm{norm}}(x,y) - \mathrm{NDVI}_{\mathrm{norm}}(x,y)$$
  $$\mathrm{HRI}(x,y) = L_{\mathrm{norm}}(x,y) - \alpha_{\mathrm{norm}}(x,y)$$
- HVI highlights where high heat and low vegetation coincide; HRI highlights where high heat and low reflectance coincide.
- NDVI and Albedo remain available as standalone layers because the composite indices should be interpreted through their components.

Main data: `data/webapp_rasters/UHEI_2026_summer_30m.tif`, `HVI_2026_summer_30m.tif`, `HRI_2026_summer_30m.tif`, `NDVI_2026_summer_10m.tif`, `NDVI_2026_summer_30m.tif`, `Albedo_2026_summer_10m.tif`, `Albedo_2026_summer_30m.tif`, `water_mask_2026_30m.tif`, and `data/csv_info/composite_indices_2026_summary.csv`.

#### View 4: Day And Night

This view uses the coarser MODIS 1 km product to describe the 2026 day-night surface temperature range. It is designed for area-wide interpretation, not street- or building-scale inspection.

**Day-night map**

- Calculates the difference between daytime and nighttime MODIS LST for each 1 km cell.
- Formula:  
  $$\Delta L(x,y) = L_{\mathrm{day}}(x,y) - L_{\mathrm{night}}(x,y)$$
- $L_{\mathrm{day}}$ and $L_{\mathrm{night}}$ are the means of the MODIS MOD11A2 8-day composites starting between June 1 and August 31, 2026.
- High values indicate a stronger day-night swing. Low values can indicate surfaces that retain heat, but they can also indicate areas that heat less during the day and therefore have less heat to lose at night.

**Scatter relationships**

- Compare day-night delta with either albedo or NDVI at the same 1 km cells; the 30 m albedo and the 10 m NDVI are averaged over each cell.
- Formula:  
  $$r = \frac{\sum_i (X_i - \bar{X})(\Delta L_i - \overline{\Delta L})}{\sqrt{\sum_i (X_i - \bar{X})^2}\sqrt{\sum_i (\Delta L_i - \overline{\Delta L})^2}}$$
- The app computes relationship summaries and links each chart point to its geographic map cell.

Main data: `data/webapp_rasters/DeltaLST_2026_summer_1km.tif`, `data/csv_info/albedo_deltalst_2026_1km_pairs.csv`, `data/csv_info/albedo_ndvi_delta_2026_1km_pairs.csv`, and `data/csv_info/albedo_deltalst_2026_1km_stats.csv`.

#### View 5: Zoom Into Districts

This view aggregates 2026 indicators to two planning scales: six administrative districts and ninety statistical areas. It converts pixel-level rasters into comparable area summaries.

**Zonal mean metrics**

- Calculate the average value of a selected metric inside a district or statistical area.
- Formula:  
  $$\bar{M}_Z = \frac{1}{|Z|} \sum_{(x,y) \in Z} M(x,y)$$
- The value is a polygon-level summary, so it smooths pixel-level variability. It is useful for comparison between areas, not for locating individual hot surfaces inside the polygon.

**Critical-area share**

- Calculates the percentage of the polygon where the selected hotspot mask is active.
- Formula:  
  $$\mathrm{HP}_Z = \frac{\left|\{(x,y) \in Z : H(x,y) = 1\}\right|}{|Z|} \times 100\%$$
- High values mean the critical condition is spatially widespread in the area; low values can still hide localized hotspots.

Main data: `data/webapp_vectors/districts_enriched_2026.geojson`, `src/data/statisticalAreas.js`, and `data/webapp_vectors/bologna_boundary_outline.geojson`.

### Data Inventory

The data directory is part of the delivered application because the app is served as a static site.

| Path | Contents |
| --- | --- |
| `webapp/data/gee_lst/` | Annual Landsat LST GeoTIFFs for 2013-2026, including median, mean, and valid-observation-count rasters. |
| `webapp/data/webapp_rasters/` | Public map layers, including LST 2026, NDVI, Albedo, UHEI, HVI, HRI, climatology, anomaly, persistence, day-night delta, and the water mask. |
| `webapp/data/hotspots/` | Annual structural and temporal hotspot masks plus persistence and chronic/anomalous combinations. |
| `webapp/data/webapp_vectors/` | Bologna boundary and enriched district polygons. |
| `webapp/data/csv_info/` | Yearly statistics, hotspot summaries, composite-index summaries, and scatter-pair CSV files. |
| `webapp/data/csv_data_download/` | Landsat scene list (date, satellite, share of valid pixels) and the monthly availability of the 2026 inputs. |
| `webapp/data/bologna_shadow_means/` | GeoJSON/TopoJSON support data for shadow summaries. |

Two source files also act as data registries for the frontend: `webapp/src/data/layers.js` defines layer metadata and raster URLs, while `webapp/src/data/statisticalAreas.js` stores the 90 statistical-area metrics used in View 5.

### Data Pipeline

`code/00_data_pipeline.ipynb` builds every file of `webapp/data/` except the shadow data in `bologna_shadow_means/`. The same notebook produces the data of the Marseille, Riga and Cluj-Napoca apps: each city is a preset with its projected CRS (UTM zone) and its download rectangle.

1. **Earth Engine export script.** The notebook writes a GEE JavaScript file for the city: three Landsat LST stacks 2013-2026 (median, mean, valid observations), Sentinel-2 NDVI and albedo, the MODIS day-night difference, the ESA WorldCover water mask, the Landsat scene list and a data-availability table. All rasters share the 30 m grid of the download rectangle, with the 10 m albedo and water grids aligned to it. Paste the script into the Earth Engine Code Editor, run it, start the 9 export tasks and download the Google Drive folder.
2. **Input check.** CRS, grid, nodata and empty bands of every export; Landsat scenes per summer and MODIS composites.
3. **Vectors.** Municipal boundary (analysis domain and clip) and statistical areas; the notebook checks that the export grid covers the whole municipality.
4. **Processing.** Yearly LST, climatology, anomalies and temporal z-scores, hotspots and persistence, spatial z-score, normalization and UHEI/HVI/HRI, hotspot types, 1 km albedo/NDVI/day-night pairs, statistical-area metrics.
5. **Verification.** Structural hotspots are 10% of the city every summer, each persistence equals the sum of its yearly masks, index ranges, no index value on water, every area with a value.
6. **Package.** Rasters clipped to the boundary and tables in `code/data/<city>/outputs/webapp_data/`, with the layout of `webapp/data/`.

Requirements: Python 3.12 with the packages of `code/requirements.txt` (`pip install -r code/requirements.txt`), then open the notebook in Jupyter from the `code/` folder. The export step needs a Google Earth Engine account and a few hundred MB of Google Drive space. The data of the notebook (`code/data/`) are not versioned.

After copying the package into `webapp/data/`, rebuild the files the frontend derives from it: `npm run build:metrics` (area metrics in `src/data/statisticalAreas.js` and `src/data/districts.js`) and `python scripts/build_yearly_stats.py` (yearly city statistics in `src/data/yearlyStats.js`). The legend ranges of Bologna are set in `src/data/layers.js`.

**Another city.** Add a preset with the UTM EPSG code of the city and a longitude/latitude rectangle around the municipality (the helpers `utm_epsg()` and `bbox_around()` in the notebook suggest both), put the boundary and the statistical areas in `code/data/<city>/vector/`, and run the notebook from the top. A web app for the new city can start from one of the city repositories (for example `historysuhi_riga`), which read the same `webapp/data/` layout and compute their legend ranges from the data (`npm run build:legends`).

### Localization And URL State

- Default language is Italian.
- Runtime language state is stored in `localStorage` under `talea:language`.
- English copy is defined as overrides over Italian base data in `webapp/src/i18n/localizedData.js`.
- `useUrlSync` mirrors the active view, layer, year, thresholds, map position, palette, values, comparison, and selected area into the URL.
- `webapp/src/lib/appPaths.js` encodes the share state into a compact hash and preserves legacy hash decoding.

### Limitations

The platform describes the **observed surface**, not air temperature, perceived comfort, or social exposure. LST can be several degrees higher than air temperature, especially over dark or low-albedo surfaces.

Satellite observation gaps are kept as no-data cells rather than interpolated. The standalone Sentinel-2 albedo layer has 10 m cells; Landsat thermal layers and every index that includes LST remain at 30 m, while the MODIS day-night layer is 1 km and should be used only for broader spatial interpretation. NDVI, albedo, UHEI, HVI, HRI, and day-night delta are fixed to the 2026 summer baseline.

The hotspot thresholds are analytical conventions: top 10% for structural heat and temporal z-score `> 1.0` for temporal anomaly. The spatial z-score, the structural hotspots and UHEI, HVI and HRI are relative to the municipality (see Analysis Domain) and are not comparable in absolute terms with other cities. The app does not include population density, vulnerability indices, building age, health outcomes, or social overlays, so policy interpretation should combine these maps with local demographic and environmental datasets.

Orthophoto basemaps use the closest available Bologna orthophoto year among 2017, 2018, and 2020-2025. Buildings, roofs, and vegetation can therefore reflect a nearby year rather than the exact summer being analysed.

## Italiano

### Indice

- [Panoramica](#panoramica)
- [Struttura Del Repository](#struttura-del-repository)
- [Dati E Metodi](#dati-e-metodi)
- [Dominio Di Calcolo](#dominio-di-calcolo)
- [Indicatori Principali](#indicatori-principali)
- [Viste Applicative](#viste-applicative)
- [Inventario Dei Dati](#inventario-dei-dati)
- [Pipeline Dati](#pipeline-dati)
- [Localizzazione E Stato URL](#localizzazione-e-stato-url)
- [Limiti](#limiti)

### Panoramica

L'applicazione trasforma un archivio Landsat 8/9 2013-2026 e un prodotto MODIS giorno-notte 2026 in mappe, sintesi e confronti territoriali leggibili da cittadini e tecnici. Il focus è la **temperatura di superficie**: la temperatura di tetti, strade, vegetazione, piazzali e altre superfici osservate dall'alto.

L'obiettivo è superare la lettura di una singola immagine termica. La piattaforma mostra dove Bologna è calda in termini assoluti, dove il caldo è persistente negli anni, dove il 2026 si discosta dal comportamento storico locale e quali fattori fisici aiutano a spiegare il pattern osservato.

L'interfaccia pubblica è organizzata come una narrazione in cinque passaggi. Ogni passaggio combina una mappa con controlli mirati, strumenti di ispezione e sintesi di supporto, così che lo stesso dataset possa essere letto a scala di pixel, quartiere e area statistica.

### Struttura Del Repository

| Percorso | Scopo |
| --- | --- |
| `webapp/` | Applicazione React e Vite. |
| `webapp/src/components/views/` | Le cinque viste narrative dell'applicazione. |
| `webapp/src/components/map/` | Mappe MapLibre, schede raster, legende, tooltip e UI di ispezione. |
| `webapp/src/components/panels/` | Tabelle, scatter plot, schede dettaglio e ricerca area. |
| `webapp/src/data/` | Metadati layer, testi delle viste e metriche delle aree statistiche. |
| `webapp/src/i18n/` | Helper di localizzazione e testi in italiano e inglese. |
| `webapp/src/store/appStore.js` | Stato Zustand condiviso per lingua, vista, layer, anno, soglie, confronto, aggregazione e controlli mappa. |
| `webapp/data/` | Asset geospaziali e tabellari statici serviti dall'app. |
| `webapp/scripts/` | Script di supporto per build e preparazione dati. |
| `webapp/docs/` | Asset del logo Talea importati dall'app. |
| `code/00_data_pipeline.ipynb` | Pipeline dati: scrive lo script di esportazione Earth Engine di una città e costruisce dai file esportati i file di `webapp/data/`. |
| `code/requirements.txt` | Pacchetti Python del notebook, con le versioni provate. |
| `LICENSE` | File di licenza del progetto. |

### Dati E Metodi

I compositi satellitari sono calcolati in Google Earth Engine ed esportati; il notebook `code/00_data_pipeline.ipynb` ne ricava tutti gli indicatori e scrive i file di `webapp/data/`, che il frontend React/Vite serve come asset statici. La webapp non ricalcola la pipeline geospaziale: visualizza raster e vettori esportati, con trasformazioni leggere nel browser quando servono alla visualizzazione.

I layer termici derivati da Landsat usano compositi estivi a 30 m per il periodo 2013-2026. Questi alimentano mappe annuali di LST, climatologia, anomalie, z-score, hotspot, persistenza e la componente termica degli indici sintetici. I layer NDVI e albedo 2026 derivano da Sentinel-2 a 10 m; UHEI, HVI e HRI restano a 30 m perché includono la temperatura Landsat: l'albedo è mediato per area dalla griglia a 10 m a quella termica e l'NDVI è ricampionato in modo bilineare. Il layer derivato da MODIS usa un prodotto giorno-notte 2026 a 1 km per descrivere l'escursione termica superficiale tra osservazioni diurne e notturne.

La finestra stagionale va dal 1 giugno al 31 agosto. Le osservazioni non utilizzabili sono mascherate: pixel Landsat segnalati in `QA_PIXEL` come nube dilatata, cirro, nube, ombra di nube o neve, e pixel Sentinel-2 con Cloud Score+ inferiore a 0,6.

### Dominio Di Calcolo

Le statistiche relative alla città usano solo i pixel con il centro dentro il confine comunale di Bologna. È la regola del ritaglio dei raster pubblicati, quindi ogni pixel che entra in una statistica è un pixel mostrato sulla mappa.

- **Acqua inclusa:** la soglia del 90° percentile degli hotspot strutturali, media e deviazione standard dello z-score spaziale e le quote annue di hotspot in `csv_info/temporal_hotspot_summary.csv`. L'acqua abbassa davvero la temperatura di superficie, quindi resta parte della città.
- **Acqua esclusa:** minimo e massimo della normalizzazione di LST, NDVI e albedo per UHEI, HVI e HRI (vedi Vista 3).
- Le anomalie temporali confrontano ogni pixel con la propria storia 2013-2026 e non dipendono dal dominio.

Gli indicatori sono quindi relativi al comune: mostrano dove fa più caldo dentro Bologna, non l'isola di calore rispetto alla campagna circostante, e i loro valori non sono confrontabili in assoluto con quelli di altre città.

### Indicatori Principali

| Indicatore | Cosa descrive | Risoluzione / ambito | Sorgente principale |
| --- | --- | --- | --- |
| LST | Temperatura mediana estiva di superficie. | Landsat 30 m, 2013-2026. | `data/gee_lst/Bologna_LST_{year}_summer_median_30m.tif` |
| Z-score spaziale | Scostamento dalla media del comune nello stesso anno. | Landsat 30 m, ogni anno. | Calcolato dai raster LST annuali. |
| Climatologia | Media estiva LST 2013-2026. | Landsat 30 m. | `data/webapp_rasters/climatology_mean_2013_2026_30m.tif` |
| Anomalia 2026 | LST 2026 confrontata con il riferimento storico dello stesso pixel. | Landsat 30 m. | `data/webapp_rasters/anomaly_2026_summer_30m.tif` |
| Persistenza temporale | Numero di estati in cui un pixel è anomalo rispetto alla propria storia. | Landsat 30 m, conteggio 0-14 (massimo osservato 6). | `data/webapp_rasters/hotspot_temporal_persistence_2013_2026.tif` |
| Persistenza strutturale | Numero di estati in cui un pixel è nel top 10% LST della città. | Landsat 30 m, conteggio 0-14. | `data/webapp_rasters/hotspot_structural_persistence_2013_2026.tif` |
| UHEI / HVI / HRI | Indici sintetici che collegano caldo, vegetazione e albedo. I pixel d'acqua non hanno valore. | 30 m, 2026. | `data/webapp_rasters/UHEI_2026_summer_30m.tif`, `HVI`, `HRI` |
| NDVI | Presenza e densità della vegetazione: rapporto tra le mediane estive delle riflettanze B8 e B4. | Sentinel-2 10 m, 2026; ricampionato a 30 m per gli indici. | `data/webapp_rasters/NDVI_2026_summer_10m.tif` |
| Albedo | Albedo di superficie a banda larga (Bonafoni e Sekertekin 2020), media estiva dell'albedo delle singole scene. Sono interpolate a 10 m soltanto le bande SWIR B11 e B12, native a 20 m. | Sentinel-2 10 m, 2026; mediato per area a 30 m per gli indici. | `data/webapp_rasters/Albedo_2026_summer_10m.tif` |
| Delta giorno-notte | Escursione della temperatura di superficie tra giorno e notte. | MODIS 1 km, 2026. | `data/webapp_rasters/DeltaLST_2026_summer_1km.tif` |
| Metriche zonali | Valori medi per quartiere o area statistica. | 6 quartieri, 90 aree statistiche. | `data/webapp_vectors/districts_enriched_2026.geojson`, `src/data/statisticalAreas.js` |

### Viste Applicative

| Vista | Domanda | Contenuto principale |
| --- | --- | --- |
| 1. Dove fa caldo | Dove la superficie è più calda nell'anno selezionato? | LST annuale, z-score spaziale, slider anno, confronto LST, overlay hotspot temporale. |
| 2. Cosa è normale, cosa è cambiato | Cosa è abituale, persistente o anomalo nel periodo 2013-2026? | Climatologia, anomalia 2026, persistenza temporale e strutturale, classi cronico/anomalo. |
| 3. Perché fa caldo qui | Quali condizioni fisiche aiutano a spiegare la concentrazione del caldo? | UHEI, HVI, HRI, NDVI e Albedo sulla base 2026. |
| 4. Giorno e notte | Dove la superficie si raffredda di più o di meno tra giorno e notte? | Mappa MODIS del delta giorno-notte e relazioni scatter con albedo o NDVI. |
| 5. Zoom sui quartieri | Come si confrontano quartieri e aree statistiche? | Aggregazione per quartieri/aree statistiche, tabella ordinabile, ricerca, ispezione mappa, scheda dettaglio. |

#### Vista 1: Dove Fa Caldo

Questa vista legge l'archivio annuale della temperatura di superficie. La sua logica è: prima mostrare la temperatura assoluta dell'estate selezionata, poi offrire una vista standardizzata delle differenze interne alla città, poi evidenziare opzionalmente i luoghi anomali rispetto alla propria storia.

**Layer LST annuale**

- Calcola la temperatura mediana estiva di superficie dell'anno selezionato per ogni pixel.
- Formula:  
  $$L(x,y,t)$$
- Valori alti identificano le superfici più calde in termini assoluti nell'anno `t`. Il modale di confronto mantiene la stessa scala LST tra due anni, così il confronto visivo resta coerente.

**Layer z-score spaziale**

- Calcola quanto ogni pixel è sopra o sotto la media di Bologna nello stesso anno.
- Formula:  
  $$z_s(x,y,t) = \frac{L(x,y,t) - \mu_C(t)}{\sigma_C(t)}$$
- $\mu_C(t)$ e $\sigma_C(t)$ sono media e deviazione standard della LST dell'anno sui pixel del comune, acqua inclusa.
- `0` indica valori vicini alla media urbana dell'anno, valori positivi indicano superfici più calde della media urbana, valori negativi superfici più fresche. Non è una temperatura in gradi.

**Overlay di anomalia temporale**

- Calcola se un pixel è insolitamente caldo rispetto al proprio comportamento nel periodo 2013-2026.
- Formula:  
  $$z_t(x,y,t) = \frac{L(x,y,t) - \mu_P(x,y)}{\sigma_P(x,y)}$$
  $$H_t(x,y,t) = \mathbb{1}\left[z_t(x,y,t) > 1.0\right]$$
- L'overlay non segnala semplicemente le superfici più calde. Segnala i luoghi in cui l'anno selezionato è alto rispetto al comportamento normale dello stesso pixel.

Dati principali: `data/gee_lst/Bologna_LST_{year}_summer_median_30m.tif`, `data/hotspots/hotspot_temporal_{year}_zgt1p0.tif` e `data/csv_info/LST_yearly_input_summary_median_30m.csv`.

#### Vista 2: Cosa È Normale, Cosa È Cambiato

Questa vista passa dalla lettura di un singolo anno alla storia completa 2013-2026. La sequenza è: prima il riferimento di base, poi lo scostamento del 2026, poi la ricorrenza, infine la combinazione interpretativa.

**Climatologia**

- Calcola la media estiva LST di lungo periodo per ciascun pixel.
- Formula:  
  $$\mu_P(x,y) = \frac{1}{N(x,y)} \sum_{t \in T(x,y)} L(x,y,t)$$
- $T(x,y)$ sono le estati 2013-2026 con un'osservazione valida del pixel e $N(x,y)$ il loro numero; i pixel con meno di 3 estati valide non hanno climatologia. $\sigma_P(x,y)$ è la deviazione standard sulle stesse estati.
- Un valore caldo indica una superficie abitualmente calda, non necessariamente anomala.

**Anomalia 2026**

- Calcola lo scostamento del 2026 dalla climatologia dello stesso pixel.
- Formula:  
  $$A_{2026}(x,y) = L(x,y,2026) - \mu_P(x,y)$$
- Valori positivi indicano un 2026 più caldo del comportamento normale di quel pixel; valori negativi indicano un 2026 più fresco.

**Persistenza strutturale**

- Conta in quanti anni un pixel è rientrato nel 10% più caldo di Bologna per quell'anno.
- Formula:  
  $$H_s(x,y,t) = \mathbb{1}\left[L(x,y,t) > P_{90}(L(\cdot,\cdot,t))\right]$$
  $$P_s(x,y) = \sum_{t=2013}^{2026} H_s(x,y,t)$$
- $P_{90}$ è il 90° percentile della LST dell'anno sui pixel del comune, acqua inclusa, quindi ogni anno segnala il 10% della città.
- Valori alti identificano luoghi di caldo cronico, cioè superfici che ricorrono spesso tra le più calde della città.

**Persistenza temporale**

- Conta in quanti anni un pixel è stato insolitamente caldo rispetto alla propria storia.
- Formula:  
  $$H_t(x,y,t) = \mathbb{1}\left[z_t(x,y,t) > 1.0\right]$$
  $$P_t(x,y) = \sum_{t=2013}^{2026} H_t(x,y,t)$$
- Un luogo può essere strutturalmente caldo ma non temporalmente anomalo se è caldo in modo stabile e ricorrente.

Dati principali: `data/webapp_rasters/climatology_mean_2013_2026_30m.tif`, `data/webapp_rasters/anomaly_2026_summer_30m.tif`, raster di persistenza, raster di combinazione hotspot e sintesi CSV in `data/csv_info/`.

#### Vista 3: Perché Fa Caldo Qui

Questa vista spiega il contesto fisico 2026 che aiuta a interpretare l'accumulo di calore. Tutti i layer usano la stessa base estiva 2026, quindi temperatura di superficie, vegetazione e riflettenza possono essere confrontate senza mescolare anni diversi.

Le mappe autonome di NDVI e albedo mantengono la griglia nativa a 10 m. UHEI, HVI e HRI restano sulla griglia termica Landsat a 30 m: prima di calcolare gli indici, le celle dell'albedo a 10 m vengono aggregate con una media areale e l'NDVI è ricampionato in modo bilineare. In questo modo la componente termica non viene presentata come se contenesse informazione a 10 m.

**Normalizzazione**

- Riscala ogni layer di input su un intervallo comune 0-1 prima di combinarli. $\Omega$ è l'insieme dei pixel del comune, acqua esclusa.
- Formula:  
  $$X_{\mathrm{norm}}(x,y) = \frac{X(x,y) - \min_{\Omega} X}{\max_{\Omega} X - \min_{\Omega} X}$$
- La normalizzazione rende LST, NDVI e Albedo confrontabili come input degli indici. Non trasforma questi valori in unità fisiche.
- **Acqua esclusa:** i pixel da 30 m coperti almeno per metà da acqua (ESA WorldCover v200, classe 80) vengono tolti prima della normalizzazione: non fissano minimo e massimo e non ricevono un valore di UHEI, HVI o HRI; anche le medie per zona di questi indici contano solo la terraferma. L'acqua non ha verde e riflette poco, quindi risulterebbe molto esposta pur non essendo una zona di calore; il suo effetto rinfrescante resta visibile nella LST delle rive. La maschera è pubblicata come `webapp_rasters/water_mask_2026_30m.tif` (1 = acqua) ed è indicata sulle mappe della Vista 3.

**UHEI: esposizione combinata**

- Combina temperatura alta, poca vegetazione e bassa riflettenza.
- Formula:  
  $$\mathrm{UHEI}(x,y) = L_{\mathrm{norm}}(x,y) + \left(1 - \mathrm{NDVI}_{\mathrm{norm}}(x,y)\right) + \left(1 - \alpha_{\mathrm{norm}}(x,y)\right)$$
- Valori alti indicano luoghi in cui le tre condizioni fisiche si rinforzano. UHEI è un indice, non una temperatura.

**HVI e HRI**

- Formula:  
  $$\mathrm{HVI}(x,y) = L_{\mathrm{norm}}(x,y) - \mathrm{NDVI}_{\mathrm{norm}}(x,y)$$
  $$\mathrm{HRI}(x,y) = L_{\mathrm{norm}}(x,y) - \alpha_{\mathrm{norm}}(x,y)$$
- HVI evidenzia dove caldo elevato e poca vegetazione coincidono; HRI evidenzia dove caldo elevato e bassa riflettenza coincidono.
- NDVI e Albedo restano disponibili come layer autonomi perché gli indici compositi devono essere interpretati attraverso le loro componenti.

Dati principali: `data/webapp_rasters/UHEI_2026_summer_30m.tif`, `HVI_2026_summer_30m.tif`, `HRI_2026_summer_30m.tif`, `NDVI_2026_summer_10m.tif`, `NDVI_2026_summer_30m.tif`, `Albedo_2026_summer_10m.tif`, `Albedo_2026_summer_30m.tif`, `water_mask_2026_30m.tif` e `data/csv_info/composite_indices_2026_summary.csv`.

#### Vista 4: Giorno E Notte

Questa vista usa il prodotto MODIS a 1 km, più grossolano, per descrivere l'escursione giorno-notte della temperatura di superficie nel 2026. È pensata per una lettura su area vasta, non per ispezioni a scala di strada o edificio.

**Mappa giorno-notte**

- Calcola la differenza tra LST MODIS diurna e notturna per ogni cella da 1 km.
- Formula:  
  $$\Delta L(x,y) = L_{\mathrm{day}}(x,y) - L_{\mathrm{night}}(x,y)$$
- $L_{\mathrm{day}}$ e $L_{\mathrm{night}}$ sono le medie dei compositi MODIS MOD11A2 a 8 giorni che iniziano tra il 1 giugno e il 31 agosto 2026.
- Valori alti indicano una maggiore escursione tra giorno e notte. Valori bassi possono indicare superfici che trattengono calore, ma anche aree che si scaldano meno durante il giorno e quindi hanno meno calore da perdere di notte.

**Relazioni scatter**

- Confrontano il delta giorno-notte con albedo oppure NDVI nelle stesse celle da 1 km; l'albedo a 30 m e l'NDVI a 10 m sono mediati su ogni cella.
- Formula:  
  $$r = \frac{\sum_i (X_i - \bar{X})(\Delta L_i - \overline{\Delta L})}{\sqrt{\sum_i (X_i - \bar{X})^2}\sqrt{\sum_i (\Delta L_i - \overline{\Delta L})^2}}$$
- L'app calcola sintesi della relazione e collega ogni punto del grafico alla sua cella geografica sulla mappa.

Dati principali: `data/webapp_rasters/DeltaLST_2026_summer_1km.tif`, `data/csv_info/albedo_deltalst_2026_1km_pairs.csv`, `data/csv_info/albedo_ndvi_delta_2026_1km_pairs.csv` e `data/csv_info/albedo_deltalst_2026_1km_stats.csv`.

#### Vista 5: Zoom Sui Quartieri

Questa vista aggrega gli indicatori 2026 su due scale di pianificazione: i sei quartieri amministrativi e le novanta aree statistiche. Converte i raster a livello di pixel in sintesi territoriali confrontabili.

**Metriche di media zonale**

- Calcolano il valore medio di una metrica selezionata dentro un quartiere o un'area statistica.
- Formula:  
  $$\bar{M}_Z = \frac{1}{|Z|} \sum_{(x,y) \in Z} M(x,y)$$
- Il valore è una sintesi di poligono, quindi attenua la variabilità interna dei pixel. Serve per confrontare aree tra loro, non per localizzare singole superfici calde dentro il poligono.

**Quota area critica**

- Calcola la percentuale del poligono in cui la maschera hotspot selezionata è attiva.
- Formula:  
  $$\mathrm{HP}_Z = \frac{\left|\{(x,y) \in Z : H(x,y) = 1\}\right|}{|Z|} \times 100\%$$
- Valori alti indicano che la condizione critica è diffusa nell'area; valori bassi possono comunque nascondere hotspot localizzati.

Dati principali: `data/webapp_vectors/districts_enriched_2026.geojson`, `src/data/statisticalAreas.js` e `data/webapp_vectors/bologna_boundary_outline.geojson`.

### Inventario Dei Dati

La cartella dati fa parte dell'applicazione pubblicata perché l'app viene servita come sito statico.

| Percorso | Contenuto |
| --- | --- |
| `webapp/data/gee_lst/` | GeoTIFF annuali Landsat LST per il periodo 2013-2026, inclusi raster di mediana, media e conteggio osservazioni valide. |
| `webapp/data/webapp_rasters/` | Layer pubblici, inclusi LST 2026, NDVI, Albedo, UHEI, HVI, HRI, climatologia, anomalia, persistenza, delta giorno-notte e maschera dell'acqua. |
| `webapp/data/hotspots/` | Maschere annuali di hotspot strutturale e temporale, più combinazioni di persistenza e cronico/anomalo. |
| `webapp/data/webapp_vectors/` | Confine di Bologna e poligoni dei quartieri arricchiti. |
| `webapp/data/csv_info/` | Statistiche annuali, sintesi hotspot, sintesi degli indici compositi e CSV per gli scatter plot. |
| `webapp/data/csv_data_download/` | Elenco delle scene Landsat (data, satellite, quota di pixel validi) e disponibilità mensile dei dati di input 2026. |
| `webapp/data/bologna_shadow_means/` | Dati GeoJSON/TopoJSON di supporto per le sintesi sulle ombre. |

Due file sorgente funzionano anche come registri dati per il frontend: `webapp/src/data/layers.js` definisce metadati dei layer e URL dei raster, mentre `webapp/src/data/statisticalAreas.js` contiene le metriche delle 90 aree statistiche usate nella Vista 5.

### Pipeline Dati

`code/00_data_pipeline.ipynb` costruisce tutti i file di `webapp/data/` tranne i dati sulle ombre in `bologna_shadow_means/`. Lo stesso notebook produce i dati delle app di Marsiglia, Riga e Cluj-Napoca: ogni città è un preset con il suo CRS proiettato (zona UTM) e il suo rettangolo di download.

1. **Script di esportazione Earth Engine.** Il notebook scrive un file JavaScript GEE per la città: tre stack Landsat LST 2013-2026 (mediana, media, osservazioni valide), NDVI e albedo Sentinel-2, differenza giorno-notte MODIS, maschera dell'acqua ESA WorldCover, elenco delle scene Landsat e tabella di disponibilità dei dati. Tutti i raster condividono la griglia a 30 m del rettangolo di download, con le griglie a 10 m di albedo e acqua allineate a essa. Si incolla lo script nell'Earth Engine Code Editor, lo si esegue, si avviano i 9 task di esportazione e si scarica la cartella di Google Drive.
2. **Controllo degli input.** CRS, griglia, nodata e bande vuote di ogni file esportato; scene Landsat per estate e compositi MODIS.
3. **Vettori.** Confine comunale (dominio di calcolo e ritaglio) e aree statistiche; il notebook controlla che la griglia di esportazione copra tutto il comune.
4. **Elaborazione.** LST annuale, climatologia, anomalie e z-score temporali, hotspot e persistenze, z-score spaziale, normalizzazione e UHEI/HVI/HRI, tipi di hotspot, coppie albedo/NDVI/giorno-notte a 1 km, metriche delle aree statistiche.
5. **Verifica.** Gli hotspot strutturali sono il 10% della città in ogni estate, ogni persistenza è la somma delle sue maschere annuali, intervalli degli indici, nessun valore degli indici sull'acqua, ogni area con un valore.
6. **Pacchetto.** Raster ritagliati sul confine e tabelle in `code/data/<città>/outputs/webapp_data/`, con la struttura di `webapp/data/`.

Requisiti: Python 3.12 con i pacchetti di `code/requirements.txt` (`pip install -r code/requirements.txt`), poi si apre il notebook in Jupyter dalla cartella `code/`. L'esportazione richiede un account Google Earth Engine e qualche centinaio di MB su Google Drive. I dati del notebook (`code/data/`) non sono versionati.

Dopo aver copiato il pacchetto in `webapp/data/`, si rigenerano i file che il frontend ne ricava: `npm run build:metrics` (metriche delle aree in `src/data/statisticalAreas.js` e `src/data/districts.js`) e `python scripts/build_yearly_stats.py` (statistiche annuali della città in `src/data/yearlyStats.js`). Gli intervalli delle legende di Bologna sono impostati in `src/data/layers.js`.

**Un'altra città.** Si aggiunge un preset con il codice EPSG UTM della città e un rettangolo in longitudine/latitudine attorno al comune (le funzioni `utm_epsg()` e `bbox_around()` del notebook li suggeriscono), si mettono confine e aree statistiche in `code/data/<città>/vector/` e si esegue il notebook dall'inizio. Una webapp per la nuova città può partire da uno dei repository delle altre città (per esempio `historysuhi_riga`), che leggono la stessa struttura di `webapp/data/` e calcolano gli intervalli delle legende dai dati (`npm run build:legends`).

### Localizzazione E Stato URL

- La lingua predefinita è l'italiano.
- Lo stato della lingua è salvato a runtime in `localStorage` con chiave `talea:language`.
- I testi inglesi sono definiti come override della base italiana in `webapp/src/i18n/localizedData.js`.
- `useUrlSync` copia nell'URL vista, layer, anno, soglie, posizione mappa, palette, valori, confronto e area selezionata.
- `webapp/src/lib/appPaths.js` codifica lo stato condivisibile in un hash compatto e mantiene la decodifica degli hash legacy.

### Limiti

La piattaforma descrive la **superficie osservata**, non la temperatura dell'aria, il comfort percepito o l'esposizione sociale. La LST può essere diversi gradi più alta della temperatura dell'aria, soprattutto su superfici scure o a basso albedo.

I buchi di osservazione satellitare sono mantenuti come celle senza dato e non interpolati. Il layer autonomo dell'albedo Sentinel-2 ha celle di 10 m; i layer termici Landsat e tutti gli indici che includono la LST restano a 30 m, mentre il layer MODIS giorno-notte è a 1 km e va usato solo per interpretazioni spaziali più ampie. NDVI, albedo, UHEI, HVI, HRI e delta giorno-notte sono fissati alla sola base estiva 2026.

Le soglie hotspot sono convenzioni analitiche: top 10% per il caldo strutturale e z-score temporale `> 1.0` per l'anomalia temporale. Lo z-score spaziale, gli hotspot strutturali e UHEI, HVI e HRI sono relativi al comune (vedi Dominio Di Calcolo) e non sono confrontabili in assoluto con altre città. L'app non include densità di popolazione, indici di vulnerabilità, età degli edifici, esiti sanitari o overlay sociali; l'uso per policy deve quindi combinare queste mappe con dataset demografici e ambientali locali.

Gli sfondi ortofoto usano l'anno più vicino disponibile tra le ortofoto di Bologna del 2017, 2018 e 2020-2025. Per questo edifici, tetti e vegetazione possono riflettere un anno vicino, ma non sempre esattamente l'estate analizzata.
