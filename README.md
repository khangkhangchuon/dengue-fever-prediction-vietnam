# Dengue Fever Prediction in Vietnam

Machine learning project for predicting monthly dengue fever cases across 19 Vietnamese provinces using meteorological and geographical data (1997-2016).

## 📊 Project Overview

This project compares four machine learning approaches for dengue prediction:
- **Random Forest** - Ensemble tree-based model
- **XGBoost** - Gradient boosting model
- **Gradient Boosting** - Alternative boosting approach  
- **LSTM with Attention (LSTM-ATT)** - Deep learning sequence model

## 🎯 Key Features

- **Province-specific models** trained independently for 19 Vietnamese provinces
- **Geographic feature integration** (elevation, population density, coastal status)
- **Hyperparameter optimization** using Optuna (100 trials for baseline models, 40 trials for LSTM)
- **Lookback window optimization** testing 3, 6, and 12-month windows
- **Feature engineering** creating 41 features including lagged variables, rolling statistics, and interaction terms

## 📁 Project Structure
```
01_data_loading_and_preprocessing.ipynb       # Data loading, merging, missing value imputation
02_baseline_models_training.ipynb             # Train Random Forest, XGBoost, NBR with RFE
03_baseline_hyperparameter_tuning.ipynb       # Optuna optimization for baseline models
04_baseline_evaluation.ipynb                   # Evaluation and visualization of baseline models
05_lstm_feature_engineering_and_training.ipynb # LSTM feature engineering and initial training
06_lstm_lookback_optimization.ipynb            # Tier 1: Optimize lookback windows (3/6/12 months)
07_lstm_final_optimization.ipynb               # Tier 2: Final hyperparameter tuning
08_final_results_aggregation.ipynb             # Combine all model results
09_comprehensive_visualization.ipynb           # Generate tables and figures for paper
```

## 📈 Results Summary

**Best Model Performance:**
- XGBoost achieved lowest average RMSE: XXX.XX cases
- LSTM-ATT showed best performance in XX out of 19 provinces
- Geographic features improved prediction accuracy by XX%

**Key Findings:**
- Coastal provinces showed different prediction patterns than inland provinces
- Population density significantly correlated with prediction difficulty
- Optimal lookback window varied by province (3-12 months)

## 🛠️ Technologies Used

- **Python 3.x**
- **Machine Learning:** scikit-learn, XGBoost, TensorFlow/Keras
- **Optimization:** Optuna
- **Data Processing:** pandas, numpy
- **Visualization:** matplotlib, seaborn

## 📊 Dataset

- **Time Period:** January 1997 - December 2016 (240 months)
- **Geographic Coverage:** 19 provinces across Vietnam
- **Features:** 
  - 11 meteorological variables (temperature, rainfall, humidity, etc.)
  - 3 geographical variables (elevation, population density, coastal status)
  - 41 engineered features for LSTM models

## 🚀 Running the Code

**Requirements:**
- Google Colab (recommended) or Jupyter Notebook
- Python 3.7+
- Libraries: tensorflow, keras, xgboost, scikit-learn, optuna, pandas, numpy, matplotlib, seaborn

**Execution Order:**
Run notebooks in numerical order (01 → 09). Each notebook builds on the previous ones.

**Note:** Hyperparameter tuning notebooks (03, 06, 07) are computationally intensive and may take 10-17 hours each.


## 👤 Author

Hoang Phuc Khang
phuckhangchuon@gmail.com

## 📄 License

This project is available for educational and research purposes.

## 🙏 Acknowledgments:
- Inspirit AI program for project mentorship
- Vietnam Ministry of Health for dengue case data
- Vietnam Meteorological and Hydrological Administration for climate data

- Inspirit AI program for project mentorship
- Vietnam Ministry of Health for dengue case data
- Vietnam Meteorological and Hydrological Administration for climate data
