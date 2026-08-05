# PAN Data Validation & Quality Analysis

A Python-based data cleaning and validation project that processes PAN number records from an Excel dataset, applies data quality checks and validation rules using Pandas and Regular Expressions, and generates a structured Excel report containing validation results and summary statistics.

## 📌 Project Overview

The objective of this project is to clean, validate, and analyze PAN number data from an Excel dataset.

The project demonstrates a practical data quality and validation workflow:

**Excel Dataset → Data Cleaning → Missing Value Handling → Duplicate Detection → PAN Validation → Summary Analysis → Excel Output**

The validation process checks PAN numbers against multiple rules and classifies each record as **Valid** or **Invalid**.

## 🛠️ Tech Stack

- Python
- Pandas
- Regular Expressions (`re`)
- Jupyter Notebook
- Microsoft Excel

## 📂 Dataset

The input dataset contains PAN number records stored in an Excel file.

### Input File

```text
PAN Number Validation Dataset.xlsx
````

The primary column used for validation is:

```text
Pan_Numbers
```

## 🧹 Data Cleaning & Preprocessing

Before validation, the PAN data was cleaned and standardized using Pandas.

The following preprocessing steps were performed:

* Loaded the Excel dataset using `pd.read_excel()`.
* Converted PAN values to Pandas string type.
* Removed leading and trailing whitespace using `.str.strip()`.
* Standardized PAN values to uppercase using `.str.upper()`.
* Identified empty and missing PAN values.
* Replaced empty strings with `pd.NA`.
* Removed records with missing PAN numbers.
* Checked the number of records and unique PAN values.
* Identified duplicate PAN numbers.
* Removed duplicate PAN numbers while retaining the first occurrence.

### Example Cleaning Code

```python
df['Pan_Numbers'] = (
    df['Pan_Numbers']
    .astype('string')
    .str.strip()
    .str.upper()
)
```

Empty PAN values were converted to missing values and removed from the validation dataset:

```python
df = (
    df.replace({'Pan_Numbers': ''}, pd.NA)
      .dropna(subset=['Pan_Numbers'])
)
```

## 🔍 PAN Validation Rules

Each PAN number is validated using a custom Python validation function.

A PAN is considered **Valid** only when it satisfies the required validation rules.

### 1. Length Validation

A PAN must contain exactly **10 characters**.

```python
if len(pan) != 10:
    return False
```

### 2. PAN Format Validation

The PAN must follow the required alphanumeric structure:

```text
AAAAA9999A
```

The project uses a Regular Expression to validate this pattern:

```python
r'^[A-Z]{5}[0-9]{4}[A-Z]$'
```

This checks for:

* 5 uppercase alphabetic characters
* 4 numeric digits
* 1 uppercase alphabetic character

Example structure:

```text
ABCDE1234F
```

### 3. Adjacent Repeated Character Check

The project checks whether a PAN contains adjacent repeated characters.

For example:

```text
AABCD
```

contains adjacent repeated characters and is therefore treated as invalid according to the project's validation logic.

The check is implemented using Python's `any()` function.

### 4. Sequential Character Check

The project also checks whether characters form a sequential sequence.

For example:

```text
ABCDE
```

contains sequential characters and is identified by the validation logic.

The check uses character values through Python's `ord()` function together with the `all()` function.

## 🧠 Validation Logic

The validation process combines the different validation checks into a custom function.

Conceptually, the validation workflow is:

```text
PAN Number
    │
    ├── Check Length
    │
    ├── Check PAN Format
    │
    ├── Check Adjacent Repeated Characters
    │
    ├── Check Sequential Characters
    │
    └── Return Validation Status
             │
             ├── Valid
             └── Invalid
