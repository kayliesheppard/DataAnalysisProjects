# DataAnalysisProjects
Projects built to mimic reporting solutions as a professional analyst

## abc-beverage-ph-prediction
    
    - Project type: Predictive Analytics / Regression Modeling
    - Language: R
    - Framework: caret, earth, RWeka
    - Dataset: ABC Beverage manufacturing process training and evaluation datasets (course-provided)
    - Status: Completed
  - **Tools**: R, R Markdown, tidyverse, caret, mice, DataExplorer, skimr, corrplot, doParallel, openxlsx, RWeka
  - **Focus Areas**: Predictive Modeling, Regression Analysis, Data Cleaning, Exploratory Data Analysis, Multiple Imputation (MICE), Feature Selection, Multicollinearity, Cross-Validation, Hyperparameter Tuning, Model Comparison, MARS, K-Nearest Neighbors (KNN), Partial Least Squares (PLS), Elastic Net, Decision Trees, Model Evaluation (RMSE, MAE, R²), pH Prediction, Excel Reporting.
  - **Details**: Developed and compared predictive regression models in R to identify factors associated with pH levels in a beverage manufacturing process. Prepared and explored manufacturing data, addressed missing values through multiple imputation, evaluated multicollinearity, and tuned six modeling approaches using cross-validation. Compared model performance on a held-out test set and selected Multivariate Adaptive Regression Splines (MARS) based on its predictive accuracy. Generated pH predictions for an evaluation dataset and exported results to Excel.


## predictive-analytics-time-series
    
    - Project type: Machine Learning / NLP
    - Language: R
    - Framework: forecast, fpp3, fable, feasts
    - Dataset: ATM withdrawal, residential electricity consumption, and water flow data (course-provided)
    - Status: Completed
  - **Tools**: R, R Markdown, tidyverse, dplyr, tidyr, tsibble, forecast, fable, feasts, ggplot2, lubridate, zoo, writexl
  - **Focus Areas**: Time-Series Forecasting, ARIMA Modeling, ETS Modeling, Seasonal Forecasting, Time-Series Decomposition, Exploratory Data Analysis, Data Cleaning, Missing Value Imputation, Outlier Detection, Feature Engineering, Model Selection & Comparison, Forecast Evaluation (RMSE/MAE/AIC/BIC), Stationarity Testing (Augmented Dickey-Fuller), Statistical Visualization, Data Export.
  - **Details**: Multi-part predictive analytics project in R focused on forecasting ATM cash withdrawals and residential electricity consumption, with additional time-series analysis of water flow data. Applied ARIMA and ETS models, evaluated seasonal patterns, performed time-series decomposition, handled missing values and outliers, and compared forecasting approaches using statistical accuracy metrics. Also aggregated irregularly timestamped water flow observations into hourly measurements and assessed stationarity using the Augmented Dickey-Fuller test.
