All analysis was done in ArcGIS Pro with Spatial Analyst. AHP weights were
calculated in Excel. DEM raster was sourced from Google Earth Engine.

## 1. Common settings

| Setting | Value |
|---|---|
| Cell size | 30 m |
| Coordinate system | EPSG:32734 (WGS 84 / UTM zone 34S) |
| Snap raster | Clipped DEM |
| Resampling | Bilinear for continuous rasters, nearest-neighbour for land cover |

## 2. Data preparation

- **Boundary:** Kai !Garib selected from the local municipality layer,
  exported as `kg_boundary`, projected. A 30 km buffer (`kg_buffer`) was used
  for the grid layers only.
- **DEM:**  projected, clipped with a small margin, slope
  calculated in degrees (`slope_deg`), then clipped to the boundary.
- **Solar resource (PVOUT):** projected, resampled to 30 m (bilinear), clipped.
- **Land cover (SANLC):** projected with nearest-neighbour, clipped.
- **Protected areas:** geometry repaired, projected, clipped.
- **Power lines and substations (OSM):** queried with Overpass Turbo,
  converted with JSON To Features, projected, clipped to the buffer (not to the
  municipality) so edge cells can use features just outside the boundary.

### Overpass queries

```
[out:json][timeout:180];
(
  way["power"="line"]({{bbox}});
  way["power"="minor_line"]({{bbox}});
);
out geom;
```

```
[out:json][timeout:180];
nwr["power"="substation"]({{bbox}});
out center;
```



## 3. Exclusion constraints (1 = allowed, 0 = excluded)

| Mask | Rule | Justification |
|---|---|---|
| `mask_slope` | Slope <= 10 degrees allowed | The literature gives no definitive slope limit for utility-scale PV, and published cut-offs range from about 3% to 15% and higher, up to 30% or more (see van de Merwe and Brent, 2020).|
| `mask_pa` | Protected areas excluded | Standard exclusion |
| `mask_lc` | Built-up, Mines and quarries, forested land excluded | Urban, extractive and ecological land |
| `mask_water` | Water dataset (waterbody) | conventional ground-mounted solar infrastructure cannot be installed on water. |


- Masks combined into `mask_all` with Con expression on Raster Calculator(ArcGIS Pro).
- Water was excluded in the `mask_lc` because `mask_water` already exists. Note: overlap is harmless so including it would not cause much difference.

### Hectares excluded

Each cell is 900 m2 = 0.09 ha. Individual percentages overlap and do not sum
to the combined figure. Use the `mask_all` value as the total.

| Constraint | Excluded ha | % of municipality |
|---|---|---|
| Slope above 10 degrees | 82635,21 | 3,154656321 |
| Protected areas | 147068,73 | 5,614450532 |
| Land cover | 53171,55 | 2,029860713 |
| Water buffer | 5067,81 | 0,193467153 |
| **All combined (summation)** | 287943,30 | 10,99243472 |
|**All combined (`mask_all` raster)** | 2716852,00 | 9,336216573 |

**Summation:** the four individual exclusions added together (slope, protected areas, land cover, water buffer). Land excluded by more than one rule is counted once per rule, so this overstates the true total.

**`mask_all` raster** each excluded cell counted once, wherever it comes from. This is the correct figure for total land excluded.

**NOTE:** The difference (43,426.62 ha, about 1.66% of the municipality) is land excluded
by two or more constraints at once, for example wetlands inside protected areas
or water cells that fall in both `mask_lc` and `mask_water`.


## 4. Factors and standardisation

Distance layers were created with Euclidean Distance (Mask environment off, so
edge cells could see features outside the boundary), then clipped.

| Factor | Direction | Formula | Min | Max |
|---|---|---|---|---|
| Distance to power lines | Lower is better | `(MAX - x) / (MAX - MIN)` | 0 m | 46269,54296875 m |
| Distance to substations | Lower is better | `(MAX - x) / (MAX - MIN)` | 0 m | 81677,65625 m |
| Slope | Lower is better | `(MAX - x) / (MAX - MIN)` | 0° |	61,7625732421875° |
| Solar resource (PVOUT) | Higher is better | `(x - MIN) / (MAX - MIN)` | 1914 kWh/kWp per year | 2027 kWh/kWp per year |
| Land cover score | Scored 0 to 1 | Reclassify | n/a scored directly, not min-max | n/a scored directly, not min-max |


**Land cover scores**

| Class | Score |
|---|---|
| Barren land | 1.0 |
| Shrubland | 0.8 |
| Grassland | 0.7 |
| Excluded classes | 0 |

