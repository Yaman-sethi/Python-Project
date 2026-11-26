
# Google Play Store Data Analysis | Python

 Project Overview
This project focuses on Exploratory Data Analysis (EDA) and Feature Engineering of the Google Play Store dataset using Python.

The objective of this project is to analyse app categories, clean and preprocess the dataset, explore numerical and categorical features, and identify patterns in the distribution of applications across the Google Play Store.

Dataset
- Total Records: 10,841
- Total Features: 13
- Dataset Source: [Google Play Store Dataset](https://github.com/krishnaik06/playstore-Dataset)

Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

 Project Workflow

1. Data Collection
- Loaded the Google Play Store dataset using Pandas.
- Examined the dataset structure, dimensions, data types and statistical summary.

2. Data Cleaning & Preprocessing
- Identified missing values and invalid records.
- Removed an invalid record from the dataset.
- Converted Reviews into integer format.
- Cleaned app Size values and converted them into numeric format.
- Removed special characters from Installs and Price columns.
- Converted Installs and Price into numeric data types.
- Converted Last Updated into datetime format.
- Identified and removed duplicate app records.

 3. Feature Engineering
Extracted additional features from the Last Updated column:
- Day
- Month
- Year

4. Exploratory Data Analysis (EDA)
- Analysed numerical and categorical features.
- Performed univariate analysis.
- Examined numerical feature distributions using KDE plots.
- Analysed app categories using count and pie charts.
- Visualised the top 10 app categories using bar charts.

 Key Insights
- Family is the largest app category, representing approximately 18% of the applications.
- Games is the second-largest category, accounting for approximately 11% of the applications.
- Tools is among the most represented categories on the Play Store.
- Beauty, Comics, Arts and Weather have comparatively fewer applications.
- Numerical features such as Reviews, Size, Installs and Price exhibit right-skewed distributions.

Install dependencies:

pip install pandas numpy matplotlib seaborn jupyter

## Conclusion
This project demonstrates the application of Python for data cleaning, preprocessing, feature engineering, exploratory data analysis and data visualisation to explore the Google Play Store dataset and identify meaningful patterns in app category distribution.
