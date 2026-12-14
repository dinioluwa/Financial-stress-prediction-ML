# Financial Stress Prediction Using Machine Learning

Predicting which mobile money customers are likely to experience financial stress in the next 30 days.

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Tools and Technologies](#tools-and-technologies)
- [Methodology](#methodology)
- [Model Performance](#model-performance)
- [Key Findings](#key-findings)
- [Visualizations](#visualizations)
- [Business Recommendations](#business-recommendations)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Project Structure](#project-structure)
- [How to Reproduce the Project](#how-to-reproduce-the-project)
- [Conclusion](#conclusion)

---

## Project Overview

This project explores the use of machine learning to predict customers' likelihood of experiencing financial stress within the next 30 days, using six months of mobile money transaction history.

The objective is to identify early indicators of financial hardship and support financial institutions in providing timely and proactive customer assistance.

**Highlights**

- Best model: **Tuned CatBoost**
- Validation ROC-AUC: **0.878010**
- Validation Log Loss: **0.283446**
- Log Loss reduced by about **32.95%** compared with the baseline

---

## Dataset Description

| Dataset | Customer Records | Original Columns |
|---|---|---|
| Training dataset | 40,000 | 184 |
| Testing dataset | 30,000 | 183 |

The datasets contain customer demographics, account balances, earning patterns, customer segments and mobile money transaction behaviour.

**Target variable:** `liquidity_stress_next_30d`

| Value | Meaning |
|---|---|
| 0 | No financial stress |
| 1 | Financial stress |

Financial stress was observed in 15% of the labelled customer records, indicating an imbalanced target distribution.

---

## Tools and Technologies

- Python
- JupyterLab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- CatBoost

---

## Methodology

The project was conducted in the following stages:

1. **Data Understanding and Exploratory Data Analysis:** examined data quality, customer characteristics, feature distributions, outliers and relationships with the target variable.
2. **Feature Engineering:** created 44 additional features capturing average transaction behaviour and variability over six months, resulting in 226 predictor features.
3. **Data Preparation:** applied an 80:20 stratified training-validation split and appropriate preprocessing for each model.
4. **Model Development:** evaluated a constant-probability baseline, Logistic Regression and CatBoost.
5. **Hyperparameter Tuning:** increased the maximum number of CatBoost training iterations and applied early stopping to identify the best-performing configuration.
6. **Final Predictions:** retrained the selected model using all 40,000 labelled records and generated financial stress probability predictions for 30,000 test customers.

---

## Model Performance

Models were evaluated using Log Loss (lower is better) and ROC-AUC (higher is better) on the validation dataset.

| Model | Log Loss | ROC-AUC |
|---|---|---|
| Baseline | 0.422709 | 0.500000 |
| Logistic Regression | 0.374810 | 0.760085 |
| CatBoost | 0.296951 | 0.868355 |
| **Tuned CatBoost** | **0.283446** | **0.878010** |

The tuned CatBoost model achieved the best performance across both evaluation metrics, reducing Log Loss by approximately 32.95% compared with the baseline.

---

## Key Findings

- Individual numerical features exhibited weak linear correlations with financial stress.
- Customer segment showed the greatest variation in financial stress prevalence among the categorical features examined.
- Monthly average account balances collectively accounted for approximately 24.39% of the tuned model's feature importance.
- Engineered features accounted for approximately 16.61% of total feature importance.
- The mean predicted financial stress probability among test customers was approximately 14.25%.
- A total of 2,182 test customers (7.27%) received predicted probabilities above 50%.

---

## Visualizations

### Feature Importance

![Feature importance](Visualizations/feature_importance.png)

### Predicted Probability Distribution

![Predicted probability distribution](Visualizations/prediction_distribution.png)

---

## Business Recommendations

- Identify potentially vulnerable customers for financial support.
- Investigate account balances and transaction behaviour as potential early indicators of financial hardship.
- Prioritise financial guidance and further assistance for customers with higher estimated risks.
- Continuously monitor model performance and changing customer behaviour.
- Use model predictions to support human decision-making rather than automatically restrict access to financial services.

---

## Limitations

- The labelled dataset exhibited class imbalance.
- The same validation subset was used for model tuning, early stopping and model selection, potentially resulting in optimistic validation performance.
- Actual target values for the testing dataset were unavailable, preventing independent evaluation of the final predictions.
- Feature importance does not establish causal relationships.
- Exploratory risk categories have not been validated as operational thresholds.
- The independent contribution of engineered features to model performance was not assessed.

---

## Future Improvements

- Cross-validation
- Additional temporal features
- Probability calibration
- SHAP analysis
- Fairness assessments
- Independent model validation

---

## Project Structure

```text
Financial Stress/
├── data/
│   └── raw/
│       ├── Train (1).csv
│       ├── Test.csv
│       ├── data_dictionary.csv
│       └── project dictionary.txt
├── notebooks/
│   ├── Financial_Stress_Data_Understanding.ipynb
│   └── Financial_Stress_Model_Development.ipynb
├── models/
│   ├── financial_stress_catboost.cbm
│   ├── model_comparison.csv
│   └── feature_importance.csv
├── submissions/
│   └── financial_stress_submission.csv
├── Visualizations/
│   ├── feature_importance.png
│   └── prediction_distribution.png
└── README.md
```

---

## How to Reproduce the Project

1. Make sure the original datasets are in the `data/raw/` folder.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn catboost jupyterlab
   ```

3. Launch JupyterLab.
4. Open and run the notebooks in this order:
   1. `Financial_Stress_Data_Understanding.ipynb`
   2. `Financial_Stress_Model_Development.ipynb`
5. Run the cells sequentially to reproduce the analysis, model development and final predictions.

The saved CatBoost model can be reused without retraining, provided new data undergoes the same feature engineering and preparation steps.

---

## Conclusion

This project demonstrates the potential of machine learning and mobile money transaction data to support the early identification of customers at risk of financial hardship.

The tuned CatBoost model achieved a validation ROC-AUC of 0.878010 and Log Loss of 0.283446, demonstrating promising predictive performance.

With further validation and responsible implementation, the model could support proactive, data-driven financial assistance strategies.
