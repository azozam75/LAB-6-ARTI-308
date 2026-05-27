# LAB 6 — Linear Regression

**Student:** Abdulaziz Mohammed Alkhlawi
**ID:** 2240006095
**Course:** ARTI308 — Machine Learning

## Task

Apply the lab's linear-regression workflow to a new dataset (`Ecommerce Customers`) to predict each customer's **yearly amount spent**:

1. Load the dataset.
2. Explore the data (`head`, `info`, `describe`).
3. Basic cleaning if needed.
4. Apply feature engineering (if applicable).
5. Prepare the data for modelling.
6. Train a model (same one used in the lab).
7. Evaluate the model performance.

## Solution

* **Cleaning:** No missing values, no duplicates — dataset is already clean.
* **Features used:** `Avg. Session Length`, `Time on App`, `Time on Website`, `Length of Membership`. The text columns `Email`, `Address`, `Avatar` were dropped because they are identifiers, not predictors.
* **Model:** `LinearRegression` with a 70/30 train/test split (`random_state=101`).

### Results

| Metric | Value |
|--------|-------|
| MAE  | ≈ 7.23 |
| MSE  | ≈ 79.81 |
| RMSE | ≈ 8.93 |
| R²   | ≈ 0.989 |

### Coefficient interpretation

| Feature | Coefficient | Insight |
|---------|------------:|---------|
| Length of Membership | ≈ 61.28 | Largest impact — long-term customers drive yearly spend |
| Time on App          | ≈ 38.59 | Each minute on the **app** is much more valuable than on the website |
| Avg. Session Length  | ≈ 25.98 | Engaged sessions translate to more revenue |
| Time on Website      | ≈ 0.19  | Practically zero — invest engineering effort in the **app**, not the website |

## Files

| File | Description |
|------|-------------|
| `ARTI308 Lab6.ipynb` | Original lab walk-through (USA housing) |
| `lab6_assignment_solution.ipynb` | Linear regression on the Ecommerce Customers dataset |
| `Ecommerce Customers` | Dataset |
| `USA_Housing.csv` | Dataset used in the original lab |
