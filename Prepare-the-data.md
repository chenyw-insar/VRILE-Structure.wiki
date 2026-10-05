# Prepare the data

Prepare the **1989–2025** study inputs below. Use full calendar years of SIC
and ERA5, as in the completed study run: preflight checks alone do not prove
that every event-window input is present. v1.0.0 does not bundle RAW data or
downloaders, download missing files, or substitute older results.

## 1. Obtain the required products

| Input | Product and coverage | Official source |
| --- | --- | --- |
| Daily northern extent CSV | G02135 v4; retain the full provider series, including 1989–2025 | [NSIDC Sea Ice Index](https://nsidc.org/data/g02135/versions/4) |
| Daily northern SIC | G02202 v6, `v06r00`; January–December 1989–2025; north 25-km grid | [NSIDC SIC](https://nsidc.org/data/g02202/versions/6) |
| Extent GeoTIFFs | G02135 v4; the 196 dates in the study checklist | [NSIDC Sea Ice Index](https://nsidc.org/data/g02135/versions/4) |
| Cell-area grid | NSIDC-0771 v1; `NSIDC0771_CellArea_PS_N25km_v1.1.nc` | [NSIDC ancillary grids](https://nsidc.org/data/nsidc-0771/versions/1) |
| Regional mask | NSIDC-0780 v1; `NSIDC-0780_SeaIceRegions_PS-N25km_v1.0.nc` | [NSIDC regional masks](https://nsidc.org/data/nsidc-0780/versions/1) |
| Atmospheric fields | ERA5 hourly single levels; 00:00 UTC each day, full years 1989–2025; 50–90°N, all longitudes | [Copernicus CDS](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels) |

Follow the providers' account/access instructions and terms. For CDS API access,
use its [official setup instructions](https://cds.climate.copernicus.eu/how-to-api).
Keep acquisition tools outside the locked runtime environments.

## 2. Arrange the files

In Bash, choose a data directory separate from software and runs:

```bash
WORK_DIR="$HOME/vrile"
RAW_DIR="$WORK_DIR/data/raw"
mkdir -p "$RAW_DIR"
```

Keep original provider filenames. `YEAR` means each year 1989–2025;
`MM_Mmm` is a month folder such as `06_Jun`.

```text
raw/
├── nsidc_sie/N_seaice_extent_daily_v4.0.csv
├── nsidc_sic/YEAR/sic_psn25_YYYYMMDD_*_v06r00.nc
├── nsidc_g02135_geotiff/north/daily/geotiff/YEAR/MM_Mmm/N_YYYYMMDD_extent_v4.0.tif
├── nsidc_ancillary/NSIDC0771_CellArea_PS_N25km_v1.1.nc
├── nsidc_region_masks/NSIDC-0780_SeaIceRegions_PS-N25km_v1.0.nc
└── era5/single_levels/one_annual_file_containing_YEAR.nc
```

### NSIDC checklist

- Download **daily northern CDR SIC**, not monthly or near-real-time products.
  Retain `cdr_seaice_conc` on its original **448 × 304** grid, scale and flags;
  do not reproject or convert it to percentages. Full-year coverage contains
  **13,514** daily files for this period.
- Use the [196-file extent checklist](https://raw.githubusercontent.com/wiki/chenyw-insar/VRILE-Structure/assets/G02135-v4-study-files.csv)
  for the study's GeoTIFF dates, URLs and exact local paths. These are
  provider extent rasters, not conversions of SIC; keep the month folder.
  The checklist covers this study input set, not arbitrary new catalogues.
- Keep the extent CSV's original header, units and full time series.
- Obtain the two exact north 25-km ancillary files named above. Their identities
  are checked automatically; another product version is not a substitute.

### ERA5 checklist

- Select hourly single-level **reanalysis**, **00:00 UTC** every day; no daily
  averaging.
- Request north 90°, west −180°, south 50°, east 180° at **0.25°** resolution.
  The expected grid has 161 latitudes (90 to 50) and 1,440 longitudes
  (−180 to 179.75).
- Required runtime variables: `msl` (Pa), `u10` and `v10` (m/s).
- Supply exactly **one ordinary annual NetCDF per year** directly under
  `era5/single_levels/`; its filename must contain the year. Coordinates are
  `valid_time`, `latitude`, `longitude`, with 365/366 midnight records for the
  full year. Keep downloads and intermediate files elsewhere.

CDS responses may contain multiple NetCDF members or months. Unpack, concatenate
time segments and merge variable groups **before** running VRILE. Renaming a ZIP
to `.nc` is not assembly. See [Advanced data preparation](https://github.com/chenyw-insar/VRILE-Structure/wiki/Advanced-data-preparation)
for the recorded request and assembly procedure; it is not a scientific stage.

## 3. Check before starting science

Use the optional **preflight** command on [Run by Stages](https://github.com/chenyw-insar/VRILE-Structure/wiki/Your-first-run).
It checks directories, environments and selected RAW contracts without starting
science. Resolve missing-file/schema errors first. It is not a full audit of
daily coverage or all downloaded values.

RAW is read-only input to the toolbox. An OS read-only mount is recommended;
a symlink alone does not enforce read-only protection. In normal manual mode,
writable storage produces a warning, not a data modification.

Next: [Run by Stages](https://github.com/chenyw-insar/VRILE-Structure/wiki/Your-first-run).
