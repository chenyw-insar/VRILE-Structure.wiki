# Your first run

Open WSL/Linux Bash. Use your installation, RAW path and environment names:

```bash
WORK_DIR="$HOME/vrile"
PACKAGE_DIR="$WORK_DIR/software/VRILE-Structure-v1.0.0"
RAW_DIR="$WORK_DIR/data/raw"
RUN_DIR="$WORK_DIR/runs/run01"
SCI_ENV=vrile
GMT_ENV=gmt
cd "$PACKAGE_DIR"
```

`RUN_DIR` must be new or empty, outside RAW and the source-code paths. Preserve
previous runs and choose another name for each fresh attempt.

## Run

Paste this block once. It creates a unique exit receipt beside the run directory,
then starts generation only if the package and receipt setup succeed.

```bash
(
  cd "$PACKAGE_DIR" || exit 1
  mkdir -p "$(dirname "$RUN_DIR")" || exit 1
  RECEIPT=$(mktemp "${RUN_DIR}.exit.XXXXXX.txt") || exit 1
  printf 'Exit receipt: %s\n' "$RECEIPT"
  ./run_all.sh --science-env "$SCI_ENV" --gmt-env "$GMT_ENV" --raw_dir "$RAW_DIR" --run_dir "$RUN_DIR"
  RUN_ALL_EXIT=$?
  printf 'RUN_ALL_EXIT=%s\n' "$RUN_ALL_EXIT" | tee "$RECEIPT"
  exit "$RUN_ALL_EXIT"
)
```

The stages run in order: event catalogues → atmospheric diagnostics and two
floor015 branches → components and cross-scale analysis → final figures.
Stage 2 can be slow. Keep the computer awake and the terminal session alive.

`--workers N` defaults to 12 for configurable routes. The two floor015 branches
use **four processes** regardless of that setting; it is not a global process
limit.

For an optional input/environment check first, add `--preflight-only` to the
`run_all.sh` command. It initializes the run and reads RAW, but produces no
science or figures. After it succeeds, use the command above with the same paths
and settings.

## Check progress and completion

In another Bash terminal, set `PACKAGE_DIR` and `RUN_DIR` to the same paths:

```bash
PACKAGE_DIR="$HOME/vrile/software/VRILE-Structure-v1.0.0"
RUN_DIR="$HOME/vrile/runs/run01"
cd "$PACKAGE_DIR"
./run_all.sh --status --run_dir "$RUN_DIR"
ls -lt "$RUN_DIR/logs"
```

Read the relevant log, for example after floor015 begins:

```bash
tail -n 30 "$RUN_DIR/logs/30_floor015_run1.log"
```

A completed run has `RUN_ALL_EXIT=0` in its receipt,
`RAW_TO_FINAL_GENERATION=PASS` in the final terminal output, and all nine
checkpoints marked `PASS_RECORDED`. Status shows saved checkpoints, not process
health; its own exit code does not establish success.

There is no automatic resume after interrupted science. Keep the run and its
logs for diagnosis rather than starting a second runner against it.

Next: [Results and figures](https://github.com/chenyw-insar/VRILE-Structure/wiki/Results-and-figures).
