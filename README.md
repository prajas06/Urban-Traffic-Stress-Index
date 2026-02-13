Urban Traffic Stress Index (TSI) System

This project develops a data-driven Urban Traffic Analysis System to measure congestion severity using a custom-built Traffic Stress Index (TSI). The system integrates real-world traffic and weather data to analyze how environmental and peak-hour factors impact urban mobility patterns.
The project demonstrates an end-to-end Machine Learning workflow including feature engineering, time-series analysis, and regression modeling.

Dataset
1. Total Records: 8,936
2. Time Period: 2020–2025
3. Data Sources: Traffic congestion data + Weather data
4. Target Variable: Congestion Level

Approach
1. Data Integration & Preprocessing
2. Time-based merging of traffic and weather datasets
3. Handling missing values using interpolation and imputation
4. Scaling numerical features

Feature Engineering
1. Engineered 30+ features including:
2. Peak-hour indicators
3. Speed drop percentage
4. Weather impact variables
5. Designed a custom Traffic Stress Index (TSI) combining congestion, rainfall, wind speed, and temporal patterns

Model Development
1. Implemented Random Forest Regressor for congestion prediction
2. Trained and evaluated on historical multi-year data

Model Performance
1. MAE: 2.83
2. RMSE: 4.34
3. Demonstrates reliable congestion forecasting capability

Tech Stack
1. Python
2. Pandas, NumPy
3. Scikit-learn
4. Matplotlib / Seaborn
5. Jupyter Notebook

Key Learnings
1. Time-series data integration
2. Advanced feature engineering for urban mobility
3. Custom index design (TSI) for real-world impact
4. Regression model evaluation using MAE & RMSE
