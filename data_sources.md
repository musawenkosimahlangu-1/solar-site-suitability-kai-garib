
# Data sources

| Dataset | Provider | Access Link | Resolution | Download date | Used for |
|---|---|---|---|---|---|
| Municipal boundary | Municipal Demarcation Board | https://dataportal-mdb-sa.opendata.arcgis.com/ | Vector | 26/11/2026 | Study area, Mask |
| DEM | Copernicus GLO-30, Google Earth Engine | https://code.earthengine.google.com/ : 'COPERNICUS/DEM/GLO30' | 30 m | 26/11/2026 | Constraint and factor (Slope)|
| Solar resource | Global Solar Atlas (World Bank / Solargis) | https://globalsolaratlas.info/download/south-africa | ~250 m | 26/11/2026 | Factor |
| Land cover | SANLC, DFFE | https://www.dffe.gov.za/egis | 30 m | 26/11/2026] | Constraint and factor |
| Power lines | OpenStreetMap via Overpass Turbo | http://overpass-turbo.eu./ | Vector | 26/11/2026 | Factor |
| Substations | OpenStreetMap via Overpass Turbo | http://overpass-turbo.eu./ | Vector | 26/11/2026 |  Factor |
| Protected areas | OpenStreetMap via Geofabrik | https://download.geofabrik.de/africa/south-africa/ | Vector | 26/11/2026 |  Constraint |
| Water bodies / rivers | OpenStreetMap via Humanitarian Data Exchange | http://overpass-turbo.eu./ | Vector | 26/11/2026 | Constraint |
| Existing solar plants | OpenStreetMap via Overpass Turbo | http://overpass-turbo.eu./ | Vector | 26/11/2026 | Validation |

## Notes

OpenStreetMap data is Copyright OpenStreetMap contributors, ODbL. Attribute
it on maps and in the README.

Overpass queries used are listed in `methods.md`.

Global Solar Atlas native resolution is about 250 m. It was resampled to
30 m to match the analysis grid, which adds no real detail
