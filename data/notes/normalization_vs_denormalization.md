# Normalization vs Denormalization

Normalization splits data into many related tables so that each fact is stored only once. This reduces redundancy and helps keep the data consistent, which is why it is common in OLTP systems.
Denormalization combines data into fewer and wider tables. Some values are repeated, but queries need fewer joins and run faster.
Analytical systems often use denormalized designs, such as a star schema, because read speed matters more than avoiding repetition.
The trade-off is that denormalized data takes more storage and is harder to update consistently.
