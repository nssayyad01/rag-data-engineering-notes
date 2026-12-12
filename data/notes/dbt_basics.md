# dbt Basics

dbt (data build tool) transforms data inside the warehouse. It handles the "T" in ELT.
Each dbt model is a SQL SELECT query that builds a table or a view.
The ref() function lets one model reference another, and dbt works out the build order automatically.
dbt tests check data quality, for example unique and not_null.