# House Price Prediction Using XGBoost Regressor
**Author:** Sohely Das | The Manhattan Project — Data Science Masterclass | Project 4

## Problem statement
Estimate historical King County residential sale prices using structural quality, dimensions, temporal attributes, geography and neighborhood benchmarks.

## Methodology
Data inspection and EDA; temporal and renovation features; redundant size-feature detection; ZIP encoding, imputation and scaling; property-ID-grouped development, validation, and test splits; baseline XGBoost and randomized search with grouped CV; validation-based selection and held-out MAE, MSE, RMSE, MAPE, and R²; residual and price-tier diagnostics; gain-based feature importance; reusable sample inference.

## Results
| Model | MAE (USD) | RMSE (USD) | MAPE (%) | R² |
|---|---:|---:|---:|---:|
| Tuned XGBoost | 64,946.42 | 121,609.27 | 12.22 | 0.8895 |
| Baseline XGBoost | 67,728.13 | 128,091.01 | 12.49 | 0.8774 |
| Training median baseline | 220,735.32 | 377,240.42 | 41.97 | -0.0637 |

## Key findings
- Original records: 21,613; cleaned: 21,613; development/validation/test: 12,970/4,325/4,318.
- Selected model by validation RMSE: Tuned XGBoost.
- Test MAE: USD 64,946.42; RMSE: USD 121,609.27; MAPE: 12.22%; R²: 0.8895.
- Property area identity rate: 100.00%; redundant above-ground area removed.
- Top XGBoost predictors: num__grade, num__waterfront, num__sqft_living, cat__zipcode_98023, num__lat.
- Illustrative sample prediction: USD 525,328.12.


## Recommendations and limitations
Investigate high-error segments and use recent, verified market transactions. Do not interpret feature rankings as causal. The historical grouped holdout does not establish future-market performance; model estimates are not certified appraisals.

## How to run
Open House_Price_XGBoost_Regressor.ipynb in Google Colab, upload kc_house_data.csv, and run all cells. The notebook creates its own README and results.

## Author
Sohely Das, B.Tech CSE, Government College of Engineering and Ceramic Technology, Kolkata.
GitHub: https://github.com/SohelyDas
