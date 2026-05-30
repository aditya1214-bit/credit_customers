# 📊 Customer Credit Risk - Data Cleaning & Profile Analysis

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg?style=for-the-badge&logo=python)](https://www.python.org)
[![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Seaborn](https://img.shields.io/badge/seaborn-%232C5E8A.svg?style=for-the-badge&logo=python&logoColor=white)](https://seaborn.pydata.org)
[![OpenPyXL](https://img.shields.io/badge/excel-openpyxl-green.svg?style=for-the-badge&logo=microsoft-excel)](https://openpyxl.readthedocs.io)

An end-to-end data cleaning, transformation, and profiling pipeline for customer credit risk analysis. This project takes raw customer records, performs systematic cleansing (removing redundancies, handling missing/duplicate records, formatting column structures, and mapping risk profiles), and outputs optimized, high-fidelity datasets in both CSV and Excel formats.

---

## 🔍 Project Overview

The objective of this pipeline is to preprocess and structure customer records to analyze credit risk distributions. By filtering out non-essential categorical attributes and standardizing metrics, the resulting cleaned datasets are ready for downstream machine learning modeling, statistical analysis, or business intelligence reporting.

### 📁 Repository Structure
```text
├── .gitignore               # Excludes python virtual environments, caches, and Jupyter temp checkpoints
├── README.md                # Premium project documentation and user guide
├── requirements.txt         # Complete list of python package dependencies
│
├── credit_customers.csv     # Raw customer credit dataset (1,000 records × 21 columns)
├── data.ipynb               # Jupyter notebook containing the cleaning pipeline and visualization
├── new_data.xlsx            # Cleaned, standardized dataset exported as an Excel file
├── new_data_csv.csv         # Cleaned, standardized dataset exported as a CSV file
└── visualization/           # Directory containing exported high-resolution plot images
    └── class_distribution.png
```

---

## 🛠️ Data Cleaning & Processing Pipeline

The pipeline is implemented sequentially inside `data.ipynb` using `pandas` and visualizes the results with `seaborn`.

### 1. Feature Reduction & Selection
The raw dataset contains 21 features. To focus on core demographic and financial indicators, the following **11 redundant/highly-categorical columns** were removed:
- *checking_status, duration, credit_history, purpose, employment, installment_commitment, personal_status, other_parties, residence_since, property_magnitude, and savings_status.*

### 2. Standardization & Schema Formatting
- **Column Header Capitalization:** Standardized column headers by converting them to camel/sentence-cased strings (e.g., `credit_amount` ➔ `Credit_amount`).
- **Duplicate & Null Handling:**
  - Checked and removed any duplicate rows to prevent statistical skewing (`data.drop_duplicates`).
  - Handled missing values using drop routines (`data.dropna`) ensuring absolute data integrity.
- **Type Conversions:**
  - Cast `Existing_credits` (float) to `Existing_credit` (integer) for precise representation.
  - Engineered a binary indicator `class` from the categorical `Class` column using a lambda mapping:
    - `"good"` ➔ `1`
    - `"bad"` ➔ `0`

### 3. Visual Profiling
- Generated a risk class distribution countplot using `seaborn` to check class balance between *Good* (1) and *Bad* (0) credit customers.

### 4. Automated Exports
Exports the fully cleaned dataset into two formats without row indices:
- **Excel Spreadsheet:** `new_data.xlsx` (via `openpyxl` engine)
- **CSV Flat-file:** `new_data_csv.csv`

---

## 📊 Cleaned Schema Specification

The final generated datasets (`new_data_csv.csv` & `new_data.xlsx`) adhere to the following schema:

| Column Name | Data Type | Description |
| :--- | :---: | :--- |
| **Credit_amount** | Float | Total credit amount requested by the customer |
| **Age** | Float | Age of the customer in years |
| **Other_payment_plans** | String | Active payment plans elsewhere (e.g., None, Bank, Stores) |
| **Housing** | String | Housing ownership status (e.g., Rent, Own, For Free) |
| **Existing_credits** | Float | Original float representation of existing credits at this bank |
| **Job** | String | Employment category (e.g., Skilled, Unskilled, Management) |
| **Num_dependents** | Float | Number of people being financially supported |
| **Own_telephone** | String | Indicates if the customer has registered a telephone number |
| **Foreign_worker** | String | Indicates if the customer is a foreign worker |
| **Class** | String | Original categorical risk assignment (`good` / `bad`) |
| **class** | Integer | Engineered binary risk class (`1` for good, `0` for bad) |
| **Existing_credit** | Integer | Standardized integer count of existing credits |

---

## 🚀 Getting Started

Follow these steps to set up your local environment and run the pipeline:

### Prerequisites
Ensure you have **Python 3.8 or higher** installed on your system.

### 1. Clone or Download the Project
Download this repository to your local machine and navigate to the project directory:
```bash
cd new
```

### 2. Set Up a Virtual Environment (Recommended)
Creating a virtual environment keeps your global Python installation clean:
```bash
# On Windows
python -m venv .venv
.venv\Scripts\activate

# On macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
Install all the required python packages using `requirements.txt`:
```bash
pip install -r requirements.txt
```

### 4. Launch the Jupyter Notebook
Start the Jupyter interface to view, edit, or execute the cleaning notebook:
```bash
jupyter notebook data.ipynb
```
*Alternatively, you can open and run `data.ipynb` directly inside **Visual Studio Code** or **Google Colab**.*

---

## 🎨 Visualization Preview
The pipeline plots the credit risk distribution to help understand dataset skewness:

![Credit Risk Class Distribution](visualization/class_distribution.png)

* **Risk Class "Good" (1)** has a significantly higher count compared to **Risk Class "Bad" (0)**, highlighting a typical imbalanced class distribution common in credit risk profiling.

---

## 📄 License
This project is open-source and available under the **MIT License**.
