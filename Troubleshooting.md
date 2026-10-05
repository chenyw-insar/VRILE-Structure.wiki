# Troubleshooting

In Linux Bash, set your actual paths/environment names:

```bash
WORK_DIR="$HOME/vrile"
PACKAGE_DIR="$WORK_DIR/software/VRILE-Structure-v1.0.0"
RAW_DIR="$WORK_DIR/data/raw"
RUN_DIR="$WORK_DIR/runs/run01"
SCI_ENV=vrile
GMT_ENV=gmt
cd "$PACKAGE_DIR"
./run_all.sh --status --run_dir "$RUN_DIR"
ls -lt "$RUN_DIR/logs"
```

Read the failing log's last 30 lines; if no logs exist, keep the terminal error.

## Environment missing or lock mismatch

```bash
command -v conda
conda env list
```

Check `--science-env` / `--gmt-env`. For lock mismatches, create new environments
using [Installation](https://github.com/chenyw-insar/VRILE-Structure/wiki/Installation), not in-place upgrades.

## Missing RAW, year or ancillary file

```bash
ls "$RAW_DIR"
ls "$RUN_DIR/validation"
```

Follow [Prepare the data](https://github.com/chenyw-insar/VRILE-Structure/wiki/Prepare-the-data): check the year, GeoTIFF month folder and annual ERA5 layout.
Ancillary mismatches usually mean wrong versions/grids; do not bypass checks.
Preflight does not prove complete daily coverage.

## Existing run or interrupted stage

```bash
ls -la "$RUN_DIR"
./run_all.sh --status --run_dir "$RUN_DIR"
```

After successful preflight, start Stage 1 there. After a successful stage,
run the next **unstarted** stage. Interrupted/failed science has no automatic
recovery: preserve the run and receipts, diagnose, then choose a fresh run path.
Do not delete checkpoints or insert previous results.

## Plotting dependency or export failure

```bash
conda run -n "$GMT_ENV" gmt --version
conda run -n "$GMT_ENV" gs --version
bash scripts/runner/setup_plotting_runtime.sh --gmt-env "$GMT_ENV"
```

For a missing venv, use Installation's `--create` command. Do not overwrite a
mismatching venv. Read
`72_current_scientific_figures.log` / `73_current_figure_structure.log` if present.

## Permission or path error

```bash
test -r "$RAW_DIR/nsidc_sie/N_seaice_extent_daily_v4.0.csv"
df -h "$WORK_DIR"
bash "$PACKAGE_DIR/run_stage1.sh" --help
```

Ensure readable RAW and writable run storage.
Use `bash script.sh` if execute permission is missing. Writable-RAW warnings are
nonfatal in manual mode; symlinks are not read-only protection. Strict
`--require-readonly-raw` needs a read-only mount.

## Quiet floor015 run

```bash
tail -n 30 "$RUN_DIR/logs/30_floor015_run1.log"
ps -eo pid,etime,args | grep '[s]tage2_robustness_floor015_downstream.py'
```

For branch 2, read `32_floor015_run2.log`. Quiet logs do not imply failure;
process presence does not prove success. Do not start another runner. Check the
stage exit and completion signal.

For help, send the version, OS, exact command, environment names, stage exit
receipt, status and failing log tail. Do not include credentials or RAW files.

Next: [Citation and contact](https://github.com/chenyw-insar/VRILE-Structure/wiki/Citation-and-contact).
