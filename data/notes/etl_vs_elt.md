# ETL vs ELT

ETL stands for Extract, Transform, Load. Data is extracted from the source, transformed in a separate processing engine, and only then loaded into the warehouse.
ELT stands for Extract, Load, Transform. Raw data is loaded into the warehouse first, and the transformation happens inside the warehouse using its own compute.
Modern cloud warehouses such as Snowflake and BigQuery make ELT popular because they scale easily.
ELT keeps the raw data available, so transformations can be changed and re-run later.
ETL is still useful when data must be cleaned or masked before it lands in the warehouse.
