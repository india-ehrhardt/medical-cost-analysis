# Medical Cost Analysis and Predictive Modeling

[View the complete Python analysis and predictive modeling notebook](medical_cost_analysis.ipynb)

## Project overview
This project explores how demographic, lifestyle, and geographic characteristics are associated with medical insurance charges and evaluates a multiple linear regression model for predicting charges. The objective is to identify cost patterns, assess predictive performance, and explore whether a simpler model can retain comparable explanatory power.

## Dataset

The `insurance.csv` dataset contains 1,338 records and seven original variables:

- Age
- Sex
- Body mass index (BMI)
- Number of children
- Smoking status
- Geographic region
- Medical insurance charges

No missing values were identified during the initial data quality assessment.

### Data source

The dataset was obtained through the supplementary resources for Murach's Python for Data Science (2nd Edition) as part of undergraduate Business Intelligence coursework at Metropolitan State University of Denver.

The analysis was conducted using Python and Jupyter Notebook in an Anaconda environment.

### Reference

McCoy, S. (2024). *Murach's Python for data science* (2nd ed.). Murach.

[Official textbook and downloadable data resources](https://www.murach.com/shop/murach-s-python-for-data-science-2nd-edition-detail)

### Data availability

The original CSV file is not distributed with this repository because redistribution permissions have not been independently verified.

To reproduce the analysis, obtain `insurance.csv` from the linked textbook resources and place it in the same directory as `medical_cost_analysis.ipynb`.

The notebook retains the original analytical outputs and visualizations for review without requiring access to the dataset.

## Methodology
- Exploratory data analysis and visualization
- BMI categorization and regional comparisons
- Dummy encoding of categorical predictors
- 80/20 train-test split and standardization of numerical predictors using training data
- Multiple linear regression and residual analysis
- Mutual information feature selection using SelectKBest

## Key findings
- Average charges were $32,050 for smokers and $8,434 for non-smokers, a ratio of approximately 3.8.
- The obesity BMI category had the highest average charges ($15,552).
- The southeast had the highest average charges ($14,735) and highest proportion of records with BMI of at least 30 (66.76%).
- Charges generally increased with age, but substantial variation remained within age groups.

## Model performance
| Metric | Result |
|---|---:|
| Training R² | 0.739 |
| Test R² | 0.796 |
| Full model predictors | 8 |
| Five-predictor test R² | 0.795 |

The full model explained approximately 79.6% of the variance in held-out charges for the reported split. Five predictors achieved nearly the same R² in the exploratory feature-selection comparison. Residual patterns indicate that the linear model does not perform equally well across all observations.


## Analytical visualizations

### Medical charges by smoking status

Average medical charges were approximately 3.8 times higher for smokers than non-smokers in the dataset.

![Medical Charges by Smoking Status](charges_by_smoking_status.png)

### Medical charges by age and BMI category

Comparing medical charges across age and BMI categories illustrates how demographic and health-related characteristics are associated with healthcare costs.

![Medical Charges by Age and BMI Category](charges_by_age_and_bmi.png)

### Model performance and feature selection

The exploratory feature selection analysis demonstrated that five predictors achieved nearly the same test R² as the full eight-predictor model, suggesting an opportunity to reduce model complexity. Further validation is required to confirm this result.

![Model Scores by Number of Predictors](model_scores_by_predictors.png)

## Business implications and limitations
The analysis illustrates how cost segmentation and predictive modeling can support exploratory healthcare cost analysis. The observed associations do not establish causality or justify individual clinical or insurance decisions. Feature counts were compared using the test set, so the comparison is exploratory; future work should select features through training-set cross-validation and evaluate the final model on untouched data. Additional error metrics and external validation would be needed before operational use.

## Tools
Python, pandas, Seaborn, Matplotlib, scikit-learn, Jupyter Notebook.

## Running the project
1. Install dependencies: `pip install -r requirements.txt`.
2. Place the authorized `insurance.csv` dataset in the repository root.
3. Open `medical_cost_analysis.ipynb` in Jupyter and run the cells in order.

## Author
India Ehrhardt | BS in Business Intelligence, Metropolitan State University of Denver

Originally developed for CIS 4370 and adapted for a professional analytics portfolio.
