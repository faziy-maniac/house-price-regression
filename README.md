# House Price Prediction – Pune

## Project Overview
This project uses Machine Learning to predict flat prices in Pune based on property-related features.

The dataset contains 3,200 synthetic flat sale records across 16 localities in Pune.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Machine Learning Models
Three models were developed and compared:

1. Mean Baseline Model
2. Linear Regression
3. Random Forest Regressor

## Model Evaluation

The models were evaluated using MAE, RMSE and R² score.

| Model | MAE (Lakh) | RMSE (Lakh) | R² Score |
|---|---:|---:|---:|
| Baseline | 33.93 | 43.74 | -0.000 |
| Linear Regression | 9.34 | 12.91 | 0.913 |
| Random Forest | 7.24 | 9.85 | 0.949 |

## Cross-Validation Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 9.21 | 12.95 | 0.917 |
| Random Forest | 7.78 | 11.54 | 0.934 |

## Feature Importance
The Random Forest model was used to identify important features influencing house prices.

The analysis includes property-related features, feature importance visualization, predicted vs actual price visualization, and the largest prediction errors.

## Conclusion
The Random Forest Regressor performed best among the three models, achieving an R² score of 0.949 and an MAE of ₹7.24 lakh on the test dataset.

This model provides useful price estimates, although individual predictions may still have significant errors. Therefore, predictions should be treated as estimates rather than exact property valuations.

## Project Files
- `regression_starter.ipynb` – Jupyter Notebook containing data preprocessing, model training, evaluation and visualizations.
