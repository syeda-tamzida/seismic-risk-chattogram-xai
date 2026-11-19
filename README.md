# Seismic Risk Assessment in Chattogram: An Explainable Machine Learning Approach

Code for the paper:

> Sultana, S., Shafique, S., **Akter, S. T.**, Roy, C., Khan, A. M., & Zisan, M. B. (2026). Seismic Risk Assessment in Chattogram: An Explainable Machine Learning Approach. *2026 1st International Conference on Next-Generation Electrical & Electronics, Computer Systems, and Technologies (iCONEECT)*, Premier University, Chittagong, Bangladesh. IEEE.

A building-level earthquake risk framework for Chattogram district, Bangladesh. It combines structural vulnerability, distance to the fault, and economic exposure into one risk score, predicts that score with ensemble machine learning, and explains the predictions with SHAP.

## How it works

1. **Data:** 92,469 georeferenced residential buildings from the Global Earthquake Model (GEM) exposure inventory for Chattogram, with building taxonomy, location, occupancy and replacement cost. Fault rupture geometry comes from the GEM Bangladesh Earthquake Scenarios (Chittagong Thrust scenario).
2. **Vulnerability:** each building's taxonomy (material, structural system, height, wall and roof type, construction date) is mapped to an EMS-98 vulnerability class, A to F, and scored from 1.0 (very high) to 0.1 (very low).
3. **Hazard:** an inverse-distance score, so buildings closer to the fault rupture score near 1.
4. **Economic exposure:** min–max normalized replacement cost.
5. **Composite risk score:** weights from the Analytic Hierarchy Process (AHP): hazard 0.54, vulnerability 0.30, economic exposure 0.16.
6. **Prediction:** Random Forest, Gradient Boosting and XGBoost are trained **only on raw building and location attributes**. The derived risk components are excluded to prevent data leakage.
7. **Explanation:** SHAP values and grouped feature importance (hazard, location, vulnerability, exposure).

## Results (from the paper)

| Validation strategy | Random Forest R² |
|---|---|
| Random 80/20 split | 0.9998 |
| Upazila-level holdout (unseen sub-districts) | 0.9978 |
| Cross-district test on Noakhali | 0.9725 |

Random Forest performed best of the three models and transferred well to a district it never saw. SHAP shows that **distance to the fault is the dominant risk factor**, followed by building taxonomy characteristics.

## Notebooks

| Notebook | What it does |
|---|---|
| [`01_model_comparison_rf_gb_xgboost_shap.ipynb`](notebooks/01_model_comparison_rf_gb_xgboost_shap.ipynb) | Trains and compares Random Forest, Gradient Boosting and XGBoost; prediction and error plots; feature importance; SHAP summary |
| [`02_ahp_risk_random_forest_feature_importance.ipynb`](notebooks/02_ahp_risk_random_forest_feature_importance.ipynb) | Random Forest on the AHP-weighted risk score with revised vulnerability scores; encoded, aggregated and group-level feature importance |

## Running the notebooks

The building-level working file (`Working File.xlsx`) is not included. It is derived from the GEM exposure inventory and the GEM Bangladesh earthquake scenario data. Place it in the notebook folder (or update the path in the first data-loading cell), then:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

**Tools:** Python · pandas · scikit-learn · XGBoost · SHAP · matplotlib
