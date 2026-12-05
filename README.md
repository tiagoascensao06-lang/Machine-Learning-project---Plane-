# Machine Learning I — Group 12 Project

**The Guild of Gentle Landings** (BSc Data Science, NOVA IMS, 2026–27).

Binary classification of US aviation accidents (2008–2023) to predict whether an accident is fatal (`fatal = 1`) using only information available one hour after the event, evaluated by **F1 score on class 1**.

## Repository Layout

- `ML12_NB0_EDA.ipynb` — Exploratory data analysis on `learn.csv` and `predict.csv` (no data modification or modelling).
- `ML12_NB1_MAIN.ipynb` — Leak-free split, stateless cleaning rules, inside-fold preprocessing, feature engineering, multi-method feature selection, model comparison, hyperparameter tuning, threshold optimisation, and single test-set evaluation.
- `ML12_NB9_FINAL.ipynb` — Reproducible deployment notebook fitted on all of `learn.csv` (`GradientBoostingClassifier`, threshold `0.29`), writing `ML12_predictions.csv`.
- `learn.csv`, `predict.csv` — Original datasets in the same directory as the notebooks (no absolute paths).
- `reference/` — Original course starter notebook, sample submission (`sampred.csv`), and `data_dictionary.md`.
- `archive/` — Earlier exploratory and preprocessing drafts from team members.

## Running the Notebooks

Open the repository root in VS Code and run each notebook top-to-bottom (`Run All`):

1. `ML12_NB0_EDA.ipynb`
2. `ML12_NB1_MAIN.ipynb`
3. `ML12_NB9_FINAL.ipynb` (generates `ML12_predictions.csv`)

Dependencies: `python >= 3.12`, `numpy`, `pandas`, `scipy`, `matplotlib`, `seaborn`, `scikit-learn >= 1.8`.
