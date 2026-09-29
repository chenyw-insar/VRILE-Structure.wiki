# Prepare the data

The v1.0.0 workflow uses **1989–2025**. Prepare full calendar years of SIC and
ERA5, as in the completed study run. Summer event windows extend beyond the
dates checked by preflight. RAW data and downloaders are not bundled.

| Data | Product/version | Coverage | Files | Where to get it |
| --- | --- | --- | --- | --- |
| Daily sea-ice extent | Sea Ice Index G02135 v4 | Keep the provider's full daily series, including 1989–2025 | `N_seaice_extent_daily_v4.0.csv` | [NSIDC](https://nsidc.org/data/g02135/versions/4), northern daily data |
| Sea-ice concentration | NOAA/NSIDC G02202 v6, `v06r00` | Every day, January–December 1989–2025; north 25-km grid | `sic_psn25_YYYYMMDD_*_v06r00.nc` | [NSIDC](https://nsidc.org/data/g02202/versions/6), HTTPS → `north/daily/YEAR/` |
| Extent GeoTIFF | G02135 v4 | The 196 daily files in the study checklist below | `N_YYYYMMDD_extent_v4.0.tif` | [NSIDC](https://nsidc.org/data/g02135/versions/4), `north/daily/geotiff/YEAR/MM_Mmm/` |
| Cell area | NSIDC-0771 v1 | Static north 25-km grid | `NSIDC0771_CellArea_PS_N25km_v1.1.nc` | [NSIDC-0771](https://nsidc.org/data/nsidc-0771/versions/1) |
| Regional mask | NSIDC-0780 v1 | Static north 25-km grid | `NSIDC-0780_SeaIceRegions_PS-N25km_v1.0.nc` | [NSIDC-0780](https://nsidc.org/data/nsidc-0780/versions/1) |
| Atmospheric fields | ERA5 single-level reanalysis | Full years 1989–2025, 00:00 UTC each day; 50–90°N, all longitudes | One ordinary NetCDF per year | [Copernicus CDS](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels) |

## Arrange the files

Choose a data directory separate from software and runs:

```bash
WORK_DIR="$HOME/vrile"
RAW_DIR="$WORK_DIR/data/raw"
mkdir -p "$RAW_DIR"
```

Place downloads in this layout. `YEAR` is a year number; `MM_Mmm` is a month
directory such as `05_May`, `06_Jun`, `07_Jul` or `08_Aug`.

```text
raw/
├── nsidc_sie/N_seaice_extent_daily_v4.0.csv
├── nsidc_sic/YEAR/sic_psn25_YYYYMMDD_*_v06r00.nc
├── nsidc_g02135_geotiff/north/daily/geotiff/YEAR/MM_Mmm/N_YYYYMMDD_extent_v4.0.tif
├── nsidc_ancillary/NSIDC0771_CellArea_PS_N25km_v1.1.nc
├── nsidc_region_masks/NSIDC-0780_SeaIceRegions_PS-N25km_v1.0.nc
└── era5/single_levels/era5_single_pan_arctic_m01-02-03-04-05-06-07-08-09-10-11-12_YEAR.nc
```

## NSIDC inputs

Download northern **daily**, not monthly or near-real-time, SIC files. Keep
their original NetCDF bytes: the toolbox reads `cdr_seaice_conc` on the
448 × 304 grid and handles its stored scale/flags. The verified full-year
archive has 13,514 files. No reprojection or conversion to percentages is needed.

GeoTIFFs are provider-supplied **extent** rasters, not TIFF conversions of SIC.
Use the [196-file study checklist](https://raw.githubusercontent.com/wiki/chenyw-insar/VRILE-Structure/assets/G02135-v4-study-files.csv), which gives
each date, provider URL and local path. It matches the completed run's detector
dates minus two days and plus one day; month/day coverage reaches May 31 and
August 29. Keep the `MM_Mmm` directory level. This checklist applies to this
v1.0.0 study input set, not arbitrary changed event catalogues.

Keep the daily extent CSV's header, units and full time series. The two static
files must be the named polar-stereographic north grids. After download, check:

```bash
(
  set -euo pipefail
  cd "$RAW_DIR"
  printf '%s\n' \
    '8197f5d4a7d4d3080fc60a5632adf60df20dce5a8490935f8de28f6322cbc095  nsidc_ancillary/NSIDC0771_CellArea_PS_N25km_v1.1.nc' \
    '5cc42dba4e57e7f55abe448e010100367fb679435024c7fcf37a29d55c29ca92  nsidc_region_masks/NSIDC-0780_SeaIceRegions_PS-N25km_v1.0.nc' | sha256sum -c -
)
```

## ERA5 preparation

Use the CDS **hourly single-level reanalysis** product, selecting only
**00:00 UTC** each day. This is an instantaneous daily sample, not a daily mean.
Choose all calendar days, January–December, separately for each year 1989–2025.

- Region: north 90°, west −180°, south 50°, east 180°.
- Grid: 0.25°; latitude 90 to 50 (161 points), longitude −180 to 179.75 (1440 points).
- Runtime fields: mean sea-level pressure (`msl`, Pa), 10-m u wind (`u10`, m/s),
  and 10-m v wind (`v10`, m/s).
- The original request also included 2-m temperature/dewpoint and six surface
  heat/radiation fields. The [recorded request settings](https://raw.githubusercontent.com/wiki/chenyw-insar/VRILE-Structure/assets/ERA5-request-settings.json)
  list all 11 variables; they distinguish the observed preparation from a new
  three-variable-only download.

Use the CDS download form and its generated API request if needed; follow the
[official account/API instructions](https://cds.climate.copernicus.eu/how-to-api).
Keep acquisition tools separate from the locked runtime environments.

The successful archive was assembled in two ways: twelve monthly requests
concatenated along `valid_time` for 1989, 2002, 2011 and 2025; annual requests for
the other years. CDS ZIP members containing different variable groups were
merged by coordinates and sorted by time. There was no daily averaging or
regridding. The final inputs are real NetCDF files, not ZIP archives renamed
`.nc`, with coordinates `valid_time`, `latitude`, `longitude` and 365 or 366
midnight records per year.

Download each year through the CDS form using these settings. For monthly
requests, select one month at a time and all its valid days. Extract ZIP
responses into separate month folders beneath `$WORK_DIR/downloads/era5/YEAR/`
so repeated member filenames cannot overwrite each other. Keep only the
NetCDF members for that year beneath this directory.

To assemble one year, use the following documented form of the historical
concatenate/merge operations. Set `ERA_YEAR` and repeat for 1989–2025. This is
input-file preparation, not a toolbox scientific stage.

```bash
ERA_YEAR=1989
ERA_INPUT_DIR="$WORK_DIR/downloads/era5/$ERA_YEAR"
ERA_OUTPUT="$RAW_DIR/era5/single_levels/era5_single_pan_arctic_m01-02-03-04-05-06-07-08-09-10-11-12_${ERA_YEAR}.nc"
(
  set -euo pipefail
  conda run --no-capture-output -n "$SCI_ENV" python - "$ERA_YEAR" "$ERA_INPUT_DIR" "$ERA_OUTPUT" <<'PY'
from contextlib import ExitStack
from pathlib import Path
import sys
import numpy as np
import pandas as pd
import xarray as xr

year, folder, target = int(sys.argv[1]), Path(sys.argv[2]), Path(sys.argv[3])
assert 1989 <= year <= 2025
assert not target.exists(), f"Output already exists: {target}"
paths = sorted(folder.rglob("*.nc"))
assert paths, f"No unpacked NetCDF inputs in {folder}"
with ExitStack() as stack:
    groups = {}
    for path in paths:
        ds = stack.enter_context(xr.open_dataset(path))
        assert np.array_equal(ds.latitude, np.arange(90, 49.99, -0.25))
        assert np.array_equal(ds.longitude, np.arange(-180, 180, 0.25))
        groups.setdefault(tuple(sorted(ds.data_vars)), []).append(ds)
    streams = [xr.concat(parts, dim="valid_time", data_vars="all",
                         coords="minimal", compat="override", join="outer")
               .sortby("valid_time") for parts in groups.values()]
    expected = pd.date_range(f"{year}-01-01", f"{year}-12-31").values
    assert all(np.array_equal(ds.valid_time.values, expected) for ds in streams), "Missing or duplicate days/times"
    annual = xr.merge(streams, compat="override", join="outer").sortby("valid_time")
    for name, units in [("msl", "Pa"), ("u10", "m s**-1"), ("v10", "m s**-1")]:
        assert annual[name].dims == ("valid_time", "latitude", "longitude")
        assert annual[name].attrs.get("units") == units
    target.parent.mkdir(parents=True, exist_ok=True)
    encoding = {name: {"zlib": True, "complevel": 4, "shuffle": True}
                for name in annual.data_vars}
    annual.to_netcdf(target, mode="w", encoding=encoding)
print(target)
PY
)
```

Place only one annual `.nc` for each year directly in `era5/single_levels/`;
keep intermediate downloads elsewhere. A preflight pass is not proof of complete
daily coverage.

Next: [Your first run](https://github.com/chenyw-insar/VRILE-Structure/wiki/Your-first-run).
