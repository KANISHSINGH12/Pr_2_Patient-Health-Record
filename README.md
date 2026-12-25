# 🏥 Patient Health Records – Data Cleaning & Preprocessing

## 📌 Project Overview
This project focuses on cleaning and preprocessing a Patient Health Records dataset using Python. The main objective is to identify and handle missing values, detect and treat outliers, and prepare a high-quality dataset for further analysis and machine learning.

## 📂 Dataset Information
- **Dataset Name:** Patient Health Records
- **Records:** 1,000 Patients
- **Format:** CSV
- **Features:** 9 Columns

### Dataset Columns
| Column Name | Description |
|---|---|
| patient_id | Unique Patient ID |
| age | Patient Age |
| gender | Male / Female |
| region | North / South / East / West |
| bmi | Body Mass Index |
| blood_pressure | Blood Pressure |
| cholesterol | Cholesterol Level |
| glucose | Fasting Glucose Level |
| disease_risk | 0 = Low Risk, 1 = High Risk |

## 🛠️ Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook / Google Colab

## 🔍 Project Tasks

### 1. Handling Missing Values
Identified missing values and calculated missing value percentages.

Applied the following techniques:
- Mean Imputation
- Median Imputation
- Most Frequent Imputation
- Random Sample Imputation
- Missing Indicator
- KNN Imputer
- MICE (Multiple Imputation by Chained Equations)

### 2. Outlier Detection & Treatment
Applied different statistical techniques to detect and handle outliers:

- **Z-Score Method:** Detected extreme Cholesterol and Glucose values.
- **IQR Method:** Identified unusual BMI values.
- **Percentile Method:** Capped values below the 1st and above the 99th percentile.
- **Winsorization:** Capped extreme values instead of deleting records.

### 3. Data Comparison
Compared the dataset before and after cleaning using:
- Dataset Shape
- Missing Values Summary
- Descriptive Statistics
- Boxplots
- Before vs After Outlier Analysis

### 4. Final Cleaned Dataset
Created a final cleaned dataset by:
- Treating missing numerical values using MICE.
- Filling categorical missing values using mode imputation.
- Handling extreme values using Winsorization.
- Checking data consistency and completeness.

## 📊 Key Findings
- Missing values were identified and treated.
- Multiple imputation techniques were compared.
- Outliers were detected using statistical methods.
- Winsorization helped preserve records while capping extreme values.
- The final dataset became suitable for further analysis.

## 📁 Project Structure

```text
Patient-Health-Records/
│
├── patient_health_records_dataset.csv
├── Final_Cleaned_Patient_Records.csv
├── Patient_Imputation_Results.xlsx
├── Outlier_Treatment_Results.xlsx
├── Patient_Health_Records.ipynb
│
└── README.md
```

## 🎯 Learning Outcomes
- Understanding missing value handling techniques.
- Learning statistical outlier detection methods.
- Applying KNN and MICE imputation.
- Understanding Percentile Capping and Winsorization.
- Performing data cleaning using Python.
- Preparing datasets for Machine Learning.

## 📝 Conclusion
This project demonstrates the importance of data cleaning and preprocessing in data analytics. By applying different missing value imputation and outlier treatment techniques, the Patient Health Records dataset was prepared for further statistical analysis and machine learning applications.

**Note:** This project uses a synthetic dataset for educational and analytical purposes. It does not contain real patient medical records.

---

⭐ **If you find this project useful, feel free to explore and learn from it!**
