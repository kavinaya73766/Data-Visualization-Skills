# Week 11 – Automobile Dataset Data Cleaning and Feature Engineering

## 1. Project Overview
This project focuses on cleaning and preprocessing the Automobile Dataset using Python. It handles missing values, converts data types, creates new features and performs statistical analysis.

## 2. Dataset
- **Dataset:** Automobile Dataset
- **Source:** [Kaggle – Automobile Dataset](https://www.kaggle.com/datasets/toramky/automobile-dataset)
- **Output File:** automobile_cleaned.csv

## 3. Libraries Used
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Objectives
- Understand the structure of the dataset.
- Identify and handle missing values.
- Replace invalid characters with null values.
- Impute missing values using category-wise median.
- Convert columns into numerical data types.
- Create new performance-related features.
- Perform statistical analysis.

## 5. Tasks Performed

1. Import Libraries and Load Dataset
2. Understand Dataset Structure
3. Detect and Replace Non-Standard Missing Values
4. Handle Missing Values Using Category Medians
5. Convert Columns into Numerical Data Types
6. Feature Engineering – Power-to-Weight Ratio
7. Feature Engineering – Combined Fuel Consumption
8. Statistical Summary Across Body Styles
9. Statistical Summary Across Engine Locations
10. Final Data Validation and Export

## 6. Feature Engineering

**Power-to-Weight Ratio**

Horsepower per 1,000 kg of vehicle weight.

Formula:
Power-to-Weight Ratio = (Horsepower / Curb Weight) × 1000

**Combined MPG**

Average of city MPG and highway MPG.

Formula:
Combined MPG = (City MPG + Highway MPG) / 2

## 7. Data Cleaning
- Replaced '?' with NaN.
- Handled missing numerical values using median imputation.
- Converted technical specifications into numerical data types.
- Checked duplicate records.
- Validated the newly created features.

## 8. Statistical Analysis
- Body-style-wise average horsepower, engine size, curb weight, price and combined MPG.
- Engine-location-wise average horsepower, engine size, curb weight and price.

## 9. Final Output
The cleaned dataset is exported as:

`automobile_cleaned.csv`

It contains cleaned automobile records and two newly created features:
- power_to_weight_ratio
- combined_mpg

## 10. Tools Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 11. Conclusion
This project successfully cleans and preprocesses the Automobile Dataset. Missing values are handled, numerical data types are corrected and new performance-related features are created. The final cleaned dataset is ready for further analysis and visualization in Week 12.
