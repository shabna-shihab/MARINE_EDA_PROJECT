# 🌊 Marine Fisheries Catch Analysis (2020–2025)

## 📌 Project Overview

Marine Fisheries Catch Analysis is an Exploratory Data Analysis (EDA) project that investigates marine fisheries catch records from 2020 to 2025 using Python.

The project focuses on understanding catch patterns across different species, fleets, fishery types, fishing gears, and time periods.

Through data cleaning, statistical analysis, feature engineering, and data visualization, this project identifies meaningful patterns and trends in marine fisheries data.

## 🎯 Project Objectives

- Understand and explore the marine fisheries dataset.
- Clean and preprocess raw data.
- Identify and handle missing values.
- Detect duplicate and invalid records.
- Analyze yearly and quarterly catch patterns.
- Examine species-wise and fleet-wise catch distributions.
- Investigate fishing gear and fishery group patterns.
- Identify potential outliers using statistical methods.
- Perform seasonal and monthly catch analysis.
- Generate meaningful insights through visualizations.

## 📊 Dataset Information

**Dataset:** Marine Fisheries Catch Data  
**Time Period:** 2020–2025

The dataset contains information about:

- Year and Quarter
- Month Start and Month End
- Fleet
- Fishery Type
- Fishery Group
- Fishery
- Gear and Gear Code
- Species Category
- Species
- Scientific Species Name
- Catch Values
- Catch Unit Code

**Note:** The dataset contains different catch measurement units. Metric-tonne records are analyzed separately to ensure meaningful comparisons.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Loading and Understanding
- Load the dataset using Pandas.
- Examine the first and last records.
- Check dataset dimensions, columns, and data types.
- Understand the dataset structure.

### 2. Data Cleaning
- Identify missing values.
- Calculate missing value percentages.
- Remove completely empty columns.
- Handle missing categorical values.
- Check duplicate records.
- Investigate negative and zero catch values.
- Validate catch units and time-related columns.

### 3. Exploratory Data Analysis (EDA)
- Statistical analysis of numerical variables.
- Categorical variable analysis.
- Fleet distribution.
- Species distribution.
- Fishery type and gear analysis.
- Yearly and quarterly distributions.

### 4. Outlier Analysis
- Identify potential outliers using the IQR method.
- Examine unusual catch values.
- Investigate extreme observations.

### 5. Feature Engineering
- Extract month numbers and month names.
- Create seasonal categories.
- Classify catch values into different categories.

### 6. Time-Based Analysis
- Monthly catch trends.
- Year-wise catch analysis.
- Seasonal catch comparisons.
- Average and median catch analysis.

### 7. Key Findings
- Identify top species by recorded catch.
- Find the year with the highest average catch.
- Identify fleets with the highest number of records.
- Examine seasonal catch variations.

## 📈 Key Analysis Areas

1. Species-wise Catch Analysis
2. Fleet-wise Catch Analysis
3. Fishery Type Analysis
4. Fishing Gear Analysis
5. Yearly Catch Trends
6. Quarterly Catch Distribution
7. Seasonal Catch Analysis
8. Monthly Catch Trends
9. Catch Category Distribution
10. Outlier Investigation

## 💡 Project Outcomes

This project demonstrates how Python-based data analysis can be used to:

- Understand marine fisheries catch distributions.
- Identify patterns across species and fishing operations.
- Explore temporal and seasonal variations.
- Investigate unusual catch observations.
- Communicate analytical findings through visualizations.

## ⚠️ Limitations

- Different catch measurement units must be analyzed separately.
- Some descriptive fields contain missing information.
- Extreme catch values may represent genuine observations.
- Catch values alone cannot determine fishing efficiency.
- Seasonal patterns do not establish causation.

## 🚀 Future Improvements

- Develop an interactive Power BI dashboard.
- Incorporate fishing effort and environmental data.
- Perform predictive analysis using Machine Learning.
- Build more detailed species-level trend analysis.

## 👩‍💻 Author

**Shabna KS**

Data Analytics | Python | Exploratory Data Analysis | Machine Learning