```

Each PAN is then classified based on the validation rules.

A new `Status` column is added to the dataset containing the validation result.

## 📊 Validation Summary

After processing the dataset, the project generates summary information including:

* Total Records
* Total Valid Records
* Total Invalid Records
* Total Missing Records

These metrics provide a quick overview of the overall data quality.

## 📤 Output

The validated dataset and summary information are exported to an Excel workbook.

### Output File

```text
PAN VALIDATION RESULTS.xlsx
```

The output workbook contains two sheets.

### 1. PAN VALIDATIONS

Contains the processed PAN records along with their validation status.

Example:

| Pan_Numbers | Status  |
| ----------- | ------- |
| ABCDE1234F  | Valid   |
| AAAAA1234B  | Invalid |
| ABC123      | Invalid |

### 2. SUMMARY

Contains the overall validation statistics.

| Metric                  | Description                                  |
| ----------------------- | -------------------------------------------- |
| Total Processed Records | Total records considered for validation      |
| Total Valid Records     | Records passing the validation rules         |
| Total Invalid Records   | Records failing one or more validation rules |
| Total Missing Records   | Records identified as missing                |

## 📁 Project Structure

```text
PAN-Data-Validation/
│
├── PAN Number Validation Dataset.xlsx
├── PAN_validation.ipynb
├── PAN VALIDATION RESULTS.xlsx
└── README.md
```

## 📚 Python Concepts Demonstrated

This project demonstrates practical application of:

* Pandas
* Data Cleaning
* Data Preprocessing
* Missing Value Handling
* Duplicate Removal
* String Manipulation
* Regular Expressions
* Custom Functions
* Lambda Functions
* `any()`
* `all()`
* `ord()`
* Conditional Logic
* Excel File Handling
* Data Validation
* Data Export

## 🎯 Key Skills Demonstrated

### Data Analysis & Data Quality

* Data Cleaning
* Data Preprocessing
* Data Validation
* Data Quality Checks
* Missing Data Handling
* Duplicate Detection
* Pattern Matching
* Structured Data Validation

### Python

* Python Programming
* Pandas
* Regular Expressions
* String Operations
* Custom Validation Functions
* Conditional Logic

### Reporting

* Excel Data Processing
* Validation Reporting
* Summary Statistics
* Structured Output Generation

## 💡 Key Takeaways

This project demonstrates how Python can be used to build a practical data validation workflow from raw input data to a structured output report.

The workflow includes:

1. Importing raw Excel data.
2. Inspecting and understanding the dataset.
3. Cleaning and standardizing PAN values.
4. Handling missing values.
5. Identifying and removing duplicates.
6. Applying multiple validation rules.
7. Classifying records as valid or invalid.
8. Generating summary statistics.
9. Exporting validation results to Excel.

## 🚀 Future Improvements

The project can be further enhanced by:

* Adding detailed validation reason codes such as:

  * Invalid Length
  * Invalid Format
  * Adjacent Repeated Characters
  * Sequential Characters
* Creating separate columns for each validation rule.
* Adding data-quality percentages and metrics.
* Creating visualizations for valid vs. invalid records.
* Building a Power BI dashboard for validation results.
* Automating the complete input/output workflow.
* Extending the validation framework to other structured identifiers.
* Adding automated test cases for validation functions.

## 📸 Project Output

The final output consists of an Excel workbook containing:

* Cleaned PAN records
* Validation status
* Validation summary
* Data quality statistics

You can add screenshots of the notebook and Excel output here.

Example:

```text
images/
├── data_cleaning.png
├── validation_results.png
└── summary.png
```

## 🎓 Learning Outcomes

Through this project, I strengthened my understanding of:

* Python-based data cleaning
* Pandas data manipulation
* Handling missing and duplicate data
* Regular expressions
* Data validation techniques
* Data quality analysis
* Custom validation functions
* Excel data processing
* Generating structured analytical reports

## 👨‍💻 Author

**Mridul Sharma**

Data Analytics enthusiast skilled in:

**Python | SQL | Excel | Power BI**

### GitHub
(https://github.com/mridulss13)

```
```
