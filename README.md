# solar-site-suitability-kai-garib
GIS-based multi-criteria site suitability analysis for utility-scale solar PV in Kai !Garib Local Municipality, Northern Cape, South Africa, using AHP weighting, exclusion constraints and validated using existing solar plants.

AUTHOR: Musawenkosi Mahlangu | BSc in Geospatial Sciences | University of the Witwatersrand | musawenkosimahlangup216hnh@gmail.com

# Solar PV Site Suitability Analysis: Kai !Garib Local Municipality

This project identifies suitable land for utility-scale solar photovoltaic (PV) development in Kai !Garib Local Municipality, Northern Cape, South Africa. It combines exclusion constraints (slope, protected areas, land cover, and water) with weighted criteria (distance to power lines, distance to substations, slope, land cover, and solar resource) using the Analytic Hierarchy Process (AHP) and a weighted overlay in ArcGIS Pro.

**Key question:** Where within Kai !Garib is land most suitable for solar PV, once environmental and land-use constraints are removed?

**Tools & Data:** ArcGIS Pro (Spatial Analyst), Excel (AHP), OpenStreetMap, Global Solar Atlas, SANLC.

> **Note:** This is a regional screening study. It does not model grid connection capacity, land ownership, cost, or site-level feasibility. See [limitations.md](limitations.md).

---

## Study Area

**Kai !Garib Local Municipality** (ZF Mgcawu District), Northern Cape. It includes the Orange River irrigation corridor (Kakamas, Keimoes) and the Kenhardt area.

* **Analysis grid:** 30 m
* **Coordinate Reference System:** EPSG:32734 / WGS 84 UTM zone 34S

![Study area: Kai !Garib Local Municipality, Northern Cape Province, South Africa](outputs/maps/01_study_area_1.jpg)



---

## Approach

1. **Exclusion Constraints (`1 = allowed`, `0 = excluded`):** Combined into one binary mask (`mask_all`) excluding:
   * Slope above 10 degrees
   * Protected areas (SAPAD)
   * Incompatible land cover (cultivated, built-up, mines, forest, water, wetlands)
   * Buffered water dataset
2. **Standardisation:** Factors are each standardised to a `0` to `1` scale (min-max, using allowed cells only): distance to power lines, distance to substations, slope, land cover score, and solar resource (PVOUT).
3. **Weighting:** AHP weights derived from a pairwise comparison matrix (Consistency Ratio < `0.10`).
4. **Overlay & Classification:** Weighted sum of the factors, followed by removal of excluded land, and classification into four suitability classes using equal intervals.

### Factor Weights

| Factor | Weight |
| :--- | :--- |
| Distance to power lines | 0.387 |
| Distance to substations | 0.212 |
| Slope | 0.212 |
| Land cover score | 0.120 |
| Solar resource | 0.069 |

lambda max = 5,017282354, CI = 0,004320589, RI = 1.12 (n = 5), CR = 0,003857668 (< 0.10).

Full methodological details are documented in [methods.md](methods.md) and `ahp/ahp_weights.xlsx`.

---

## Key Findings


* **Excluded area:** 9,3610% of the municipality is excluded by constraints (from `mask_all`).
* **Suitable area:** Of the remaining land, 78,4057% falls in the *High* and *Very High* suitability classes.
* **Spatial pattern:** High-suitability land follows the existing grid (a corridor pattern), because grid distance carries the largest weights.
* **Validation:** Validation against 15 existing solar plants points showed that all 15 fall in the high or very high classes before constraints, though 6 fall on land excluded by the land cover mask, probably because SANLC classifies solar plants as built-up or disturbed land.


---

## Maps


### Exclusion Constraints
![Constraints](outputs/maps/02_constraints.jpg)

### Factors
![Factors](outputs/maps/03_factors.jpg)

### Final Suitability(without constraints)
![Final suitability(without constraints)](<outputs/maps/04_suitability(without_constraints).jpg>) 

### Final Suitability(with constraints)
![Final suitability(with constraints)](<outputs/maps/05_suitability(with constraints).jpg>) 



---

## Repository Contents

| Path | Content |
| :--- | :--- |
| `methods.md` | Every tool, parameter, threshold, and formula |
| `data_sources.md` | Source, version, date, and licence of each dataset |
| `limitations.md` | Assumptions and known weaknesses |
| `outputs/ahp/` | Excel workbook with the AHP matrix, weights, and scenarios |
| `outputs/maps/` | Final maps (JPEG)  |

> Raw data and ArcGIS Pro project files are not committed due to file size and licensing restrictions. See [data_sources.md](data_sources.md) for download instructions.

---

## Reproducing the Analysis

The analysis was conducted in **ArcGIS Pro** with the **Spatial Analyst** extension, so the project files cannot be rerun directly without an Esri licence. However, [methods.md](methods.md) lists every step, tool, and parameter so that the workflow can be reproduced in ArcGIS Pro or adapted to open-source alternatives like QGIS/GDAL.

---

