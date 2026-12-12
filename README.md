# CS877 Project: Reproducing and Extending a Student-Outcome ML Framework

## Reg No: 582345 | Hafiz Farrukh Ahmad

This repository contains the full code, results, and evidence for the reproduction
and ordinal-modelling extension of Agal (2026).

## How to regenerate every table and figure in the report

1. Open `Project_1(AI&ML)_Final.ipynb` in Google Colab.
2. Runtime -> Restart session -> Run all.
3. Running the notebook top to bottom regenerates, in order:
  - Table 1 (forensic audit of the public artifact) — cells under "Part 1"
  - Table 2 / Figure 1 (reproduction baseline, 8 models) — cells under "Part 2"
  - Figure 2 (confusion matrix), Figure 3 (SHAP), Figure 4 (correlation heatmap)
  - Table 3 (ordinal models, 5-seed) — cell "MULTI-SEED ORDINAL NEURAL NETWORK"
  - Table 4 (2024-2025 method comparison) — cell "PART A/B - OMERF/CNN"
  - Table 5 (cost metrics) — cell "COST METRICS v2"
  - Table 6 (hyperparameter sensitivity) — cell "HYPERPARAMETER SENSITIVITY"
  - Table 7 (fairness) — cells "LightGBM Macro F1 by Category" and "Ordinal NN Macro F1 by Category"

All raw result CSVs are included in `/results`.

## Files
- `Project_1(AI&ML)_Final.ipynb` — complete notebook, all cells, zero errors
- `results/` — all exported CSVs and figures referenced in the report
- `CS877_582345_HafizFarrukhAhmad.pdf` — final Results and Discussion report
