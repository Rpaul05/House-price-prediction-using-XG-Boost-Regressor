# 🏡 House Price Prediction using XGBoost Regressor

A machine learning project focused on predicting residential property prices in **King County, Washington (Seattle metropolitan area)** using XGBoost Regression.

The project uses **21,613 housing sales records from 2014–2015** to develop and evaluate regression models, with the objective of improving prediction accuracy through feature engineering and hyperparameter tuning.

---

## 📊 Model Performance

The models were evaluated on **4,324 unseen house sales**.

| Model | R² Score | MAE | RMSE | MAPE |
|---|---:|---:|---:|---:|
| Linear Regression | 0.850 | $82,134 | $144,836 | 15.0% |
| XGBoost (Default) | 0.901 | $65,485 | $117,725 | 12.0% |
| **XGBoost (Tuned)** | **0.905** | **$63,016** | **$115,286** | **11.7%** |

### Key Findings

- **58%** of predictions fall within 10% of the actual sale price.
- **84%** of predictions fall within 20% of the actual sale price.
- **Important price drivers:** Living area, ZIP code, property grade, and geographical coordinates.
- **Model limitation:** Houses priced above $1 million tend to be underestimated by approximately 7%.

The tuned XGBoost model achieved the best overall performance, reducing prediction errors compared with both the baseline XGBoost model and Linear Regression.

---

## 📈 Visualizations

The project includes visualizations to understand model performance, geographical patterns, and feature contributions.

### Model Evaluation
![Model Evaluation](images/evaluation.png)

### Geographical Distribution
![Location Analysis](images/location.png)

### Feature Importance
![Feature Importance](images/feature_importance.png)

---

## ⚙️ Project Workflow

The project follows a structured machine learning pipeline:

1. **Data Quality Checks**
   - Corrected an invalid 33-bedroom entry.
   - Identified properties that appeared multiple times due to resale records.

2. **Exploratory Data Analysis (EDA)**
   - Examined relationships between house prices and property characteristics.
   - Analyzed size, quality, view, location, and neighbourhood patterns.

3. **Train-Test Split**
   - Divided the dataset using an 80:20 ratio.
   - Grouped records by house to prevent resold properties from appearing in both training and testing sets.

4. **Feature Engineering**
   - Created features related to property age and renovation.
   - Incorporated sale-date information.
   - Calculated property size relative to neighbouring houses.
   - Applied target encoding to ZIP codes.

5. **Baseline Model Training**
   - Trained a Linear Regression model.
   - Developed a default XGBoost model for comparison.

6. **Hyperparameter Tuning**
   - Performed randomized search across eight hyperparameters.
   - Selected an improved XGBoost configuration.

7. **Model Evaluation**
   - Evaluated performance using R², MAE, RMSE, and MAPE.
   - Analyzed prediction errors across different house-price ranges.

8. **Price Prediction**
   - Implemented `predict_house_price()` to estimate the price of an individual property.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Model evaluation and machine learning utilities |
| XGBoost | Gradient boosting regression |

---

