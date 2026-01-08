
# FlexiMart Data Architecture Project

**Student Name:** [Dipti Naphade]
**Student ID:** [bitsom_ba_25072061]
**Email:** [dipsrulz@gmail.com]
**Date:** 2026-01-06

## Project Overview
I have developed a comprehensive data architecture for FlexiMart to transition from a messy, manual data system to a modern, scalable infrastructure. This project includes an automated ETL pipeline to clean retail data, a flexible NoSQL product catalog for diverse inventory, and a Star Schema Data Warehouse designed for high-level business intelligence and historical sales analysis.

---

## Project Structure

### Part 1: Relational Database & ETL
- `etl_pipeline.py`: Python script that cleans raw CSV data, handles missing values, and removes duplicates.
- `schema_documentation.md`: Full ERD description and 3NF normalization justification.
- `business_queries.sql`: SQL queries answering basic customer and product questions.
- `data_quality_report.txt`: Automated report summarizing the cleaning results.

### Part 2: NoSQL Analysis (MongoDB)
- `nosql_analysis.md`: Theory report on why FlexiMart needs NoSQL for diverse product attributes.
- `mongodb_operations.js`: Practical implementation of 5 MongoDB operations including complex aggregations.
- `products_catalog.json`: The flexible JSON dataset used for the NoSQL implementation.

### Part 3: Data Warehouse & Analytics
- `star_schema_design.md`: Documentation explaining the Star Schema grain, surrogate keys, and data flow.
- `warehouse_schema.sql`: DDL script to create Fact and Dimension tables.
- `warehouse_data.sql`: INSERT statements for 40+ realistic sales transactions.
- `analytics_queries.sql`: Advanced OLAP queries for drill-down, product performance, and customer segmentation.

---

## How to Run
1. **Part 1**: Run `etl_pipeline.py` to process the raw CSVs into the SQLite database.
2. **Part 2**: Use a MongoDB shell or Compass to import `products_catalog.json` and run the `.js` queries.
3. **Part 3**: Execute `warehouse_schema.sql` followed by `warehouse_data.sql` in a MySQL environment, then run the analytical queries.
