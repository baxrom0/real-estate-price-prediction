 # Tashkent Apartment Price Prediction

Predicting the market price of apartments in Tashkent based on their
characteristics and location. Final project of the Data Science program at PROWEB.

## Data
- Source: kaggle.com/datasets/anvarnarz/tashkent-real-estate-2019, 2019
- features such as area, number of rooms, floor, district
- `data/` contains the raw and cleaned datasets

## Approach
1. Data cleaning (missing values, outliers, duplicates)
2. Exploratory analysis: which factors affect price most
3. Model: Linear Regression / Random Forest / Gradient Boosting
4. Metrics: RMSE, MAE, R2, MSE

## Key findings
- Area and district are the strongest price drivers
- Size and number of rooms are highly correlated

## Tools
Python, Pandas, NumPy, Matplotlib/Seaborn, scikit-learn

## How to run
Open `project_code.ipynb` in Jupyter or VS Code and run all cells.
