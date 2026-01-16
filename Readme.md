# Task 2: Data Cleaning & Missing Value Handling

## 📌 Objective
The goal of this task is to analyze a dataset for missing values, apply appropriate data cleaning techniques, and validate the dataset quality before and after cleaning.

---

## 🛠 Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 📂 Dataset
- Housing Dataset (`Housing.csv`)

---

## 🔄 Steps Performed

1. Loaded the dataset and explored its structure using basic inspection methods.
2. Identified missing values using `.isnull().sum()`.
3. Visualized missing value patterns using a bar chart.
4. Separated numerical and categorical features.
5. Applied median imputation strategy for numerical features (if required).
6. Applied mode imputation strategy for categorical features (if required).
7. Checked for columns with extremely high missing values.
8. Validated the dataset after cleaning.
9. Compared dataset quality before and after cleaning.

---

## 📊 Observations

- No missing values were found in the dataset during the initial inspection.
- Since the dataset was already clean, no imputation or column removal was required.
- A before vs after comparison confirmed zero missing values in all columns.
- The dataset is consistent, complete, and ready for machine learning.

---

## ✅ Final Outcome
The task successfully validated the dataset quality and demonstrated proper data preprocessing and validation techniques.