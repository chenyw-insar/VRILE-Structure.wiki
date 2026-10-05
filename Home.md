# VRILE-Structure

VRILE-Structure v1.0.0 detects very rapid sea-ice loss events and analyses
their regional atmospheric conditions and spatial structure. The study workflow
covers **1989–2025** and produces scientific tables, Figures **2–6 / S1–S4**,
and independent clean panels. Figure 1 is a separate Methods flowchart.

## Start here

1. [Install](https://github.com/chenyw-insar/VRILE-Structure/wiki/Installation) the software and its environments.
2. [Prepare the data](https://github.com/chenyw-insar/VRILE-Structure/wiki/Prepare-the-data) from NSIDC and ERA5.
3. [Run by Stages](https://github.com/chenyw-insar/VRILE-Structure/wiki/Your-first-run): Stage 1 → 2 → 3 → X, checking each stage before continuing.
4. [Find your results and figures](https://github.com/chenyw-insar/VRILE-Structure/wiki/Results-and-figures).

The manual route is recommended for a first run. The same running tutorial
ends with the optional `run_all.sh` route, which runs those four stages for you.
Choose one route for a new run.

## Before you start

Use Linux on x86-64 with Bash and Conda. Allow at least **300 GiB** of run
space in addition to RAW storage. Keep the computer awake and use a persistent
terminal session: this is a long CPU/disk workload, not a quick example.

RAW data are not bundled. Required checks run within the workflow; ordinary
users do not need external reference-validation files or a separate validation
command. This Wiki describes the named **v1.0.0 Release attachment**, not a
development checkout.

[Troubleshooting](https://github.com/chenyw-insar/VRILE-Structure/wiki/Troubleshooting) · [Citation and contact](https://github.com/chenyw-insar/VRILE-Structure/wiki/Citation-and-contact)
