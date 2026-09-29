# Troubleshooting

Use the paths and environment names from [Your first run](https://github.com/chenyw-insar/VRILE-Structure/wiki/Your-first-run).
Start with:

```bash
./run_all.sh --status --run_dir "$RUN_DIR"
ls -lt "$RUN_DIR/logs"
```

Read the last 30 lines of the failing command's log. If initialization failed,
keep the terminal error; a log directory may not yet exist.

### Conda environment not found

```bash
command -v conda
conda env list
```

Check the supplied `--science-env` and `--gmt-env` names. For a lock mismatch,
create separate environments using [Installation](https://github.com/chenyw-insar/VRILE-Structure/wiki/Installation); avoid upgrading
the pinned dependencies in place.

### PyMuPDF or plotting runtime mismatch

```bash
conda run -n "$GMT_ENV" gmt --version
conda run -n "$GMT_ENV" gs --version
bash scripts/runner/setup_plotting_runtime.sh --gmt-env "$GMT_ENV"
```

Use the Installation page's `--create` command for a missing plotting venv.
An existing mismatching venv needs diagnosis, not an arbitrary package upgrade.
For export errors, read `72_current_scientific_figures.log` and
`73_current_figure_structure.log` if present.

### RAW file missing

```bash
ls "$RAW_DIR"
ls "$RUN_DIR/validation"
```

Check the named file/year against [Prepare the data](https://github.com/chenyw-insar/VRILE-Structure/wiki/Prepare-the-data), including
the GeoTIFF month directory. Preflight does not check every daily file. An
ancillary hash mismatch usually means the wrong file version or grid.

### Run directory already exists

```bash
ls -la "$RUN_DIR"
./run_all.sh --status --run_dir "$RUN_DIR"
```

Inspect completed results, or diagnose a failed run before choosing a new empty
directory. Successful preflight may be followed by generation in that same run;
already-started science is different. Leave existing checkpoints intact.

### Permission or path problem

```bash
ls -l "$PACKAGE_DIR/run_all.sh"
test -r "$RAW_DIR/nsidc_sie/N_seaice_extent_daily_v4.0.csv"
df -h "$WORK_DIR"
bash "$PACKAGE_DIR/run_all.sh" --help
```

You need read access to RAW and write access to run storage. Use the WSL/Linux
path, not a Windows `C:\...` path. The writable-RAW warning is nonfatal in
manual mode; a symlink alone does not provide OS read-only protection.

### Interrupted or quiet run

The floor015 steps may remain quiet for long periods. Check logs and existing
processes without restarting the command. An interrupted run has no automatic
resume: preserve the directory and exit receipt for diagnosis. An empty receipt
does not mean success.

For help, send the software version, OS, exact command, environment names,
exit receipt, status and the failing log's last lines. Exclude credentials and
RAW data.

Next: [Citation and contact](https://github.com/chenyw-insar/VRILE-Structure/wiki/Citation-and-contact).
