# Does Payroll Buy Wins? MLB Payroll, WAR, and Team Performance

A machine learning analysis of Major League Baseball team payroll, Wins Above Replacement (WAR), winning percentage, and postseason outcomes.

**Authors:** Chris Jones, Muhammad Zaid Maqsood, Tiger Hou

Group project for CISC 5790 Data Mining, Fordham University.

## Overview

This project examines team performance over the most recent ten seasons in the data, 2015 to 2025 excluding the shortened 2020 season. It builds models of team standing and postseason outcomes using annual payroll and WAR, and compares how much of winning percentage is associated with spending versus on-field value.

## Data

The analysis uses 300 team-seasons: 30 teams across 10 seasons (2015-2019 and 2021-2025).

- Financial data (team payroll) extracted from Spotrac (spotrac.com).
- Performance data (WAR and related indicators) extracted from FanGraphs (fangraphs.com).

Input variables are payroll amount, WAR, winning percentage, and indicators for whether a team won its division, appeared in the playoffs, appeared in the World Series, and won the World Series in a given season. The project data file is `data/mlb_finance_data_1.csv`; see `data/README.md` for the column list. A per-team WAR summary table is included as `data/WAR statistics per team (2015-2025).csv`.

## Methods

The notebook (`notebooks/Baseball_Wins_Modeling.ipynb`) carries out the full analysis:

- Data cleaning and feature engineering, including wins in a 162-game season, cost per WAR, cost per win, payroll quartiles, and over-performer and under-performer tags based on payroll and winning percentage medians.
- Descriptive statistics and Pearson correlations between payroll, WAR, and winning percentage, plus playoff appearance rate by payroll quartile.
- Three ordinary least squares regression models of winning percentage: payroll and WAR combined (including a normalized version), WAR only, and payroll only.
- Predicted wins and within-season team rankings from the WAR-only model, compared with actual rankings.
- Four random forest classifiers (500 trees, balanced class weights, random state 42, stratified 75/25 train-test split) using payroll and WAR to classify division winner, playoff appearance, World Series appearance, and World Series winner.

## Results

Correlations with winning percentage were 0.349 for payroll and 0.850 for WAR; payroll and WAR correlated at 0.381.

| OLS model (winning percentage) | R-squared | SSE |
|---|---:|---:|
| Payroll + WAR | 0.723 | 0.518 |
| WAR only | 0.723 | 0.519 |
| Payroll only | 0.122 | 1.644 |

In the combined model, WAR was statistically significant (p < 0.001) and payroll was not (p = 0.382) once WAR was included.

Playoff appearance rate rose across payroll quartiles, from 0.267 in the lowest-spending quartile to 0.581 in the highest-spending quartile.

Random forest test-set results (75 team-seasons):

| Outcome | Accuracy | Positive-class precision | Positive-class recall | Positive-class F1 |
|---|---:|---:|---:|---:|
| Division winner | 0.787 | 0.417 | 0.357 | 0.385 |
| Playoff appearance | 0.800 | 0.750 | 0.667 | 0.706 |
| World Series appearance | 0.920 | 0.333 | 0.200 | 0.250 |
| World Series winner | 0.960 | 0.000 | 0.000 | 0.000 |

WAR carried the larger feature importance in each forest, ranging from 0.587 to 0.689 across the four outcomes.

## Interpretation

WAR, which summarizes realized on-field player value, accounts for most of the variation in winning percentage in these models, while payroll on its own accounts for much less and adds little once WAR is included. At the same time, the highest-spending teams reached the playoffs at more than twice the rate of the lowest-spending teams, so spending is associated with postseason access even though it does not explain winning percentage beyond WAR. The efficiency measures in the notebook highlight teams that combined below-median payroll with above-median winning percentage in a season.

## Running the notebook

Install the dependencies and run the notebook from the `notebooks/` folder so the relative data path resolves:

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook Baseball_Wins_Modeling.ipynb
```

The notebook reads `../data/mlb_finance_data_1.csv` and writes a predicted-versus-actual wins table to `Predicted_Actual_FullList.csv` in the notebook folder when run.

## Repository structure

- `notebooks/Baseball_Wins_Modeling.ipynb` - the project notebook with stored outputs.
- `data/mlb_finance_data_1.csv` - team-season payroll, WAR, winning percentage, and postseason indicators.
- `data/WAR statistics per team (2015-2025).csv` - per-team WAR summary statistics.
- `data/README.md` - data sources and column descriptions.
- `requirements.txt` - Python dependencies.

## References

- Spotrac, MLB team payroll data. https://www.spotrac.com
- FanGraphs, team WAR and performance data. https://www.fangraphs.com

## Authorship and contributions

This was a group project by Chris Jones, Muhammad Zaid Maqsood, and Tiger Hou, as documented in the original report. This repository is prepared and maintained by Muhammad Zaid Maqsood. The original report does not separate individual contributions, so no individual roles are claimed here.
