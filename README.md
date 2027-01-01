# Certificate-level projection of cooling demand in Milan

Code and data for the article

> N. Mohammadi, T. Narbaev, S. Abolfathi. From Building Energy Certificates to
> Future Cooling Demand: Certificate-Level Climate Projections and Robust Spatial
> Priorities. Submitted to *Applied Energy*.

The method reads the cooling need printed on energy performance certificates,
finds the outdoor temperature at which each dwelling starts to need cooling (the
balance point), and projects the demand with daily temperatures of 12 climate
models. It is applied to 12,349 certificates of Milan.

## Main results

| Quantity | Value |
|---|---|
| Certificates, and certificates with their own balance point | 12,349 and 11,856 |
| Coefficient k | 0.9137 |
| Certified cooling demand, climate of 2015-2024 | 24.0 GWh per year |
| Certified cooling demand, SSP5-8.5 in 2080-2100 | 70.0 GWh per year |
| Range of the 12 climate models, SSP5-8.5 in 2080-2100 | 48.7 to 84.7 GWh per year |
| Populated cells of 500 m, and cells in the top tenth | 546 and 55 |
| Cells in the top tenth of all 12 climate models | 53 |

The growth of 2.92 to the end of the century is set by the calibration with
building simulations. It is not an independent result. The values are certified
primary energy for cooling, for standard use of the dwelling. They are not measured
consumption.

## Contents

| Folder | Content |
|---|---|
| `cooling/` | the method, as a small Python package |
| `scripts/` | the analyses of the article, numbered in the order of use |
| `simulation/` | EnergyPlus simulations of the 27 archetypes |
| `data/` | climate series, archetypes, heat-island model, neighbourhoods, example table |
| `results/` | values of the 500 m cells, results of every script, supplementary tables |
| `tests/` | tests of the code and check of the published values |
| `docs/` | [method](docs/METHOD.md), [data](docs/DATA.md), [reproduction](docs/REPRODUCE.md) |

## What you can do

The certificates describe single dwellings. They are published by Regione
Lombardia and are **not** included here. This gives three levels of use.

| Level | You need | You can |
|---|---|---|
| 1 | this repository | check the published totals, maps and spatial statistics |
| 2 | this repository | run the whole method on an invented example table |
| 3 | also the certificate register and the building footprints | repeat the analyses on certificates |

Level 3 does not give exactly the cohort of the article, because the links between
certificates and buildings identify single dwellings and are not published. See
[docs/REPRODUCE.md](docs/REPRODUCE.md) for what can and cannot be repeated.

## Installation

Python 3.12 or later. The results were obtained with Python 3.13 and the versions
in `requirements.txt`.

Run all commands from the folder of the repository.

```
git clone https://github.com/nimamhmd/milan-certified-cooling-demand.git
cd milan-certified-cooling-demand
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Level 1: check the published values

```
python tests/check_published.py
```

The script adds up the cells in `results/cells/cells.csv`, repeats the spatial
statistics, and compares 19 values with the article. It takes less than one minute.

## Level 2: run the method on the example table

The example has 2,000 invented certificates. Its results have no meaning for
Milan.

Linux and macOS:

```
export COOLING_COHORT=data/example/cohort_example.csv
export COOLING_RESULTS=run/example
python scripts/01_calibrate.py
python scripts/02_project.py
python scripts/03_spatial_statistics.py
```

Windows (PowerShell):

```
$env:COOLING_COHORT = "data/example/cohort_example.csv"
$env:COOLING_RESULTS = "run/example"
python scripts/01_calibrate.py
python scripts/02_project.py
python scripts/03_spatial_statistics.py
```

The results are written to `run/example`. Scripts 04 to 08, 12 to 16 and 20 also work
with the example table.

Tests of the code:

```
python -m pytest tests
```

## Level 3: run the method on certificates

See [docs/DATA.md](docs/DATA.md) for the register and the footprints, and
[docs/REPRODUCE.md](docs/REPRODUCE.md) for the commands.

## Licences

The code is available under the [MIT licence](LICENSE). The derived data and
results are available under CC BY 4.0. Climate data, neighbourhood boundaries and
station data keep the terms of their providers. See
[LICENSE-DATA.md](LICENSE-DATA.md).

## Citation

Please cite the article and the archived version of this repository on Zenodo:

> N. Mohammadi, T. Narbaev, S. Abolfathi (2027). Code and data for: From Building
> Energy Certificates to Future Cooling Demand: Certificate-Level Climate Projections
> and Robust Spatial Priorities (version 1.0.0). Zenodo.

The DOI is given on the Zenodo record and on the GitHub page of this repository.

## Contact

Nima Mohammadi, Politecnico di Torino, nima.mohammadi@studenti.polito.it
