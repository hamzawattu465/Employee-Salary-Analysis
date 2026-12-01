# Employee Salary Analysis

An Excel project exploring employee salaries, experience levels,
department performance scores, and employee distribution across cities.

## Dataset

This project uses AI-generated synthetic data representing a fictional
company in Pakistan. It contains no real employee information.

- 500 employees after removing duplicates
- 6 departments across 6 cities
- Monthly salaries in Pakistani rupees (PKR)
- 6 missing salaries and 8 missing performance scores

## Tools and Techniques

- Microsoft Excel
- Data cleaning using TRIM and PROPER
- Experience groups created using IF
- PivotTables for summaries and comparisons
- Charts and an Excel summary dashboard

## Data Cleaning

- Removed 10 duplicate records from the original 510 records.
- Removed extra spaces from department names.
- Standardized city names.
- Retained missing salaries and performance scores as blanks.
- Excluded missing values from the respective averages.

## Key Findings

- IT had the highest average monthly salary at PKR 149,931,
  approximately 25.3% above Customer Support at PKR 119,643.
- Average monthly salary increased across experience groups:
  - Under 3 years: PKR 81,558
  - 3 to under 8 years: PKR 104,284
  - 8+ years: PKR 155,954
- Islamabad had the most employees: 99, or 19.8% of the workforce.
- Overall average monthly salary was PKR 130,342,
  based on 494 available salary records.
- Overall average performance score was 2.91 out of 5,
  based on 492 available scores.

## Project Files

- [Excel workbook](Employee_Salary_Analysis.xlsx):
  Raw data, cleaned data, PivotTables, findings, and dashboard.
- [Dashboard PDF](Employee_Salary_Dashboard.pdf):
  Visual summary of the analysis.
- [Report PDF](Employee_Salary_Report.pdf):
  Methods, findings, and limitations.

## Limitations

This dataset is synthetic. Its patterns do not represent a real company
or labour market. Salaries were generated partly using department and
experience, so the observed relationships reflect the dataset design.

Charts use copied summary values and need updating if the source
PivotTables change.

## Author

Ali Hamza
[LinkedIn](https://www.linkedin.com/in/ali-hamza-8a34a1362)
