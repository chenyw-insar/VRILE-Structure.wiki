# Results and figures

All paths below are inside your run directory:

```bash
RUN_DIR="$HOME/vrile/runs/run01"
ls "$RUN_DIR/results"
ls "$RUN_DIR/figures/final"
ls "$RUN_DIR/logs"
```

## Figures

For Figure 3, open:

```text
figures/final/Figure_3/figures/Figure_3.pdf
figures/final/Figure_3/panels/Figure_3/
```

Replace `3` with `2`, `4`, `5`, `6`, `S1`, `S2`, `S3` or `S4` for the other
figures. Whole figures and clean panels have vector PDF/SVG and 600 dpi PNG
exports. Panel files end in `_clean`; lettering is added only to assembled
figures. Figure 1 is not generated.

## Scientific tables

Start with these files under `results/`:

| File | Contents |
| --- | --- |
| `reproduce_sie/vrile_events_unique_both_jja_5p.csv` | Pan-Arctic events |
| `local_vrile_enhanced/unique_local_events.csv` | Broad local events |
| `local_vrile_severe/severe_unique_local_events.csv` | Severe events |
| `local_vrile_major_severe/major_severe_events_union.csv` | Major events; `major_severe` means major, not a fourth class |
| `stage2_scope_audit/run1/scope_completion/corrected_stage2_region_evidence_summary.csv` | Regional atmospheric diagnostic summary |
| `stage2_scope_audit/stable_spatial_specificity_claim_gate.csv` | Final stable-specificity assessment |
| `m021_corrected_stage3/products/panarctic_event_overlap_summary.csv` | Pan-Arctic spatial decomposition and overlap |
| `m023_cross_scale/CROSS_SCALE_CORRESPONDENCE_EVENT_MAP.csv` | X1/X2 event correspondence |
| `m023_cross_scale/D4D_DOMAIN_NORMALIZATION_SUMMARY.csv` | Opportunity-normalized contrasts |

The author's completed study run produced 99 pan-Arctic events and
9530 / 2427 / 554 broad / severe / major events. These counts describe that
input set, not arbitrary replacement data.

Logs are in `logs/`; final figure-export checks are in
`logs/73_current_figure_structure.log`. Keep the complete run, including its
intermediates and checkpoints. To redraw from saved inputs, see the package's
`PLOTTING.md`.

Next: [Troubleshooting](https://github.com/chenyw-insar/VRILE-Structure/wiki/Troubleshooting), or [Citation and contact](https://github.com/chenyw-insar/VRILE-Structure/wiki/Citation-and-contact).
