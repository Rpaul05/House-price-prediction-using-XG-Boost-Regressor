# House Price Prediction using XGBoost Regressor

Estimating house prices in King County, Washington (Seattle area) with a tuned XGBoost model, using 21,613 sales from 2014–2015.

## Results (4,324 unseen sales)

| Model | R² | MAE | RMSE | MAPE |
|---|---|---|---|---|
| Linear regression | 0.850 | $82,134 | $144,836 | 15.0% |
| XGBoost (default) | 0.901 | $65,485 | $117,725 | 12.0% |
| **XGBoost (tuned)** | **0.905** | **$63,016** | **$115,286** | **11.7%** |

- **58%** of estimates are within 10% of the sale price, and **84%** are within 20%
- **Main price drivers:** living area, zip code, grade and coordinates
- **Known weakness:** homes above $1 million are underestimated by about 7%

![Evaluation](images/evaluation.png)
![Location](images/location.png)
![Feature importance](images/feature_importance.png)

## Workflow

1. **Quality checks** – a 33-bedroom typing error fixed, resold homes identified
2. **EDA** – price against size, quality, view, location and neighbourhood
3. **Train/test split** – 80/20, grouped by house so a resold home is never on both sides
4. **Feature engineering** – age, renovation, sale date, size relative to neighbours, target-encoded zip code
5. **Training** – default XGBoost against linear regression
6. **Tuning** – randomised search over eight parameters
7. **Evaluation** – R², MAE, RMSE, MAPE and error by price band
8. **Inference** – `predict_house_price()` for a single home

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/house_price_xgboost.ipynb
```

**Tech stack:** Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, XGBoost
