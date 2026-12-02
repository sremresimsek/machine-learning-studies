# Machine Learning Studies

**Python · pandas · NumPy · scikit-learn · XGBoost · LightGBM · FastAPI**

I use this repository to keep my machine learning course exercises in one place. I practiced regression, classification, ensemble methods, regularization, preprocessing and model evaluation on different datasets.

I also worked through customer churn and online retail examples and served an SVR model through a local FastAPI application.

## Topics

| Area | Topics |
| --- | --- |
| Regression and classification | Linear, polynomial and logistic regression, KNN, SVM, decision trees |
| Ensemble methods | Random Forest, AdaBoost, Gradient Boosting, XGBoost, LightGBM |
| Regularization | Ridge, Lasso, ElasticNet |
| Preprocessing and evaluation | Scaling, encoding, train/test splits, evaluation metrics, hyperparameter search |
| Model serving | [Diamond Price Prediction](mlops/deploy_1/README.md) |

## Notebooks

### AdaBoost

- [`adaboost/classifier/main.ipynb`](adaboost/classifier/main.ipynb)
- [`adaboost/regressor/main.ipynb`](adaboost/regressor/main.ipynb)

### Decision Trees

- [`decision_trees/classifier/main.ipynb`](decision_trees/classifier/main.ipynb)
- [`decision_trees/regressor/main.ipynb`](decision_trees/regressor/main.ipynb)

### Gradient Boosting

- [`gradient_boosting/classifier/main.ipynb`](gradient_boosting/classifier/main.ipynb)
- [`gradient_boosting/regressor/main.ipynb`](gradient_boosting/regressor/main.ipynb)

### LightGBM

- [`lightgbm/classifier/main.ipynb`](lightgbm/classifier/main.ipynb)
- [`lightgbm/regressor/main.ipynb`](lightgbm/regressor/main.ipynb)

### Linear Regression

- [`linear_regression/mpg_linear_regression/mpg_lr.ipynb`](linear_regression/mpg_linear_regression/mpg_lr.ipynb)
- [`linear_regression/multiple_grades/multiple_linear_regression.ipynb`](linear_regression/multiple_grades/multiple_linear_regression.ipynb)
- [`linear_regression/study_score/simple_linear_regression.ipynb`](linear_regression/study_score/simple_linear_regression.ipynb)
- [`linear_regression/tips_linear_regression/size_linear_regression.ipynb`](linear_regression/tips_linear_regression/size_linear_regression.ipynb)
- [`linear_regression/tips_linear_regression/tips_multiple_linear_regression.ipynb`](linear_regression/tips_linear_regression/tips_multiple_linear_regression.ipynb)

### Logistic Regression / KNN / SVM

- [`logistic_regression/ibm_hr_analytic_employee_attrition&performance/KNN/KNNClassifier/main.ipynb`](logistic_regression/ibm_hr_analytic_employee_attrition&performance/KNN/KNNClassifier/main.ipynb)
- [`logistic_regression/ibm_hr_analytic_employee_attrition&performance/KNN/KNNRegressor/main.ipynb`](logistic_regression/ibm_hr_analytic_employee_attrition&performance/KNN/KNNRegressor/main.ipynb)
- [`logistic_regression/ibm_hr_analytic_employee_attrition&performance/logistic_regression.ipynb`](logistic_regression/ibm_hr_analytic_employee_attrition&performance/logistic_regression.ipynb)
- [`logistic_regression/ibm_hr_analytic_employee_attrition&performance/support_vector_machine.ipynb`](logistic_regression/ibm_hr_analytic_employee_attrition&performance/support_vector_machine.ipynb)
- [`logistic_regression/logistic_regression_advanced/logistic_reg_advanced.ipynb`](logistic_regression/logistic_regression_advanced/logistic_reg_advanced.ipynb)
- [`logistic_regression/logistic_regression_intro/logistic_reg_intro.ipynb`](logistic_regression/logistic_regression_intro/logistic_reg_intro.ipynb)
- [`logistic_regression/logistic_regression_multiclass/logistic_reg_multiclass.ipynb`](logistic_regression/logistic_regression_multiclass/logistic_reg_multiclass.ipynb)

### ML deployment

- [`mlops/deploy_1/main.ipynb`](mlops/deploy_1/main.ipynb)

### Polynomial Regression

- [`polynomial_regression/diamonds_polynomial_regression/diamonds_pl.ipynb`](polynomial_regression/diamonds_polynomial_regression/diamonds_pl.ipynb)
- [`polynomial_regression/mpg_polynomial_regression/mpg_pl.ipynb`](polynomial_regression/mpg_polynomial_regression/mpg_pl.ipynb)
- [`polynomial_regression/polynomial_regression_study/study.ipynb`](polynomial_regression/polynomial_regression_study/study.ipynb)

### Random Forest

- [`random_forest/classifier/main.ipynb`](random_forest/classifier/main.ipynb)
- [`random_forest/regressor/main.ipynb`](random_forest/regressor/main.ipynb)

### Ridge, Lasso & ElasticNet

- [`ridge_lasso_elasticnet/ridge_lasso_elasticnet.ipynb`](ridge_lasso_elasticnet/ridge_lasso_elasticnet.ipynb)

### Scaling methods

- [`scaler_differences/scaler_differences.ipynb`](scaler_differences/scaler_differences.ipynb)

### Applied data studies

- [`studies/online_retail/main.ipynb`](studies/online_retail/main.ipynb)
- [`studies/telco_customer_churn/main.ipynb`](studies/telco_customer_churn/main.ipynb)

### Vehicle data analysis

- [`vehicle_dataset/main.ipynb`](vehicle_dataset/main.ipynb)

### XGBoost

- [`xgboost/classifier/main.ipynb`](xgboost/classifier/main.ipynb)
- [`xgboost/regressor/main.ipynb`](xgboost/regressor/main.ipynb)

## Running the notebooks

1. Create and activate a Python virtual environment.
2. Install the dependencies: `python -m pip install -r requirements-notebooks.txt`.
3. Start Jupyter: `python -m jupyter notebook`.
4. Download the required datasets and place them next to the corresponding notebooks as described in [DATA_SOURCES.md](DATA_SOURCES.md).
5. Run the notebook cells in order.

These are guided learning exercises. Some saved outputs are from earlier runs, so rerun the relevant notebook before comparing model results. Package compatibility may vary. For the local prediction app, see its [README](mlops/deploy_1/README.md).
