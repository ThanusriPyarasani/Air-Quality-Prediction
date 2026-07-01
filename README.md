# 🌍 Air Quality Prediction Using Machine Learning

A machine learning project that predicts **Nitrogen Dioxide (NO₂)** concentration using the **UCI Air Quality Dataset**. The project compares multiple regression algorithms and identifies the most effective model for urban air quality prediction.

## 📌 Project Overview

Air pollution is a major environmental and public health concern. This project develops and evaluates multiple machine learning regression models to predict **NO₂ concentration** from low-cost gas sensor measurements, meteorological variables, and temporal features.

The analysis includes data preprocessing, feature engineering, model training, hyperparameter tuning, and performance evaluation.

## 📊 Dataset

- **Dataset:** UCI Air Quality Dataset
- **Observations:** 9,357 hourly records
- **Duration:** March 2004 – April 2005
- **Source:** UCI Machine Learning Repository

The dataset contains:
- Gas sensor measurements
- Pollutant concentrations
- Temperature
- Relative Humidity
- Absolute Humidity
- Date & Time information

## 🛠️ Technologies Used

- R
- R Markdown
- tidyverse
- caret
- randomForest
- gbm
- ggplot2
- dplyr

## 🔍 Project Workflow

1. Data Cleaning
   - Replaced missing values (-200)
   - Removed highly incomplete variables
   - Median imputation

2. Feature Engineering
   - Hour
   - Month
   - Day of Week
   - Season
   - Weekend Indicator

3. Exploratory Data Analysis
   - Distribution Analysis
   - Correlation Analysis
   - Temporal Trend Analysis

4. Model Development
   - Linear Regression
   - Ridge Regression
   - Random Forest
   - Gradient Boosting

5. Hyperparameter Tuning
   - 5-Fold Cross Validation
   - RMSE-based optimization

6. Model Evaluation
   - RMSE
   - MAE
   - R² Score
   - Residual Analysis

## 📈 Results

| Model | R² | RMSE |
|------|------|------|
| Random Forest | **0.93** | **12.8** |
| Gradient Boosting | 0.92 | 13.6 |
| Linear Regression | 0.81 | >21 |
| Ridge Regression | 0.80 | >21 |

**Best Performing Model:** Random Forest

## 💡 Key Insights

- Random Forest achieved the highest predictive accuracy.
- Temporal features significantly improved prediction performance.
- NOx concentration was the strongest predictor of NO₂.
- Humidity and seasonal effects strongly influenced pollution levels.
- Ensemble learning outperformed linear regression methods.

## 📂 Repository Structure

```
├── data/
├── report/
├── figures/
├── Air_Quality_Prediction.Rmd
├── Air_Quality_Prediction.html
├── README.md
```

## 🚀 Future Improvements

- XGBoost and LightGBM implementation
- LSTM-based time series forecasting
- Real-time air quality prediction dashboard
- Sensor drift correction techniques
- Deployment as a web application

## 📚 References

- UCI Machine Learning Repository
- Statistical Learning Laboratory, IIT Kharagpur