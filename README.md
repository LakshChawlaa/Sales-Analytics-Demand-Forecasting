# 📊 Sales Analytics & Demand Forecasting System

End-to-end Data Analytics & Machine Learning project that analyzes 4 years of retail sales data (2014–2017) and forecasts future product demand.

## 🎯 Objective
- Analyze historical sales performance across regions, categories, and customer segments
- Store cleaned data in SQL and run analytical queries
- Build and compare ML models for future demand forecasting
- Visualize insights in an interactive Power BI dashboard

## 🛠 Tech Stack
- **Language:** Python (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn)
- **Database:** SQLite (`sales.db`)
- **Machine Learning:** Linear Regression, Random Forest, Naive, Seasonal Naive
- **BI Tool:** Power BI
- **Notebook:** Jupyter (`datacleaning.ipynb`)

## 📂 Dataset
- **Source:** Kaggle — Superstore Sales Dataset
- **Rows:** 9,994 | **Columns:** 21
- **Period:** 2014–2017
- **Categories:** Furniture, Office Supplies, Technology

## 📈 Results — Model Comparison

| Model | MAE | RMSE | R² Score |
|---|---|---|---|
| Seasonal Naive | 219.92 | 254.83 | 0.67 |
| Naive | 348.75 | 451.58 | -0.03 |
| Linear Regression | 307.26 | 425.46 | 0.08 |
| Random Forest | 351.57 | 452.92 | -0.04 |

🏆 **Best Model:** Seasonal Naive (lowest RMSE, highest R²)

## 📊 Dashboard Pages
### 1. Sales Overview
![Sales Overview](dashboards/sales_overview.png.png)

### 2. Future Forecast
![Future Forecast](dashboards/future_forecast.png.png)

## 📁 Project Structure
