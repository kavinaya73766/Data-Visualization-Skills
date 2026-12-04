# Week 13 – Hotel Booking Demand Analytics

## Introduction
The Hotel Booking Demand dataset contains reservation details of City Hotels and Resort Hotels. This project focuses on analyzing booking patterns, customer behavior, cancellations, stay duration, and pricing.

## Objectives
- Understand hotel booking data.
- Identify and handle missing values.
- Remove duplicate records.
- Create new features related to stay duration and total guests.
- Analyze canceled and non-canceled reservations.
- Calculate cancellation percentages for different hotel types.
- Detect outliers in lead time and Average Daily Rate (ADR).

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Tasks Performed

### 1. Dataset Exploration
- Loaded the Hotel Booking Demand dataset.
- Displayed the first and last five records.
- Checked rows, columns, and data types.
- Generated descriptive statistics.
- Analyzed reservation status and lead time distribution.

### 2. Data Cleaning
- Identified missing values.
- Handled missing values in country, agent, and company columns.
- Replaced missing values with suitable labels.
- Removed duplicate records.
- Checked invalid values.

### 3. Feature Engineering
Created two new columns:
- **total_stay_duration:** Total weekend nights and week nights.
- **total_guests:** Total adults, children, and babies.

### 4. Reservation Analytics
- Calculated total reservations.
- Identified canceled and non-canceled reservations.
- Calculated overall cancellation percentage.
- Compared cancellation percentages between City Hotel and Resort Hotel.
- Analyzed the relationship between lead time and cancellations.

### 5. Outlier Detection
- Detected outliers in lead_time.
- Detected outliers in adr.
- Calculated lower and upper bounds using the IQR method.
- Visualized outliers using boxplots.
- Considered retaining genuine outliers to avoid losing useful booking information.

## Conclusion
This project helped me understand hotel reservation data through data cleaning, feature engineering, and exploratory data analysis. Cancellation percentages were calculated for different hotel types, and outliers were identified using the IQR method. The analysis helps hotel management understand booking patterns and make better decisions to reduce cancellations and improve revenue.

