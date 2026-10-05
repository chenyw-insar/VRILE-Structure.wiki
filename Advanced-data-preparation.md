# Advanced data preparation

This page is for **ERA5 input-file preparation**, not a scientific stage or
an automatic downloader. First read [Prepare the data](https://github.com/chenyw-insar/VRILE-Structure/wiki/Prepare-the-data).

## Recorded study request

The [saved request settings](https://raw.githubusercontent.com/wiki/chenyw-insar/VRILE-Structure/assets/ERA5-request-settings.json)
describe the completed study archive: hourly single-level reanalysis, one
00:00 UTC sample per day, north 90°, west −180°, south 50°, east 180°.
Its observed grid is 0.25°; the historical request omitted an explicit grid
field. Use the **current CDS form-generated syntax**, not obsolete API fields.

The recorded request contains 11 variables. Runtime science reads `msl`, `u10`
and `v10`; the other eight document the original acquisition, not additional
runtime requirements. A three-variable-only archive is not the same historical
download and has not been tested here as a new full-study input set.

The successful archive used annual requests for most years. For **1989, 2002,
2011 and 2025**, twelve monthly requests were concatenated along `valid_time`.
Separate variable groups were merged by coordinates and sorted by time.
There was **no daily averaging or regridding**.

## Unpack → assemble → annual RAW

```text
CDS download
→ provider NetCDF members (unpack ZIP responses, if supplied)
→ concatenate month/time segments and merge variable groups
→ one annual NetCDF in raw/era5/single_levels/
→ VRILE Stage 1 → 2 → 3 → X
```

Extract each month's members into a **separate month folder**, so repeated
member filenames cannot overwrite each other. Beneath a given year folder,
keep only the NetCDF members for that year. Do not rename a ZIP to `.nc`.
Keep provider downloads/intermediates outside the final annual RAW directory.

## Assemble one year

The following operation is retained from the existing Wiki's documented
concatenate/merge procedure. It is not a new live-provider or full-year test.
Use it only for inputs with the recorded coordinates, variable groups and
units; a changed provider schema needs inspection, not a bypass.

In Bash, set your paths, science environment name and year:

```bash
WORK_DIR="$HOME/vrile"
RAW_DIR="$WORK_DIR/data/raw"
SCI_ENV=vrile
ERA_YEAR=1989
ERA_INPUT_DIR="$WORK_DIR/downloads/era5/$ERA_YEAR"
ERA_OUTPUT="$RAW_DIR/era5/single_levels/era5_single_pan_arctic_m01-02-03-04-05-06-07-08-09-10-11-12_${ERA_YEAR}.nc"
```

The output must not already exist. Run this only after unpacking that year's
members into `ERA_INPUT_DIR`:

```bash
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

Success prints the annual output path and returns exit 0. Repeat preparation
for each year **1989–2025**. The checks reject missing/duplicate days, a different
grid, required-field dimensions or units. If any check fails, retain the
original downloads and diagnose the schema/coverage issue first.

Place only one annual file per year directly under `era5/single_levels/`.
The year must appear in its filename; duplicate candidates cause a stop.
Input preparation is separate from scientific detection and analysis.

Next: [Run by Stages](https://github.com/chenyw-insar/VRILE-Structure/wiki/Your-first-run).