Scores are expert-judgment assumptions.[TODO: cite supporting studies]

## 5. AHP weighting

Pairwise comparison on Saaty's 1 to 9 scale (workbook: `ahp/ahp_weights.xlsx`).

| | Lines | Subs | Slope | Land cover | Solar |
|---|---|---|---|---|---|
| Lines | 1 | 2 | 2 | 3 | 5 |
| Subs | 1/2 | 1 | 1 | 2 | 3 |
| Slope | 1/2 | 1 | 1 | 2 | 3 |
| Land cover | 1/3 | 1/2 | 1/2 | 1 | 2 |
| Solar | 1/5 | 1/3 | 1/3 | 1/2 | 1 |

| Factor | Weight |
|---|---|
| Power lines | 0.387 |
| Substations | 0.212 |
| Slope | 0.212 |
| Land cover | 0.120 |
| Solar resource | 0.069 |

lambda max = 5,017282354, CI = 0,004320589, RI = 1.12 (n = 5), **CR = 0,003857668 (< 0.10)**.

Reasoning: grid connection is usually the main driver of plant location. Slope
still affects grading cost within the allowed range. Solar resource varies
little within one municipality, so it separates sites weakly and gets the
lowest weight. All judgments are subjective. [TODO: cite supporting studies]

## 6. Overlay and classification

1. `Weighted Sum` of the five standardised factors using the weights above -> `suit_raw`.
2. `Con("mask_all" == 1, "suit_raw")` -> `suit_final` (excluded land is NoData).
3. Reclassify into 4 classes with equal intervals -> `suit_class`.

| Class | Score range | Label |
|---|---|---|
| 1 | 0,363313 - 0,516807 | Low | 
| 2 | 0,516807 - 0,670301 | Moderate |
| 3 | 0,670301 - 0,823795 | High |
| 4 | 0,823795 - 0,977289 | Very high |

Statistics of `suit_final`: **min** 0,363313, **max** 0,977289, **mean** 0,754903, SD	0,099891. 

## 7. Results tables

Table A: Area share per class without constraints

  | Class | Label | Area_ha | %_Municipality |
| :--- | :--- | :--- | :--- |
| 1 | Low | 14277,77563 | 0,525526441 |
| 2 | Moderate | 358609,3527 | 13,19944379 |
| 3 | High | 1471671,305 | 54,16825448 |
| 4 | Very High | 872293,5666 | 32,10677529 |
| **Total** | | **2716852** | |

Table B: Area share per class with constraints

| Class | Label | Area_ha | %_Municipality |
| :--- | :--- | :--- | :--- |
| 0 | Constraint | 254324,5229 | 9,361000265 |
| 1 | Low | 13445,67273 | 0,494898976 |
| 2 | Moderate | 318914,0206 | 11,7383656 |
| 3 | High | 1314512,378 | 48,38365791 |
| 4 | Very High | 815655,4061 | 30,02207725 |
| **Total** | | **2716852** | |




Area per class: see `outputs/tables/suitability_area.csv`. Percentages are
given both as a share of the municipality and of the land left after constraints.


## 8. Validation

| Measure | Plants | Whole municipality (allowed land) |
| :--- | :--- | :--- |
| Number | 15 points | 2,374,495.83 ha |
| In classes 3 and 4 before constraints | 100% (15 of 15) | 86.28% |
| In classes 3 and 4 after constraints (all points) | 60% (9 of 15) | 78.41% |
| In classes 3 and 4 (allowed points only) | 100% (9 of 9) | 87.40% |
| In excluded land (class 0) | 40% (6 of 15) | 9.34% |

Fifteen sample solar plants within Kai !Garib (OpenStreetMap (Overpass Turbo),
verified against satellite imagery) were overlaid on the suitability map.
Before constraints, all 15 fell in the high or very high classes. After constraints, 9 points (60%) fell in
classes 3 and 4 and 6 (40%) fell on excluded land, all removed by the land
cover mask alone, which probably reflects solar plants being classified as
built-up or disturbed land in SANLC. Some of the points are
spatially clustered, so the effective sample size is 30 plants. This
supports the model but does not prove it, and plants are connected to the
grid, which partly overlaps with the grid factors in the model.

## 9. Scope decisions

- Patch analysis was omitted because high-suitability land forms continuous
  corridors along the grid, so separate candidate sites could not be defended
  without arbitrary tuning.


# 10. References

Van der Merwe, W. and Brent, A.C., 2020. Evaluating the energy potential of solar PV located on mining properties in the Northern Cape province of South Africa. Sustainability, 12(14), p.5857.

