# Licences of the data

## Derived data and results

The following files were produced in this study. They are available under the
Creative Commons Attribution 4.0 International licence (CC BY 4.0,
https://creativecommons.org/licenses/by/4.0/):

- everything in `results/`
- `data/archetypes/`
- `data/example/`
- `data/heat_island/coefficients.csv`, `neighbourhoods.csv` and
  `simulated_urban_response.csv`. The built fractions in `neighbourhoods.csv` were
  calculated from ESA WorldCover (see below).
- `data/climate/monthly_temperature_changes.csv`

Please cite the article and this repository. The values of the 27 archetypes and of
the cells are derived from the CENED+2 register of Regione Lombardia (CC0 1.0).

## Data of other providers

| File | Source | Terms |
|---|---|---|
| `data/climate/era5land_daily_1990_2024.csv` | ERA5-Land, Copernicus Climate Change Service | CC BY 4.0, https://doi.org/10.24381/cds.e2161bac. Contains modified Copernicus Climate Change Service information. Neither the European Commission nor ECMWF is responsible for any use of this information. |
| `data/climate/era5_monthly_2021_2023_2025.csv` | ERA5 reanalysis, Copernicus Climate Change Service | CC BY 4.0. Contains modified Copernicus Climate Change Service information. |
| `data/climate/nex_gddp_cmip6_daily.csv.gz` | NEX-GDDP-CMIP6, NASA | CC0 1.0. NASA asks for the citation of Thrasher et al. (2022), https://doi.org/10.1038/s41597-022-01393-4 |
| `data/climate/climate_models.csv` | sensitivities: updated dataset of Zelinka et al. (2020), https://doi.org/10.1029/2019GL085782 | cite the source |
| `data/boundaries/neighbourhoods.gpkg` | Nuclei d'Identità Locale (NIL) vigenti - PGT 2030 (DS964), Comune di Milano, https://dati.comune.milano.it | CC BY 4.0. Simplified geometry; only code, name and polygon are kept. |
| `data/heat_island/stations.csv` | Mean temperature excess calculated from hourly temperatures of ARPA Lombardia, https://www.dati.lombardia.it, and built fractions calculated from ESA WorldCover, https://esa-worldcover.org | ARPA Lombardia: CC0 1.0. ESA WorldCover: CC BY 4.0. © ESA WorldCover project / Contains modified Copernicus Sentinel data processed by ESA WorldCover consortium. |

## Not included

| Data | Reason | Where to find it |
|---|---|---|
| Energy certificates (CENED+2) | values of single dwellings | Regione Lombardia, https://www.dati.lombardia.it |
| Building footprints (DBT 2012) | terms of the provider | Regione Lombardia, https://www.geoportale.regione.lombardia.it |
| Typical-year weather file of Milano-Linate | terms of the provider | https://climate.onebuilding.org |
