# Healthcare Appointment No-Show Analysis

## 📌 Project Overview
This project analyzes patient appointment no-show behavior using a real-world healthcare dataset.  
The goal is to identify operational and demographic factors that influence whether patients attend scheduled appointments.

The analysis follows a structured data analytics workflow:
- Data extraction and cleaning (ETL)
- Exploratory Data Analysis (EDA)
- Insight generation and interpretation

---

## 📂 Dataset
- Source: Public healthcare appointment dataset
- Format: CSV (raw), CSV & TSV (cleaned)
- Characteristics:
  - Mixed data types (categorical, numerical, boolean, datetime)
  - Operational variables (waiting time, SMS reminders)
  - Patient attributes (age, gender, health conditions)
  - No missing values but multiple data quality issues addressed during cleaning

---

## 🛠 Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook
- VS Code

Visualization was performed using Pandas' built-in plotting capabilities.

---

## 📁 Project Structure

data/
├── raw/ # Original dataset
├── cleaned/ # Cleaned datasets (CSV & TSV)

notebooks/
├── 01_etl_data_cleaning.ipynb
├── 02_exploratory_data_analysis.ipynb
└── 03_Final_Insights_and_Recommendations.ipynb


---

## 🔄 Workflow Summary

### 1. ETL & Data Cleaning
- Renamed columns for consistency
- Converted date columns to datetime format
- Engineered waiting time feature
- Removed invalid records (negative waiting time, invalid age)
- Converted indicator columns to boolean
- Exported cleaned dataset

### 2. Exploratory Data Analysis (EDA)
- Analyzed no-show behavior across:
  - Waiting time
  - SMS reminders
  - Age groups
  - Scholarship status
  - Health conditions
- Used grouping, aggregation, pivot tables, and MultiIndex analysis
- Visualized trends using Pandas plots

### 3. Final Insights
- Longer waiting times are associated with higher no-show rates
- SMS reminders are more frequently sent for longer waiting appointments
- Patients receiving SMS have higher observed no-show rates, likely due to confounding with wait time
- Age and health conditions show limited predictive power compared to operational factors
- Demographic attributes such as gender and neighborhood showed weak or inconsistent influence

---

## 📊 Key Takeaways
- Operational factors outweigh demographic factors in predicting no-shows
- Long waiting periods are a critical driver of missed appointments
- Messaging strategies appear reactive rather than preventative
- Data concentration at short waiting times requires cautious interpretation of extremes

---

## 🚀 Next Steps (Optional)
- Predictive modeling for no-show probability
- Feature importance analysis
- Time-series trends
- Dashboard development

---

## 👩‍💻 Author
Kratika  
Data Analytics & Python

