# Kazem El Seblani
**Data & Analytics Engineer** | Greater Montréal, QC

I build and automate cloud data pipelines, design validated data models, and deliver BI dashboards for decision-makers. 12+ years across UN agencies and international NGOs.

## Stack

- **Cloud and data platforms:** Azure, Microsoft Fabric, AWS (Glue, S3, Redshift), GCP (BigQuery), Databricks
- **Languages:** SQL, Python (Pandas, PySpark)
- **BI and visualization:** Power BI, Tableau, Looker Studio
- **Orchestration and DevOps:** Apache NiFi, Airflow, Terraform, Git, CI/CD, Azure DevOps

## Featured projects

### [aws-earthquake-data-pipeline](https://github.com/kazemseblani/aws-earthquake-data-pipeline)
![CI](https://github.com/kazemseblani/aws-earthquake-data-pipeline/actions/workflows/ci.yml/badge.svg)
Scheduled ELT pipeline on AWS: a public API lands in S3, is cleaned with PySpark on Glue, and is loaded into a Redshift star schema with automated data quality checks. Infrastructure as code with Terraform, tests and CI with GitHub Actions.

`Python` `PySpark` `AWS Glue` `Redshift` `Terraform` `GitHub Actions`

### [montreal-311-dbt-powerbi](https://github.com/kazemseblani/montreal-311-dbt-powerbi)
![CI](https://github.com/kazemseblani/montreal-311-dbt-powerbi/actions/workflows/ci.yml/badge.svg)
Analytics engineering on the City of Montréal's open 311 data (3.3M contacts). A dbt project on DuckDB builds a tested star schema with two fact tables at different grains, seeds for reference mappings and a reconciliation test, with a Power BI report on top. CI runs the build on a synthetic sample, and the dbt docs are published on GitHub Pages.

`dbt` `DuckDB` `Power BI` `SQL` `GitHub Actions`

### [BIXI Montréal lakehouse on Databricks](https://github.com/kazemseblani/bixi-databricks-lakehouse)
![CI](https://github.com/kazemseblani/bixi-databricks-lakehouse/actions/workflows/ci.yml/badge.svg)

Medallion pipeline (bronze, silver, gold) on Databricks Free Edition using BIXI open trip data. Auto Loader ingests raw CSVs incrementally into Delta tables in Unity Catalog. Silver applies typing, data quality rules, deduplication and a quarantine table for rejected rows. Gold is a star schema with integrity checks, orchestrated as a multi-task job, with a dashboard on top. The silver logic has pytest unit tests that run in GitHub Actions.

`Databricks` `Delta Lake` `Unity Catalog` `Auto Loader` `PySpark` `SQL` `pytest` `GitHub Actions`

### [montreal-311-weather-bigquery](https://github.com/kazemseblani/montreal-311-weather-bigquery)
![CI](https://github.com/kazemseblani/montreal-311-weather-bigquery/actions/workflows/ci.yml/badge.svg)

Does weather drive demand for Montréal's 311 service? Python loaders bring 3.3M 311 contacts and five years of daily Open-Meteo weather into BigQuery, and dbt builds tested staging views and marts. A [Looker Studio dashboard](https://datastudio.google.com/reporting/b0d16203-b8f1-4f73-82db-8cb44be07021) shows the answer: total volume barely moves once season is removed, while specific services such as snow clearing and waste collection do react. pytest and `dbt parse` run in GitHub Actions.

`BigQuery` `dbt` `Python` `SQL` `Looker Studio` `pytest` `GitHub Actions`

## Languages

English (C1), French (B2), Arabic (native)

