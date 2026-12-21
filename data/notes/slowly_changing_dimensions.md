# Slowly Changing Dimensions (SCD)

Slowly changing dimensions are a way to handle changes in dimension attributes over time, for example when a customer moves to a new city.
Type 1 overwrites the old value with the new one, so no history is kept.
Type 2 adds a new row for the new version of the record. It usually has start and end dates and a current-record flag, so full history is preserved.
Type 3 adds a new column that stores the previous value, so only limited history is kept.
Type 2 is the most common choice when the business needs to report on how things looked in the past.
