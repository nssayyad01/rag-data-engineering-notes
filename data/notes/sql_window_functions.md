# SQL Window Functions

A window function performs a calculation across a set of rows that are related to the current row. Unlike GROUP BY, it does not collapse the rows into one.
It is written with an OVER clause. PARTITION BY splits the rows into groups, and ORDER BY sets the order inside each group.
ROW_NUMBER and RANK assign a position to each row within its group.
SUM() OVER (ORDER BY ...) can be used to calculate a running total.
LAG and LEAD let a row read a value from the previous or the next row, which is useful for comparing periods.
