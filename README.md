# Swiggy Food Delivery Time Prediction (Beginner Project)

## Files
1. `Swiggy_EDA_Raw_Data.ipynb` — EDA on raw data, before cleaning.
2. `Swiggy_Data_Cleaning_Model_ColumnTransformer.ipynb` — cleaning, invalid-row removal, feature engineering, preprocessing, Linear Regression baseline, then Random Forest.

## Dataset
Download the Swiggy food delivery dataset CSV and place it in this folder as `swiggy.csv`.

## Run order
1. Run the EDA notebook.
2. Run the data cleaning and model building notebook.

## Important implementation notes
- Clearly invalid non-missing values in age, ratings, vehicle condition, and multiple deliveries are removed by row filters.
- Missing values are retained and imputed inside the model preprocessing pipeline.
- Numerical preprocessing uses `SimpleImputer(strategy='median')` and `StandardScaler`.
- Categorical preprocessing uses `SimpleImputer(strategy='most_frequent')` and `OneHotEncoder`.
- `ColumnTransformer` applies the appropriate preprocessing to numerical and categorical columns.
- Linear Regression is trained first as a baseline; Random Forest is trained second.
- Pickup time is excluded to avoid using information unavailable at order placement.
- Run the notebook on the actual dataset to obtain real metrics; no scores are fabricated.
