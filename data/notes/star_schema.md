# Star Schema

A star schema is a data warehouse design with one central fact table surrounded by dimension tables.
The fact table stores measurable values (measures) such as sales amount and quantity.
The dimension tables describe the context, such as customer, product, and date.
The fact table connects to each dimension table through foreign keys.
This design makes analytical queries simpler and faster.