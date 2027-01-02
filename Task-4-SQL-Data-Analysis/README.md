# Task 4 – SQL for Data Analysis

**Organisation:** DataX Labs  
**Intern:** Tushar Singh  
**Database:** SQLite  
**Dataset:** Sample - Superstore

## Project objective
Use SQL to query, filter, join, aggregate and analyse a retail sales dataset. The project includes reusable views and indexes for common analysis queries.

## Dataset overview
- Records: 9,994 order-line records
- Unique orders: 5,009
- Unique customers: 793
- Unique products: 1,862
- Date range: 2014-01-03 to 2017-12-30
- Total sales: $2,297,200.86
- Total profit: $286,397.02

## Repository contents
- `data/` – source CSV and preloaded SQLite database
- `sql/` – SQL analysis queries
- `screenshots/` – query output screenshots
- `results/` – exported CSV query results
- `docs/` – dataset profile and SQL interview answers

## SQL concepts covered
`SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, subqueries, `SUM`, `AVG`, `COUNT`, NULL handling with `COALESCE`, views, indexes and `EXPLAIN QUERY PLAN`.

## How to run
Open `data/superstore.db` in DB Browser for SQLite, select **Execute SQL**, and run `sql/task4_analysis_queries.sql`.

**Compatibility:** The RIGHT JOIN example requires SQLite 3.39.0 or newer. Older versions can rewrite it as a LEFT JOIN with the table order reversed.

**Prepared by:** Tushar Singh  
**Organisation:** DataX Labs
