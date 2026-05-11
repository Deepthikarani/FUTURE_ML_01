# Sales Forecasting using Machine Learning

## Overview
This project focuses on predicting future sales using Machine Learning and Time Series Forecasting techniques. The notebook analyzes historical sales data, performs data preprocessing, visualizes trends, trains multiple forecasting models, and predicts future sales.
The project demonstrates how businesses can use data-driven forecasting to improve inventory management, staffing, and business planning.

## Project Objectives
- Analyze historical sales data
- Understand sales trends and patterns
- Perform data preprocessing and feature engineering
- Train Machine Learning models for forecasting
- Compare model performance
- Predict future sales values
- Generate business insights and recommendations

## Dataset
The project uses the Superstore Sales Dataset containing:
- Order details
- Sales information
- Product categories
- Regions
- Dates of orders

Main columns used:
- Order Date
- Sales
- Region
- Category

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Machine Learning Models Used
- Linear Regression : Used as a baseline forecasting model.
- Random Forest Regressor : Used to improve forecasting accuracy by capturing non-linear patterns.
- ARIMA : A time-series forecasting model used for future sales prediction.

## Project Workflow
### 1. Import Libraries
Required libraries for data analysis, visualization, and machine learning are imported.

### 2. Load Dataset
The dataset is loaded using Pandas.

### 3. Data Understanding
Basic dataset analysis:
- Shape of data
- Information about columns
- Statistical summary

### 4. Data Cleaning
- Checked missing values
- Converted date columns into datetime format

### 5. Feature Engineering
New features created from the order date:
- Year
- Month
- Day
- Day of Week
- Quarter

### 6. Exploratory Data Analysis
Visualizations include:
- Historical sales trend
- Monthly sales analysis
- Region-wise sales
- Category-wise sales

### 7. Time Series Preparation
Daily sales were aggregated and sorted chronologically.

### 8. Train-Test Split
Time-series split was used instead of random splitting to avoid data leakage.

### 9. Model Training
Linear Regression and Random Forest models were trained using historical sales data.

### 10. Model Evaluation
Models were evaluated using:
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

### 11. Future Forecasting
The Random Forest and ARIMA models were used to predict future sales for the next 30 days.

## Results
- Random Forest performed better than Linear Regression for forecasting.
- ARIMA captured time-series patterns effectively.
- Sales trends and seasonal patterns were identified successfully.

## Business Insights
- Seasonal demand patterns were observed.
- Forecasting can help businesses optimize inventory.
- Businesses can improve staffing and marketing strategies using predictions.

## Business Recommendations
- Increase inventory during high-demand periods.
- Focus marketing on high-performing regions.
- Allocate resources efficiently during seasonal peaks.
- Use forecasting regularly for better business planning.

## How to Run the Project
### Step 1
Clone the repository: git clone <repository-link>
### Step 2
Install required libraries: pip install pandas numpy matplotlib scikit-learn statsmodels
### Step 3
Open the notebook: sales_forecasting.ipynb
### Step 4
Run all notebook cells.

## Project Structure
```
FUTURE_ML_01
|
|--- sales_forecasting.ipynb      # Main Jupyter Notebook
|--- README.md                    # Project documentation
|--- Sample - Superstore.csv      # Sales dataset
|--- requirements.txt             # Required Python libraries
|
|---  images/                      # Visualizations and plots
|     |--- ARIMA_forecast.png
|     |--- Future_forecast.png
|     |--- Categorywise_sales.png
|     |--- Historical_trends.png
|     |--- Monthly_sales.png
|     |--- Regionwise_sales.png
|     |--- Model_comparison.png
|
|--- output/
|    |--- forecast_results.csv
```

## Future Improvements
- Add LSTM or Deep Learning models
- Use larger real-world datasets
- Deploy forecasting model as a web application
- Add interactive dashboards

## Conclusion
This project successfully demonstrates how Machine Learning and Time Series Forecasting can be used for sales prediction. The notebook covers the complete workflow from data preprocessing to model evaluation and future forecasting, making it a strong beginner-friendly machine learning project.
