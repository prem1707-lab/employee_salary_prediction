# employee_salary_prediction
it consists of sample projects about data analytics and data science 


# 📘 Employee Dataset – README

## 📌 Overview

This project contains a simple **Employee Management dataset** that stores basic information about employees such as ID, name, age, department, and salary.
It can be used for **data analysis, SQL practice, Pandas operations, and visualization tasks**.

---

## 📂 Dataset Name

**employee_table**

---

## 📊 Table Structure

| Column Name | Data Type | Description                 |
| ----------- | --------- | --------------------------- |
| Employee_ID | Integer   | Unique ID for each employee |
| Name        | String    | Employee name               |
| Age         | Float     | Employee age                |
| Department  | String    | Department name             |
| Salary      | Float     | Monthly salary              |

---

## 📄 Sample Data

| Employee_ID | Name  | Age | Department | Salary |
| ----------- | ----- | --- | ---------- | ------ |
| 101         | Anil  | 25  | IT         | 45000  |
| 102         | Sneha | 28  | HR         | 38000  |
| 103         | Ravi  | 28  | IT         | 50000  |
| 104         | Pooja | 26  | Finance    | 42000  |
| 105         | Anil  | 25  | IT         | 45000  |

---

## 🎯 Possible Use Cases

You can practice:

### ✅ SQL Queries

* Find highest salary
* Group by department
* Remove duplicates
* Average salary by department
* Employee count per department

### ✅ Pandas Operations

* Data cleaning
* Duplicate detection
* Filtering
* Sorting
* Aggregation

### ✅ Data Visualization

* Salary distribution
* Department-wise employee count
* Age histogram

---

## 🧹 Data Notes

* No missing values present
* Duplicate employee record exists (Anil appears twice)
* Suitable for beginner-level practice

---

## 🛠 Example Code (Pandas)

```python
import pandas as pd

df = pd.read_csv("employee.csv")

# Remove duplicates
df = df.drop_duplicates()

# Average salary by department
print(df.groupby("Department")["Salary"].mean())
```

---

## 🚀 Skills Practiced

* Data Cleaning
* Exploratory Data Analysis (EDA)
* SQL Practice
* Pandas
* Visualization

---

## 📁 File Format

* CSV (.csv)
* Excel (.xlsx)
* Database Table (SQL)


