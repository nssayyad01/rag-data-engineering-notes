# OLTP vs OLAP

OLTP (Online Transaction Processing) systems run the day-to-day operations of a business, such as placing an order or updating a customer address.
They handle many small and fast reads and writes, and their tables are usually normalized.
OLAP (Online Analytical Processing) systems are built for analysis. They run complex queries that aggregate large amounts of historical data.
OLAP workloads have fewer but heavier reads, and the data is often stored in denormalized designs such as a star schema.
A data warehouse is a typical OLAP system, while the application database behind a website is a typical OLTP system.
