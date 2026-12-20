

\# OAS Data Migration \& ETL Pipeline



\## Project Overview



This project demonstrates an end-to-end ETL (Extract, Transform, Load) pipeline designed to migrate Old Age Security (OAS) statistical data into a relational database.



The objective is to ensure data quality, consistency, accuracy and integrity throughout the migration process while implementing validation, reconciliation and performance monitoring.



\## Project Objectives



\- Extract data from a CSV source.

\- Clean, transform and standardize data.

\- Identify missing values, duplicates and inconsistencies.

\- Apply data validation and business rules.

\- Load transformed data into a relational database.

\- Reconcile source and target data.

\- Generate data quality and migration performance reports.



\## Pipeline Architecture



!\[ETL Pipeline Architecture](migration\_architecture.png)



\## Technologies Used



\- Python

\- Pandas

\- SQL

\- SQLite

\- Jupyter Notebook

\- CSV

\- Git and GitHub



\## Dataset



The project uses Old Age Security (OAS) Monthly Statistics, a Canadian public statistical dataset.



The source dataset contains approximately 2,720 records, including information related to:



\- Reporting periods

\- Provinces and territories

\- Age-based benefit rates

\- Gender

\- OAS and GIS beneficiary counts

\- OAS and GIS payment amounts



\*\*Source:\*\* Employment and Social Development Canada (ESDC)



\[Old Age Security Monthly Statistics](https://open.canada.ca/data/en/dataset/7ca30e18-619a-457a-8ee2-b9cc78938cad)



\*\*Data licence:\*\* Open Government Licence - Canada



\## ETL Process



\### 1. Extraction



\- Import the source CSV dataset.

\- Inspect the data structure and column types.

\- Perform initial data profiling.

\- Identify missing values and potential inconsistencies.



\### 2. Transformation



\- Standardize column names.

\- Convert data types.

\- Standardize date formats.

\- Handle missing values.

\- Apply business rules.

\- Prepare data for database integration.



\### 3. Loading



\- Connect to a relational database.

\- Create the target table.

\- Load transformed records.

\- Verify the integrity of the loaded data.



\### 4. Data Validation and Reconciliation



\- Compare source and target records.

\- Identify missing or inconsistent records.

\- Verify data completeness and accuracy.

\- Check for duplicate records.

\- Generate validation reports.



\### 5. Monitoring and Reporting



The pipeline includes reporting files designed to monitor migration quality and performance:



\- Source data quality report

\- Migration validation report

\- Migration KPI report



\## Project Structure



&#x20;   etl-data-migration/

&#x20;   ├── data/

&#x20;   │   ├── source/

&#x20;   │   │   └── OAS\_Monthly\_Statistics.csv

&#x20;   │   └── processed/

&#x20;   │       └── OAS\_transformed.csv

&#x20;   ├── database/

&#x20;   ├── reports/

&#x20;   │   ├── migration\_kpis.csv

&#x20;   │   ├── migration\_validation.csv

&#x20;   │   └── source\_quality.csv

&#x20;   ├── migration\_architecture.png

&#x20;   ├── OAS\_ETL\_Pipeline.ipynb

&#x20;   ├── requirements.txt

&#x20;   ├── .gitignore

&#x20;   └── README.md



\## How to Run the Project



1\. Clone the repository.

2\. Install the required Python dependencies.

3\. Open OAS\_ETL\_Pipeline.ipynb in Jupyter Notebook.

4\. Run the notebook cells sequentially.

5\. Review the transformed data and migration reports.



\## Migration Results



| Metric | Result |

|---|---:|

| Source records | 2,720 |

| Target records | 2,720 |

| Record completeness | 100% |

| Duplicate primary keys | 0 |

| Numerical discrepancies | 0 |

| Record-level integrity | Passed |

| Source file integrity (SHA-256) | Passed |

| Post-migration validation checks | 4/4 passed |





\## Future Improvements



\- Automate pipeline execution and scheduling.

\- Implement automated data quality tests.

\- Improve logging and exception handling.

\- Develop incremental loading capabilities.

\- Explore cloud-based deployment.

\- Create an interactive dashboard for migration KPIs.



\## Author



Sarah Riabi



Applied Data Science | Data Analytics | Business Intelligence



