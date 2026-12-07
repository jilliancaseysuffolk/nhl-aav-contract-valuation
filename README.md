# nhl-aav-contract-valuation
ISOM 835 Predictive Analytics and Machine Learning Fall 2026 Final Project. 

NHL Player Contract Valuation: Predicting Average Annual Value (AAV)

**Executive Summary**

NHL front offices and player agents operate under a strict hard salary cap where overpaying depth players restricts roster flexibility, while undervaluing emerging talent risks losing key contributors in free agency or arbitration.

This project develops an interpretable machine learning valuation framework to predict a player's Average Annual Value (AAV) using 2024/2025 on-ice performance, player age, and positional context. Across 306 consolidated player contracts signed during the 2025 offseason, a tuned Histogram-Based Gradient Boosting Regressor (HistGradientBoostingRegressor) reduces mean absolute prediction error to $0.856M—outperforming a naïve mean baseline by 56% (and beating an OLS linear benchmark at $1.06M)—while generating empirical prediction intervals to quantify valuation uncertainty across contract tiers.

**Project Objectives**

_**Build a Leakage-Free Valuation Pipeline:**_ Consolidate multi-row player-season records into clean, contract-level player profiles (306 signed players) without target leakage.

_**Benchmark Predictive Accuracy:** _Compare a naïve mean baseline, regularized/linear regression (OLS), and gradient-boosted trees (HistGradientBoostingRegressor) using Mean Absolute Error (MAE).

_**Audit Error Across Roster Archetypes:** _Evaluate model reliability across distinct player segments (depth contracts, veteran discounts, superstar premiums, goaltenders, etc.) to surface where statistical models need front-office judgment.

_**Deliver Decision-Ready Uncertainty Bounds & Explanations:**_ Pair point AAV estimates with empirically calibrated prediction intervals (±$1.21M, 74.19% coverage) and player-level feature attributions to support contract negotiations.

**Dataset & Preprocessing Pipeline**

_**Raw Input:**_ 1,139 raw player-season records merged across box-score performance, demographic/positional attributes, and NHL contract filings.

_**Consolidation & Cleaning:**_ Deduplicated traded/multi-stint player rows and standardized contract-year features into 306 unique signed players from April 17, 2025 and October 7, 2025, (276 skaters across D, C, W, and F positions, plus 30 goaltenders).

**Descriptive Snapshot (n = 306):**

_**Mean AAV:**_ $2.36M ($2,364,604)

_**Mean Age:**_ 26.9 years

_**Mean Games Played (GP):**_ 44.2

_**Mean Production:**_ 6.18 Goals, 10.44 Assists (16.62 Points)

_**Feature Encoding & Split Hygiene:**_ Categorical features (e.g., position) are encoded inside a scikit-learn pipeline (OneHotEncoder) fit strictly on training folds to prevent data leakage.

**Key Results & Model Comparison**

Model / Benchmark | Test MAE | Notes

Naïve Baseline (Mean AAV) | $1.97M | Predicts sample average for all players

OLS Linear Regression | $1.06M | Captures linear production-to-pay scaling

HistGradientBoostingRegressor | $0.856M | 56% error reduction vs. naïve baseline

**Error Analysis & Uncertainty Calibration**

_**Depth Contracts:**_ Lowest absolute error (~$0.44M MAE), making the model highly reliable for bottom-six forward and third-pair defenseman negotiations.

_**Veteran Discounts & Superstar Premiums:**_ Higher variance ($1.11M and $1.27M MAE, respectively), reflecting non-box-score factors such as elite market scarcity, cup contention, locker room presence, franchise value, etc.

_**Goaltenders (n = 30):**_ Higher error ($1.56M MAE) due to exclusion of distinct goalie evaluation metrics such as save percentage, workload, tandem structure, etc.

_**Prediction Intervals:**_ Empirical conformal/quantile bounds yield an average interval width of $2.42M (±$1.21M) with 74.19% empirical coverage.

**Tools & Tech Stack**

_**Environment:**_ Google Colab (Python 3)

_**Data Wrangling:**_ pandas, numpy

_**Modeling & Evaluation:**_ scikit-learn (HistGradientBoostingRegressor, LinearRegression, OneHotEncoder, ColumnTransformer, Pipeline, MAE & slice diagnostics)

_**Visualization:**_ matplotlib, seaborn

**Repository Structure**

├── README.md                                                 # Project overview, methodology, results, and setup guide
├── nhl_aav_valuation.ipynb                                   # End-to-end Google Colab / Jupyter notebook
├── NHL_Player_Contract_Valuation_Executive_Memo.docx         # Executive memo for front-office stakeholders
└── visualizations/                                           # Exported charts and diagnostic plots
    ├── correlation_heatmap.png                               # Feature correlation matrix
    ├── model_comparison_mae.png                              # Baseline vs. OLS vs. HistGradientBoosting MAE
    ├── slice_error_analysis.png                              # MAE breakdown by player archetype / contract tier
    └── prediction_intervals_examples.png                     # Player-level AAV predictions & uncertainty intervals


**Quick Links**

**Repository Notebook:** nhl_aav_valuation.ipynb

_**Executive Memo:**_ NHL_Player_Contract_Valuation_Executive_Memo.docx

_**Visualizations Folder:**_ visualizations/

**How to Run**

Click the Open open nhl_aav_valuation.ipynb.

Upload the raw dataset files when prompted.

Select Runtime → Run all to reproduce data consolidation, exploratory statistics, model training, slice error diagnostics, and visualizations.
