# NYC Airbnb Data Cleaning Project

## 📋 Project Overview

This project focuses on cleaning and preprocessing the NYC Airbnb dataset to prepare it for analysis and modeling. The raw dataset contained various data quality issues including missing values, duplicates, and inconsistent formats. Through systematic data cleaning steps, the dataset was transformed into an accurate and reliable format suitable for further analysis.

## 🎯 Objectives

- Load and explore the NYC Airbnb dataset
- Identify and handle missing values and duplicates
- Detect and remove outliers using statistical methods
- Perform exploratory data analysis (EDA)
- Prepare clean data for machine learning and analytical purposes


## 🛠️ Data Cleaning Process

### 1. Data Loading & Initial Exploration
- Loaded dataset using pandas
- Examined data structure, shape, and basic information
- Checked for unique values in each column
- Generated statistical summaries for numerical and categorical variables

### 2. Missing Values Handling
- **`name` and `host_name`**: Dropped rows with missing values (16 and 21 rows respectively)
- **`last_review`**: Filled missing values with "No Review" placeholder
- **`reviews_per_month`**: Filled missing values with 0

### 3. Duplicate Check
- No duplicate rows found in the original dataset

### 4. Outlier Detection and Removal
- Used Z-score method (threshold = 3) to identify outliers
- Removed 4,415 rows containing outliers across numerical columns
- Final cleaned dataset: 44,443 rows

### 5. Data Type Validation
- Verified appropriate data types for all columns
- Ensured numerical columns were properly formatted

## 📈 Exploratory Data Analysis

### Univariate Analysis
- **Top Host Analysis**: Identified hosts with most listings
- Michael: 417 listings (most active host)
- David: 403 listings
- John: 198 listings

### Statistical Insights
- **Price Distribution**: 
  - Mean: $152.72
  - Range: $0 - $10,000
  - 75th percentile: $175
  
- **Room Type Distribution**:
  - Entire home/apt: Most common (25,409 listings)
  - Private room: Second most common
  - Shared room: Least common

- **Geographic Distribution**:
  - Manhattan: Most listings (21,661)
  - Brooklyn: Second highest
  - Other boroughs: Queens, Bronx, Staten Island

## 🚀 Key Findings

### Data Quality Issues Resolved:
1. **Missing Values**: Successfully handled 10,052 missing values in review-related columns
2. **Outliers**: Removed extreme values affecting statistical analysis
3. **Data Consistency**: Standardized missing value representations

### Business Insights:
1. **Host Concentration**: Small number of hosts manage large portions of listings
2. **Price Distribution**: Wide range with some extreme values ($10,000/night)
3. **Availability**: Average availability of 112 days per year
4. **Review Patterns**: Significant portion of listings have no reviews
