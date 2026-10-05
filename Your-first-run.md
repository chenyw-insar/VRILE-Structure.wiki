# Run by Stages

For a first run, use **Stage 1 → Stage 2 → Stage 3 → Stage X** below. Check each
stage before starting the next. The optional `run_all.sh` alternative is at the
end of this page; choose **one route**, not both.

## 1. Set paths and environment names

Open a Linux **Bash** terminal and run:

```bash
WORK_DIR="$HOME/vrile"
PACKAGE_DIR="$WORK_DIR/software/VRILE-Structure-v1.0.0"
RAW_DIR="$WORK_DIR/data/raw"
RUN_DIR="$WORK_DIR/runs/run01"
SCI_ENV=vrile
GMT_ENV=gmt
mkdir -p "$WORK_DIR/runs"
cd "$PACKAGE_DIR"
```

Use the environment names you installed. `RUN_DIR` must be new/empty and outside
RAW and the source-code directories. Initialization records paths, environment
names and worker count, and creates an isolated software copy for this run.

Keep the machine awake and the terminal session alive, preferably in a persistent
terminal. Never start concurrent runners for the same run directory.

### Optional preflight before Stage 1

```bash
./run_stage1.sh --preflight-only --run_dir "$RUN_DIR" --raw_dir "$RAW_DIR" \
  --science-env "$SCI_ENV" --gmt-env "$GMT_ENV"
printf 'PREFLIGHT_EXIT=%s\n' "$?"
```

Continue only after exit **0** and `PREFLIGHT_ONLY=PASS;SCIENTIFIC_PIPELINE_EXECUTED=NO`.
Preflight initializes/checks the run but produces no science or figures. Then
start Stage 1 below with the **same** settings.

## 2. Stage 1 — event catalogues

Needs: all RAW inputs and installed environments. Includes pan-Arctic detection,
local objects, the required **M007 corrected catalogue rebuild**, and final
broad/severe/major catalogues.

```bash
./run_stage1.sh --run_dir "$RUN_DIR" --raw_dir "$RAW_DIR" \
  --science-env "$SCI_ENV" --gmt-env "$GMT_ENV"
STAGE1_EXIT=$?
printf 'STAGE1_EXIT=%s\n' "$STAGE1_EXIT" | tee "${RUN_DIR}.stage1.exit.txt"
```

Continue only after exit **0** and `STAGE1_CURRENT_RUN_GENERATION=PASS`.
Tables: `$RUN_DIR/results/reproduce_sie/` and `local_vrile_*` directories.
If it stops, read the terminal error and latest file in `$RUN_DIR/logs/`.

## 3. Stage 2 — atmospheric diagnostics and floor015

Needs: successful Stage 1. Includes the cyclone derivative, two primary
diagnostic runs, 630-row assembly, M010, **two independent floor015 branches**,
and the same-buffer stable-specificity finalizer.

```bash
./run_stage2.sh --run_dir "$RUN_DIR"
STAGE2_EXIT=$?
printf 'STAGE2_EXIT=%s\n' "$STAGE2_EXIT" | tee "${RUN_DIR}.stage2.exit.txt"
```

Continue only after exit **0** and `STAGE2_CURRENT_RUN_GENERATION=PASS`.
Results: `$RUN_DIR/results/stage2_scope_audit/`. Stage 2 may take a long time;
see `30_floor015_run1.log` / `32_floor015_run2.log` in `$RUN_DIR/logs/` once present.

## 4. Stage 3 — spatial structure and cross-scale analysis

Needs: successful Stage 2 **including floor015 and its finalizer**. Includes
component/footprint construction, M021, M022 no-look-ahead checks, sensitivity,
and **M023 X1/X2, matching, normalized contrasts and focal-strength analysis**.

```bash
./run_stage3.sh --run_dir "$RUN_DIR"
STAGE3_EXIT=$?
printf 'STAGE3_EXIT=%s\n' "$STAGE3_EXIT" | tee "${RUN_DIR}.stage3.exit.txt"
```

Continue only after exit **0** and `STAGE3_CURRENT_RUN_GENERATION_THROUGH_M023=PASS`.
Results: `$RUN_DIR/results/m021_corrected_stage3/` and `m023_cross_scale/`.
If it stops, inspect the latest log before doing anything else.

## 5. Stage X — final figures and panels

Needs: successful Stage 3 and the external NSIDC region mask. Stage X builds
fresh presentation inputs from **this run's** scientific outputs, then renders
Figures **2–6 / S1–S4** and clean panels. Figure 1 is excluded.

```bash
./run_stagex.sh --run_dir "$RUN_DIR"
STAGEX_EXIT=$?
printf 'STAGEX_EXIT=%s\n' "$STAGEX_EXIT" | tee "${RUN_DIR}.stagex.exit.txt"
```

Success: exit **0** and `CURRENT_F2_F6_S1_S4_PRESENTATION_GENERATION=PASS`.
Figures: `$RUN_DIR/figures/final/`. For export errors, read
`72_current_scientific_figures.log` / `73_current_figure_structure.log`.

## 6. Progress, completion and stopping

In another Bash terminal, set the same paths:

```bash
PACKAGE_DIR="$HOME/vrile/software/VRILE-Structure-v1.0.0"
RUN_DIR="$HOME/vrile/runs/run01"
cd "$PACKAGE_DIR"
./run_all.sh --status --run_dir "$RUN_DIR"
ls -lt "$RUN_DIR/logs"
```

All nine checkpoints should show `PASS_RECORDED` after Stage X. Status reads
saved checkpoints, not live process health; its own exit code does not prove a
scientific stage succeeded. Keep the four exit receipts and success messages.

You may pause **between successfully completed stages**, then run the next
unstarted stage in a new terminal with the paths above. This is not recovery
of interrupted science. On nonzero exit, stop and preserve the full run, logs
and receipts. Do not reset checkpoints, inject previous outputs, or restart a
started stage. See [Troubleshooting](https://github.com/chenyw-insar/VRILE-Structure/wiki/Troubleshooting).

`--workers N` selects configurable engineering parallelism at initialization
(default **12**). Both floor015 branches use **four processes**, regardless of
that setting; four is not a global process limit. Later stages inherit the
recorded settings. Do not change them halfway through a run.

Required checks are automatic. Ordinary users do not need external validation
references or `run_validate.sh`.

## Optional alternative — run all stages automatically

Use this **instead of** the four manual commands, in a new/empty run directory
(or after successful preflight only). Do not use it after manual science has
started. Set the paths/environment names in section 1; choose a different
`RUN_DIR` if you already used `run01`.

```bash
./run_all.sh --run_dir "$RUN_DIR" --raw_dir "$RAW_DIR" \
  --science-env "$SCI_ENV" --gmt-env "$GMT_ENV"
RUN_ALL_EXIT=$?
printf 'RUN_ALL_EXIT=%s\n' "$RUN_ALL_EXIT" | tee "${RUN_DIR}.all.exit.txt"
```

Success requires exit **0**, `RAW_TO_FINAL_GENERATION=PASS`, and all nine
checkpoints. This command calls Stage 1 → 2 → 3 → X without changing their
science. The `RAW_TO_FINAL_GENERATION` banner belongs to this automatic route;
manual completion uses the four stage banners above.

Next: [Results and figures](https://github.com/chenyw-insar/VRILE-Structure/wiki/Results-and-figures).
