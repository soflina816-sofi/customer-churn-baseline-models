# Task 03 — Train and evaluate baseline models

Simulated customer churn project for the Swynex Technologies Data Science Internship.

## Files
- baseline-models.ipynb: executed notebook with input checks, group split, models and evaluation.
- practice-data.csv: supplied original data; data-dictionary.csv: field descriptions.
- metrics.csv: held-out accuracy, precision, recall and F1 for both models.
- validation-template.csv: supplied template; validation-results.csv: three executed checks.

## Reproduce
Install Python 3, Jupyter, pandas and scikit-learn. Open a terminal in this folder, run `jupyter notebook`, open the notebook and run all cells. The notebook reads the CSV from the current directory and writes metrics and validation results there. No external data or accounts are needed.

## Workflow and decisions
Read the supplied CSV, validate required fields, split by customer ID (25% of unique IDs held out, seed 42), then fit scaling and one-hot encoding on training data only. Train a most-frequent-class baseline and logistic regression; evaluate on the same holdout. Exclude customer_id as a predictor. Churn=1 is the positive class. No missing values are silently imputed. The notebook records the original-to-output workflow and validation evidence.

## Results and limitations
Both models achieved 0.775 accuracy and zero positive-class recall and F1 on this holdout. Neither detected churners here; accuracy alone is misleading. The dataset has 160 rows but only eight distinct customer IDs. Group splitting prevents the same ID appearing in both sets, but the small number of groups makes the estimate unstable; the split is not stratified. No tuning was performed. These fictional results do not establish real-world performance.
