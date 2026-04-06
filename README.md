# Individual-homework-3
# Individual Homework 3 - Disparate Impact Audit

## Purpose of the analysis
This notebook continues from the cleaned COMPAS dataframe created in Homework 1 and the replacement model pipeline from Homework 2.

The purpose of the analysis is to conduct a disparate impact audit of the COMPAS replacement model using:
- AIR (Adverse Impact Ratio)
- ME (Marginal Effect)
- SMD (Standardized Mean Difference)
- intersectional subgroup analysis
- FPR and FNR disparity testing
- a publication-quality figure
- a compliance memo

## Model used
The audit uses the Lecture 02 replacement model:
- **Target:** `two_year_recid`
- **Features:** `age`, `sex`, `race`, `priors_count`, `c_charge_degree`

The audited model is the **gradient-boosted tree** from the Lecture 02 pipeline.

## Files in this repository
- Individual_homework_01_03__( Complete).ipynb` — notebook containing the Homework 01-03 analysis
- Individual_homework_03 — notebook containing the Homework 03 analysis
- `README.md` — project overview and reproduction instructions

## Workflow covered in the notebook
The notebook includes:
1. rebuilding the Lecture 02 replacement model
2. constructing an audit dataframe from the held-out test set
3. computing AIR and ME for race and sex
4. computing SMD for race and sex
5. attempting package-based comparison using `solas-ai`
6. conducting intersectional subgroup analysis (`race × sex`)
7. computing FPR and FNR disparities by race
8. testing significance with a two-proportion z-test
9. producing a grouped bar chart of FPR and FNR by race
10. writing a 300-word compliance memo

## Assumptions
This notebook assumes the cleaned COMPAS dataframe `df` already exists from Homework 1.

Required columns:
- `age`
- `sex`
- `race`
- `priors_count`
- `c_charge_degree`
- `two_year_recid`

## Python libraries used
- pandas
- numpy
- matplotlib
- scikit-learn
- statsmodels
- scipy
- solas-ai

## How to reproduce the results
1. Open the notebook after creating the cleaned dataframe `df`
2. Install the required packages
3. Run all cells from top to bottom
4. Save the notebook with outputs visible before uploading

Example installation command:

```bash
pip install pandas numpy matplotlib scikit-learn statsmodels scipy jupyter
pip install solas-ai
