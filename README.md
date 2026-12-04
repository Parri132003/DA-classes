# Adult Census Income – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) using the Adult Census Income Dataset. The main objective is to understand the dataset, perform data cleaning, identify missing values and duplicate records, detect outliers, and analyze patterns using Python.

The project also uses automated EDA tools such as Sweetviz, AutoViz, and YData Profiling to generate detailed data analysis reports.

## Dataset Description
The Adult Census Income Dataset contains demographic and employment-related information about individuals.

**Dataset Features:**
- Age
- Workclass
- Final Weight (fnlwgt)
- Education
- Education Number
- Marital Status
- Occupation
- Relationship
- Race
- Gender
- Capital Gain
- Capital Loss
- Hours per Week
- Native Country
- Income

**Dataset Information:**
- Rows: 32,560 (as shown in the Sweetviz report)
- Features: 15
- Categorical Features: 9
- Numerical Features: 6

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib / Visualization tools
- AutoViz
- Sweetviz
- YData Profiling
- Jupyter Notebook / Google Colab

## Project Tasks

### 1. Data Loading and Understanding
- Loaded the Adult Census Income Dataset.
- Displayed the first and last records.
- Checked dataset shape, columns, and data types.
- Identified numerical and categorical columns.
- Generated descriptive statistics.

### 2. Data Filtering and Analysis
- Filtered records based on age.
- Selected individuals with Bachelor's and Master's degrees.
- Filtered people based on working hours and income.
- Calculated mean, median, minimum, maximum, and standard deviation.
- Analyzed income categories and unique values.
- Checked correlation between numerical columns.

### 3. Data Cleaning
- Identified missing values.
- Replaced missing-value indicators with null values.
- Filled missing values using constant values, mean, median, and mode.
- Removed rows containing missing values where required.

### 4. Duplicate Detection
- Identified duplicate records.
- Displayed duplicate rows.
- Removed duplicate records.
- Checked duplicates based on selected columns.

### 5. Outlier Detection
- Used the Interquartile Range (IQR) method.
- Calculated Q1, Q3, and IQR.
- Identified lower and upper bounds.
- Detected outliers in the age column.

### 6. Automated EDA Reports
Generated automated analysis reports using:

- **AutoViz:** Automated data visualization.
- **Sweetviz:** Dataset summary, feature analysis, and associations.
- **YData Profiling:** Detailed dataset profiling report.

## Project Files
- `EDA.ipynb` – Exploratory Data Analysis and data-cleaning operations.
- `adult_dataset (1).ipynb` – Dataset exploration, statistical analysis, and missing-value handling.
- `Adult Data.csv` – Adult Census Income dataset.
- `sweetviz_report.html` – Automated Sweetviz analysis report.

## Conclusion
This project helped in understanding the complete EDA process, including data exploration, data cleaning, missing-value treatment, duplicate removal, statistical analysis, and outlier detection.

The automated visualization tools helped generate reports and understand the dataset more effectively.

## Author
**Madhu Parri**

Data Analytics Learner# DA-classes
