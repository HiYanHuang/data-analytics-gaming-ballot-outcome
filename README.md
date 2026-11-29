# Data Analytics: Gaming Ballot Outcomes

By Yan Huang

A CRISP-DM project that predicts whether a gaming ballot will pass or fail, from county-level demographic, economic, and social characteristics.

## Results

- **Dataset:** 1,287 county records. Target `DEPENDENT VARIABLE`: 1 = Passed, 0 = Failed. 57.4% failed, 42.6% passed.
- **Models compared:** Decision Tree, K-Nearest Neighbors (KNN), Naive Bayes
- **Best model: Decision Tree, Gini, max_depth = 6**
  - Test accuracy: 0.7202
  - Weighted precision / recall / F1: 0.72 / 0.72 / 0.72
  - Train accuracy: 0.8478
- **Other models:** KNN (best K = 7, test accuracy 0.7124); Naive Bayes (test accuracy 0.6010)
- **Top predictors:** Percent White, Size of County, Church Density, Percent Church Members, Unemployment Rate

## What's in the notebook

`gaming-ballot.ipynb` — 92 cells

1. Business Understanding — gaming ballots, voting behavior, who benefits (gaming, real estate, hospitality, local government, investors)
2. Data Understanding — 10 charts: ballot outcome and type, income, Percent White, poverty, unemployment, church membership, gender, age, correlation heatmap
3. Data Preparation — dropped identifiers and leakage variables (FOR, AGAINST, TOTAL CASTE), highly correlated features, missing values, outliers, and 2 new features: Economic Stress Index and Church Density
4. Modeling — 70/30 train/test split; Decision Tree tuning (depth 2–30, Gini vs entropy), KNN tuning (K = 1–30), Naive Bayes tuning, model comparison, ROC curves
5. Evaluation — Decision Tree is the best balance of accuracy, F1, and interpretability; sensitivity analysis and feature discussion

## How to run

1. Get the dataset and place it at `data/gaming-ballot-data-set.xls` — see `data/README.md`. The dataset is **not** included in this repo.
2. Open `gaming-ballot.ipynb` in Jupyter or Google Colab.
3. Run the cells in order.

The data path in the notebook is a relative path (`data/gaming-ballot-data-set.xls`), so it works outside Colab / Google Drive.

## Requirements

- Python 3
- pandas, numpy, matplotlib, seaborn, scikit-learn, openpyxl
- Jupyter / Google Colab

## File

- `gaming-ballot.ipynb` — the full analysis notebook
