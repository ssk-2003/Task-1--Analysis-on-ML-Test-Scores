# Task 1 - Analysis on ML Test Scores

This folder contains a simple analysis of ML test scores (out of 7) across three batches.

## Files

- `scores_data.csv` - Input dataset
- `Task1_ML_Test_Scores_Analysis.ipynb` - Notebook with cleaning, summary tables, plots, and insights

## How to run

1. Open `Task1_ML_Test_Scores_Analysis.ipynb` in Jupyter / VS Code.
2. Run **Run All**.
3. The section **"Final output (simple)"** shows the main outputs.

## Key findings (from the provided dataset)

- **Batches present:** `AI_ELITE_4`, `AI_ELITE_6`, `AI_ELITE_7`
- **Best batch (highest average score):** `AI_ELITE_7` (mean ≈ **5.06**)
- **Weakest batch (lowest average score):** `AI_ELITE_4` (mean ≈ **3.79**)
- **Most variable batch (highest spread):** `AI_ELITE_6` (std ≈ **1.64**)
- **At-risk students (score <= 2):** highest in `AI_ELITE_4` (≈ **18.8%**)

## Outputs included in the notebook

- Batch-wise summary table (count, mean, median, std, quartiles)
- Threshold percentages (>=4, >=5, >=6, 7/7, and <=2)
- Score distribution counts (0..7)
- Boxplot and score countplot
