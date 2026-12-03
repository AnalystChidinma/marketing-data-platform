# Marketing Data Platform
A dbt analytics project on Databricks that combines Facebook and Snapchat advertising data into a consistent, tested campaign-performance model. 
The project uses Unity Catalog for environment separation and GitHub Actions for SQL linting and dbt CI validation.

## Project objective

Provide a unified dataset for analyzing advertising spend, impressions, clicks, click-through rate (CTR), cost per click (CPC), and cost per thousand impressions (CPM) across Facebook and Snapchat. 
The transformations retain source-currency information and explicitly identify incomplete performance metrics.

## Technology stack

- Databricks / Unity Catalog: source data, transformation targets, and isolated CI schemas
- dbt Core 1.12.5 / dbt-databricks 1.12.7: SQL modeling, dependencies, tests, and generated documentation
- GitHub Actions: pull-request checks, SQL linting, and dbt builds
- SQLFluff: Databricks SQL style checks
- uv: Python dependency and command management
- Elementary dbt package: included among project dependencies for observability integration
  
Other installed dbt packages include dbt_utils, dbt_expectations, dbt_project_evaluator, and dbt_date.

## Architecture

<img width="963" height="601" alt="image" src="https://github.com/user-attachments/assets/62f85f9c-d534-4b8b-9d8e-7069e44bda2a" />

## KPI definitions
- CTR (%) = clicks / impressions * 100 when clicks are complete and impressions are positive and complete.
- CPC = spend / clicks when clicks are complete and positive.
- CPM = spend / impressions * 1000 when impressions are complete and positive.
  
Rates are calculated after aggregation, not by averaging advertisement-level rates. Undefined or incomplete ratios remain NULL.

## Source data and modeling decisions
## Dataset grain
- Facebook performance: one row per ad_id and ad_date.
- Snapchat performance: one row per ad_id, ad_date, and country_code.
- Final mart: one row per date, platform, account, campaign, and currency.

  
