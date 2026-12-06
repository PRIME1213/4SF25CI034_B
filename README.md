# Google Play Store EDA and Feature Engineering

## Project Overview
This project performs Exploratory Data Analysis (EDA) and Feature Engineering on the Google Play Store dataset using Python.

## Dataset
- Source: [Google Play Store Dataset](https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv)
- Original records: 10,841
- Original columns: 13
- Final cleaned records: 10,357
- Final feature-engineered columns: 24

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Tasks Performed

### 1. Dataset Understanding
- Loaded the dataset.
- Examined rows, columns, data types, and memory usage.

### 2. Data Cleaning
- Identified and handled missing values.
- Removed duplicate records.
- Removed one malformed record.
- Converted Reviews, Installs, Price, and Size into appropriate numeric formats.
- Converted Last Updated into datetime format.
- Checked invalid values.

### 3. Exploratory Data Analysis
- Analyzed app ratings, categories, installations, reviews, and prices.
- Created histograms, bar charts, boxplots, scatterplots, and a correlation heatmap.
- Identified important patterns and observations.

### 4. Feature Engineering
Created 11 new features:
1. Is_Free
2. Installs_Log
3. Reviews_Log
4. Rating_Category
5. Price_Category
6. Size_Category
7. Update_Year
8. Update_Month
9. Genre_Count
10. Reviews_Per_Install
11. Content_Audience

### 5. Final Result
- Cleaned dataset: 10,357 rows and 13 columns.
- Feature-engineered dataset: 10,357 rows and 24 columns.

## Conclusion
The project demonstrates practical data analysis skills, including data cleaning, visualization, statistical analysis, and feature engineering.

## Author
Name : Bipul Kumar Gupta
USN : 4SF25CI034
