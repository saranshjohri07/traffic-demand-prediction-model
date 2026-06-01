# Traffic Demand Prediction

## Overview

This project predicts traffic demand using location, weather, road infrastructure, and temporal information.

The objective is to predict the `demand` column for unseen test data and maximize the evaluation metric:

**Score = max(0, 100 × R²)**

---

## Dataset

### Train Dataset

* Rows: 77,299
* Features: 10
* Target: `demand`

### Test Dataset

* Rows: 41,778

### Features

* geohash
* day
* timestamp
* RoadType
* NumberofLanes
* LargeVehicles
* Landmarks
* Temperature
* Weather

---

## Approach

### Exploratory Data Analysis (EDA)

* Missing value analysis
* Demand distribution analysis
* Categorical feature inspection
* Geographic feature exploration

---

### Feature Engineering

#### Time Features

* hour
* minute
* is_peak
* is_night
* time_frac
* hour_sin
* hour_cos

#### Geographic Features

* Geohash decoding to latitude and longitude

#### Interaction Features

* temp_hour_interaction
* lat_lon_interaction
* lanes_temp_interaction

#### Categorical Encoding

* Label Encoding
* Binary Mapping

---

### Leakage-Safe Target Encoding

Out-of-Fold (OOF) target encoding was used to avoid data leakage:

* geo_mean_oof
* geo_hour_mean_oof

---

## Model

### LightGBM Regressor

Parameters:

* n_estimators = 1000
* learning_rate = 0.05
* max_depth = 8
* num_leaves = 31
* subsample = 0.8
* colsample_bytree = 0.8

---

## Validation

### Baseline

R² ≈ 0.889

### OOF Feature Enhanced Model

5-Fold Cross Validation:

R² ≈ 0.958

---

## Files

* regression_model.ipynb
* submission_oof_lgbm.csv
* README.md

---

## Future Improvements

* CatBoost Ensemble
* XGBoost Ensemble
* Additional OOF Aggregations
* Hyperparameter Optimization using Optuna
