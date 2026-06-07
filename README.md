# Healthcare-Equipment-EDA-Python

# Medical Equipment Data Analysis Using Python

## Project Overview

This project performs Exploratory Data Analysis (EDA) on a medical equipment procurement dataset to uncover purchasing trends, equipment utilization, hospital demand, and cost distribution across cities. The analysis was conducted using Python and popular data analytics libraries including Pandas, NumPy, Matplotlib, and Seaborn.

The objective was to clean the dataset, engineer useful features, perform statistical analysis, and create visualizations that support data-driven decision-making in healthcare equipment management.

---

## Objectives

* Load and explore the medical equipment dataset.
* Clean and preprocess data by handling missing values.
* Create new analytical features for better categorization.
* Analyze equipment quantity across hospitals.
* Identify the most expensive medical equipment.
* Evaluate equipment status distribution.
* Calculate total procurement costs by city.
* Generate actionable business insights through visualization.

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Dataset Features

* Hospital_Name
* Equipment_Name
* Unit_Price
* Quantity
* Total_Cost
* Status
* City

---

## Data Cleaning

* Checked for missing values.
* Removed null records using Pandas.
* Verified dataset quality through head() and tail() inspection.
* Generated descriptive statistics for numerical columns.

---

## Feature Engineering

Created a new column:

**Cost_Category**

* High: Total Cost > ₹500,000
* Medium: ₹200,000 – ₹500,000
* Low: < ₹200,000

Renamed:

* Total_Cost → Total_Amount

---

## Key Findings

### Hospital Equipment Quantity Analysis

Identified hospitals with the highest equipment procurement volumes, helping understand healthcare infrastructure demand.

### Most Expensive Equipment

Detected the highest-priced equipment item in the dataset, useful for procurement planning and budget allocation.

### Equipment Status Analysis

Analyzed operational, under-maintenance, and out-of-service equipment distributions to evaluate asset performance.

### City-Wise Cost Analysis

Compared procurement expenditures across cities to identify regions with the highest healthcare equipment investments.

### Advanced Filtering

Performed business-specific filtering to identify:

* Equipment within specific cost ranges.
* Operational equipment with high quantities.
* Procurement patterns for decision support.

---

## Visualizations

* Bar Charts
* Equipment Status Distribution
* Hospital-wise Quantity Comparison
* City-wise Cost Analysis

---

## Skills Demonstrated

* Exploratory Data Analysis (EDA)
* Data Cleaning & Preprocessing
* Feature Engineering
* Data Visualization
* Business Insights Generation
* Healthcare Data Analytics
* Python Programming

---

## Conclusion

This project demonstrates the application of Python-based data analytics techniques to healthcare procurement data. Through data cleaning, feature engineering, aggregation, and visualization, valuable insights were generated to support equipment management, procurement planning, and operational decision-making.
