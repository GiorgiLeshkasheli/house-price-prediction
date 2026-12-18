# Ames Housing Price Prediction

A learning project exploring and modeling house sale prices with the Ames Housing dataset from Kaggle's House Prices competition.

## Project status

Completed so far:

- Explored the training data, target-price distribution, missingness, outliers, and correlations.
- Investigated unusual sales and compared price against above-ground living area.
- Practiced cleaning missing values, including values that represent absent house features.
- Compared linear regression models using a fixed 80/20 train-validation split.
- Built a scikit-learn pipeline that imputes missing numeric and categorical values, one-hot encodes categorical features, and fits linear regression.

## Model evaluation

Five-fold cross-validation compared linear regression, Ridge regression, Random Forest, and HistGradientBoosting using RMSE on log-transformed sale prices. HistGradientBoosting achieved the lowest mean CV RMSE (**0.1347**, standard deviation **0.0180**). Its Kaggle submission scored **0.12952** on the competition test set. The CV and Kaggle scores come from different data splits, so they should be interpreted separately. These results are development estimates after comparing several models.

## Notebooks

1. `notebooks/01_data_exploration.ipynb` — exploratory analysis of the training data.
2. `notebooks/02_data_cleaning.ipynb` — cleaning experiments and missing-value analysis. This notebook is separate from the preprocessing pipeline used for the reported model score.
3. `notebooks/03_baseline_models.ipynb` — baseline comparisons and the broad-feature model pipeline.

Run the notebooks from the `notebooks` directory in Jupyter. The data files are expected in `data/` and are excluded from Git.

## Setup

Create and activate a virtual environment, then install the project dependencies:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Download the Ames Housing competition files from [Kaggle](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) and place `train.csv` in the `data/` directory. The notebooks currently read `train.csv`. Kaggle account access may be required to download the files.

## Repository contents

- `notebooks/` — project analysis and modeling notebooks.
- `requirements.txt` — Python package versions used in the current environment.
- `.gitignore` — excludes the local virtual environment, dataset, and temporary files.
