# Data Warehouse vs Data Lake

A data warehouse stores structured and cleaned data. The schema is defined before the data is loaded (schema-on-write), which makes SQL analytics fast and reliable.
A data lake stores raw data in any format, such as structured tables, JSON files, logs, images, and documents. Cloud object storage like AWS S3 is commonly used for it.
In a data lake the schema is applied only when the data is read (schema-on-read).
Lakes are cheap and flexible, but the data can become messy without good governance.
A lakehouse tries to combine both ideas by adding warehouse-style tables and management on top of lake storage.
