# 🎮 Mobile Game Data Analytics: A/B Testing & Churn Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Array_Processing-013243?logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-Machine_Learning-F7931E?logo=scikit-learn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Statistical_Testing-8CAAE6?logo=scipy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-Data_Visualization-F2C811?logo=powerbi&logoColor=black)

An end-to-end Data Analytics and Machine Learning pipeline designed to process mobile game logs, evaluate A/B testing results, and predict player churn using advanced Time-Windowing techniques.

## 📝 Project Overview
In the highly competitive mobile gaming industry, retaining players and optimizing monetization are critical. This project processes over **10 million raw event logs** (registrations, logins, and microtransactions) to build a robust **Star Schema Data Warehouse**. 

Beyond data engineering, the project applies rigorous statistical testing to evaluate a new feature's impact on monetization and deploys a Machine Learning model to predict player churn, completely avoiding the common pitfall of Data Leakage.

## 🔄 Data Pipeline Architecture
1. **Data Ingestion & Cleaning:** Handled missing values, UNIX timestamp conversion, and removed synthetic/outlier data (e.g., 1998 system bugs).
2. **Data Modeling:** Designed a **Star Schema** (Fact & Dimension tables) to optimize analytical queries.
3. **A/B Testing:** Conducted Chi-Square and Mann-Whitney U tests to evaluate Conversion Rates and ARPU.
4. **Feature Engineering:** Applied **Registration-Relative Time Windowing** (Extracting Day 0-7 behavior to predict Day 8-21 churn).
5. **Machine Learning:** Trained a Random Forest Classifier with balanced class weights to handle highly imbalanced game data.
6. **BI Dashboarding:** Visualized insights and generated a "High-Risk Player" watchlist in Power BI.

## 📂 Repository Structure
```text
├── data/                      # Contains raw, cleaned, schema, and feature datasets
│   ├── raw/                
│   ├── cleaned/            
│   ├── star_schema/        
│   └── features and training/           
├── notebooks/                 # Jupyter Notebooks detailing the execution steps
│   ├── data_cleaning.ipynb
│   ├── star_schema.ipynb
│   ├── ab_testing.ipynb
│   └── training.ipynb
└── README.md
