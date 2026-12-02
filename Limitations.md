## Limitations and Assumptions

* **Grid data completeness:** Grid data from OpenStreetMap may be incomplete. Lines and substations were not checked against official Eskom data, meaning distance to the grid is only as good as this layer.
* **Grid connection capacity:** Distance to a line is not connection capacity. A nearby line may have no spare capacity, and grid capacity was not modelled.
* **Solar resource resolution:** Solar resource (Irradiance PVOUT) has low resolution (~250 m) and little variation within the municipality, so it separates sites weakly. Its low weight reflects this.
* **Weighting influence:** Grid factors carry about 60% of the total weight, so high suitability follows the grid and forms corridors. This is a result of the weights, tested in the sensitivity analysis.
* **Assumed thresholds:** Thresholds are assumptions (water buffer, land cover scores) and are not site-specific engineering limits.
* **Land cover accuracy:** SANLC may misclassify cells, and its built-up class may include roads and small structures.
* **Settlement proximity:** No settlement buffer was applied, so land next to towns is not penalised.
* **Unmodelled factors:** Several factors were not modelled, including land ownership, cost, hail, frost, dust, cultural heritage, visual impact, biodiversity beyond protected areas, and the irrigation scheme's legal status.
* **Validation constraints:** The validation plants size is small **15**, and plants were sited for reasons this model does not capture.
* **Overlapping constraints:** Individual constraint areas overlap and cannot be summed.
* **Screening purpose only:** Results are for screening only and are not a substitute for a site assessment or environmental authorisation.
