# Machine Learning-Based Models for Predicting the Population Dynamics of *Anastrepha fraterculus* in Apple Orchards of Southern Brazil

Analysis code and de-identified dataset for the manuscript **NENT-D-26-00288**, under review at *Neotropical Entomology*. The release corresponding to the submitted revision is tagged **v1.0**.

## Contents

| Path | Description |
|---|---|
| `modeling_pipeline.ipynb` | Complete, seeded, end-to-end analysis notebook (R kernel). Reproduces every table and figure in the manuscript. |
| `analysis_dataset.csv` | De-identified analysis dataset: one row per monitoring date, with the FTD index, INMET station A880 climatic variables, the sampling interval, the number of valid traps, and two binary operational variables. Its derivation from the original per-trap monitoring spreadsheet is described in the manuscript (Methods); the per-trap capture counts are commercially owned and are **not** redistributed. |

## Requirements

- R ≥ 4.6.1 with a Jupyter R kernel (`IRkernel`), or run the cells in RStudio.
- All required packages are installed automatically by the first code cell (`readxl`, `tidyverse`, `lubridate`, `janitor`, `zoo`, `slider`, `patchwork`, `corrplot`, `scales`, `cluster`, `factoextra`, `dbscan`, `tidymodels`, `rpart`, `rpart.plot`, `ranger`, `xgboost`, `forecast`, and dependencies).

## How to run

1. Keep `analysis_dataset.csv` in the same directory as the notebook (as distributed in this repository).
2. Open `modeling_pipeline.ipynb` and run all cells top to bottom in a fresh R session.

Figures (`.png`) and result tables (`.csv`) are written to the working directory. The final section records `sessionInfo()` and the installed package versions (`pacotes_instalados_pos_revisao.csv`).

## Analysis overview

- **Scenarios:** A1 (exogenous predictors only: weather, trapping effort, management) and A2 (A1 plus FTD lags of 1, 7, 14, 21 observations and moving averages of 3, 7, 14, 21 observations). Object suffixes `_h1`/`_h2` correspond to A1/A2; `safra` denotes the growing season.
- **Models:** Decision Tree (`rpart`), Random Forest (`ranger`) and XGBoost (`xgboost`), via `tidymodels`.
- **Validation:** strictly temporal — expanding season-wise folds for tuning, a held-out block of the last two seasons, and expanding rolling-origin resampling (`initial = 200`, `assess = 50`, `cumulative = TRUE`). Models are compared with Diebold–Mariano and paired Wilcoxon signed-rank tests and benchmarked against a persistence (naive lag-1) baseline.
- **Leakage control:** moving-average predictors are computed on the already lagged series (`zoo::rollmean(lag(ftd, 1), k)`), so observation *i* uses only observations strictly before *i*.
- **Reproducibility:** `set.seed(42)` precedes every step that samples internally, so a fresh run reproduces the reported values.

## Data availability

The raw trap-level records remain with Rasip Agro and are available on request, subject to permission. The derived, de-identified dataset distributed here contains no commercially sensitive or personally identifiable information.

## Citation

Please cite the manuscript once published. Until then, cite this repository:

> Fonseca Pontes Sobreira, A. C.; Louzada Fernandes, D.; Mastrangelo, T. (2026). Machine Learning-Based Models for Predicting the Population Dynamics of *Anastrepha fraterculus* in Apple Orchards of Southern Brazil — analysis code and dataset (v1.0). GitHub. https://github.com/augustocsobreira/anastrepha-ftd-modeling

## License

Code is released under the MIT License (see `LICENSE`). The de-identified dataset `analysis_dataset.csv` is released under CC BY 4.0.
