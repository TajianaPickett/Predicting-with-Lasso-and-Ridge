# Predicting-with-Lasso-and-Ridge
Compares Linear, Ridge, and Lasso regression with tree-based models (CatBoost, XGBoost, LightGBM) for predicting home prices in Ames, Iowa and New York City. Ridge cut RMSE 33% on Ames, where linear regression overfit, but the best Lasso trailed CatBoost by 37% on NYC, where prices depend heavily on location.
# Predicting Home Prices: Ridge and Lasso on Ames vs. New York City

Capstone project for CISC 6080, Fordham University (Fall 2026)

This project asks whether Ridge and Lasso improve on standard linear
regression for predicting home prices, and why the answer depends on the
data. Five tree-based models are included as benchmarks.

## Datasets

| | Ames, Iowa | New York City |
|---|---|---|
| Homes after cleaning | 2,793 | 3,852 |
| Features after encoding | 290 | 13 |
| Mean price | $169,116 | $902,537 |
| Source | De Cock (2011) | TODO: add source |

## Results (test set)

| Model | Ames RMSE | Ames R² | NYC RMSE | NYC R² |
|---|---|---|---|---|
| Linear Regression | $35,469 | 0.662 | $465,751 | 0.375 |
| Ridge (tuned) | $23,670 | 0.849 | $408,414 | 0.519 |
| Lasso (tuned) | $24,155 | 0.843 | $396,077 | 0.548 |
| Lasso (expanded features) | $17,698 | 0.916 | – | – |
| CatBoost (tuned) | $16,777 | 0.924 | $289,751 | 0.758 |

NYC Ridge and Lasso use log price with squared and interaction terms. The
basic Ames models use price with no added terms, so the setups are not
identical.

## Key findings

- **Ames:** With 290 features, linear regression overfit. Ridge cut test
  RMSE by 33%, and Lasso with expanded features came within 5.5% of tuned
  CatBoost.
- **NYC:** The best Lasso model was still 37% behind CatBoost. Prices depend
  heavily on location, which linear models struggle to capture.
- **Takeaway:** Regularization reduces overfitting, but it can't fix a model
  whose form doesn't match the data.

## Methods

- Price outliers removed with the IQR rule
- 80/20 train/test split and 5-fold cross-validation
- Ridge and Lasso tuned with GridSearchCV
- Tree models tuned with RandomizedSearchCV
- Evaluated with RMSE, MAE, and R²

## How to run

1. Open a notebook in Google Colab.
2. Upload its dataset to the Files panel.
3. Run all cells. The tuning cells can be slow.

## Author

Tajiana Pickett
