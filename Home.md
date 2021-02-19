Welcome to the data_curation wiki!

set up:
- Make fake patient data (two ways - long thin and short wide)
- make code to append these data into one table, across multiple named tables longways
- make code to append these data into one table, widthways, using specified joining key and WHERE clause

patient:
- make code to gather patient details in common format across multiple tables (will use the above fake tables, at least one appended long ways, and append these together) (this will use the append longways function from above)
- make code to rank these records based on whether the value will be kept or not. there will need to be one rank for each attribute in the final skinny table
- make code to then sort these patient details and then produce one version of the truth. This sorting algorithm should be open to change based on how a flag is set
- make code to combine patient diagnoses (etc) into one table (will basically need a pivoting algorithm followed by the combine longways function above)
