# IDS_E9_Project repository

# Fatal road accidents in Estonia, 2011-2025

Authors: Kerdo Timak, Arthur Lauk

LTAT.02.002 Introduction to Data Science, University of Tartu, autumn 2026 (project E9)

## Goal
Help the Transport Administration decide where to spend road safety money, by finding which
conditions go together with accidents where someone is killed.

## Data
Road accidents with injuries, published by the Transport Administration on the Estonian open
data portal (`lo_2011_2026.csv`). We use 2011-2025 (22,675 accidents). The old Kaggle copy
`lo_2011_2024.csv` (HW7) is only used for the drunk driver graph.
Source: https://andmed.eesti.ee/datasets/inimkannatanutega-liiklusonnetuste-andmed 

## Files
- `IDS2026_HW10.ipynb` - cleaning, models, results and graphs
- `HW07.ipynb` - business and data understanding
- `lo_2011_2026.csv`, `lo_2011_2024.csv` - data
- `README.md` - this file

## How to repeat
1. Install Python with pandas, numpy, scikit-learn and matplotlib.
2. Put the csv files next to the notebook.
3. Run `IDS2026_HW10.ipynb` from top to bottom.

## Results
Learning on 2011-2021 and testing on 2022-2025 with logistic regression (ROC AUC 0.78), the 10%
riskiest accidents contain over 40% of the fatal ones. The strongest signals are pedestrians,
no safety equipment, trucks, 80-90 km/h and state roads.Learning on 2011-2021 and testing on 2022-2025 with logistic regression (ROC AUC 0.78), the 10%
riskiest accidents contain over 40% of the fatal ones. The strongest signals are pedestrians,
no safety equipment, trucks, 80-90 km/h and state roads.
