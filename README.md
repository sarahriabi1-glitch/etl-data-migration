# OAS Data Migration & ETL Pipeline

## Project Overview

This project is an end-to-end ETL (Extract, Transform, Load) proof of concept that simulates the migration of Old Age Security (OAS) statistical data from a CSV source into a relational SQLite database.

The objective is to preserve data quality, consistency and integrity throughout the migration through data profiling, business-rule validation, conditional upsert and post-migration reconciliation.

## Pipeline Architecture

![ETL Pipeline Architecture](migration_architecture.png)

## Migration Results

| Metric | Result |
| --- | ---: |
| Source records | 2,720 |
| Target records | 2,720 |
| Record count completeness | 100% |
| Duplicate primary keys | 0 |
| Numerical discrepancies (reconciliation) | 0 |
| Record-level integrity | Passed |
| Source file integrity (SHA-256) | Passed |
| Post-migration validation checks | 4/4 passed |

These results reflect the tested dataset, covering April 2025 through November 2026.

## Technologies

- Python and Pandas
- SQL and SQLite
- Jupyter Notebook
- CSV
- Git and GitHub

## Dataset

The dataset contains monthly aggregate statistics on Old Age Security (OAS) and the Guaranteed Income Supplement (GIS), including the reporting month, province or territory, age group, gender, beneficiary counts and payment amounts.

- **Source:** Employment and Social Development Canada (ESDC)
- **Dataset:** [Old Age Security Monthly Statistics](https://open.canada.ca/data/en/dataset/7ca30e18-619a-457a-8ee2-b9cc78938cad)
- **Data licence:** Open Government Licence – Canada
- **Dataset size:** 2,720 rows and 8 columns

The data are aggregate statistics, not individual beneficiary records. Monthly totals are preserved during migration; care must be taken not to double-count totals and detailed records in subsequent analyses.

## ETL Process

### 1. Extraction

- Import the CSV source and preserve the original values.
- Calculate a SHA-256 fingerprint of the source file.
- Inspect the dataset structure, column types and missing-value indicators.

### 2. Data Quality and Transformation

- Check for duplicate records and composite keys.
- Validate numerical values, non-negative counts and payment amounts.
- Verify consistency between beneficiary counts and payment amounts.
- Preserve intentionally blank age and gender values for monthly total records.
- Standardize column names, dates and data types.
- Export the transformed dataset.

### 3. Loading

- Create a relational target table with a composite primary key and non-negative value constraints.
- Insert new records and update changed records using conditional SQL upsert.
- Use transactions to support reliable loading.

### 4. Validation and Reconciliation

- Compare source and target record counts.
- Reconcile numerical totals.
- Compare records at the individual row level.
- Verify that the original source file has not changed using SHA-256.

### 5. Reporting

The notebook generates a migration validation report. The repository also includes supporting migration KPI and source quality report files.

## Project Structure

```text
etl-data-migration/
├── data/
│   ├── source/
│   │   └── OAS_Monthly_Statistics.csv
│   └── processed/
│       └── OAS_transformed.csv
├── reports/
│   ├── migration_kpis.csv
│   ├── migration_validation.csv
│   └── source_quality.csv
├── migration_architecture.png
├── OAS_ETL_Pipeline.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

The SQLite database directory and database file are created locally by the notebook and excluded from version control.

## How to Run the Project

1. Clone the repository and navigate to its root directory.

   ```bash
   git clone https://github.com/sarahriabi1-glitch/etl-data-migration.git
   cd etl-data-migration
   ```

2. Install the Python dependencies.

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Launch Jupyter Notebook.

   ```bash
   jupyter notebook OAS_ETL_Pipeline.ipynb
   ```

4. Run the notebook cells sequentially from the beginning.
5. Review the SQLite database, transformed CSV and migration validation report.

## Future Improvements

- Automate pipeline execution and scheduling.
- Implement automated data quality tests.
- Improve logging and exception handling.
- Extend incremental loading and monitoring capabilities.
- Explore cloud-based deployment.
- Create an interactive dashboard for migration KPIs.

## Author

Sarah Riabi

Applied Data Science | Data Analytics | Business Intelligence
