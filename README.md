# Machine-Learning-based-prediction-of-flood
Flood prediction using Machine Learning | Python, Pandas, Scikit-learn, XGBoost, Matplotlib | AI + Civil Engineering

## Model Performance & Results

Multiple regression algorithms were implemented and evaluated to identify an effective approach for flood prediction.

### Model Comparison

| Model | RMSE | R² Score |
|---|---:|---:|
| Linear Regression | 0.020080 | 0.844877 |
| Random Forest Regressor | 0.037574 | 0.456845 |
| XGBoost Regressor | 0.024867 | 0.762095 |
| **Polynomial Ridge Regression** | **0.020045** | **0.845415** |

### Best Performing Model: Polynomial Ridge Regression

Polynomial Ridge Regression achieved the best performance among the evaluated models.

**Final Evaluation Metrics:**
- **RMSE:** 0.020045
- **R² Score:** 0.845415

### Key Observations

- Linear Regression provided a strong baseline, outperforming both Random Forest and XGBoost in the initial evaluation.
- Random Forest showed comparatively weaker predictive performance on the dataset.
- Polynomial Ridge Regression delivered a slight improvement over ordinary Linear Regression.
- Polynomial feature transformation helped capture additional nonlinear relationships and feature interactions.
- Ridge regularization helped control model complexity while incorporating polynomial features.

### Conclusion

Polynomial Ridge Regression was selected as the best-performing model based on the evaluated metrics. Its slightly lower RMSE and higher R² score indicate an improvement over the baseline Linear Regression model.

This experiment demonstrates the potential of combining polynomial feature engineering and regularization to improve machine learning performance in flood prediction.

*Note: These results should be interpreted alongside the validation and independent test-set evaluations to assess the model's generalization performance.*
