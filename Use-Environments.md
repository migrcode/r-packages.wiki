### Store data.tables in dedicated environments

Create a dedicated environment to store your data tables. By this, you remove clutter in the global environment.

```r
library(data.table)

generate_data_table <- function() {
    # Generate a data.table
    data <- data.table(a = 1:10, b = 11:20)
    return(data)
}

# Create a new environment
data_env <- new.env()

# Store data tables in the environment
for (i in 1:30) {
    assign(paste0("dt", i), generate_data_table(), envir = data_env)
}

# Access a data.table from the environment
data_env$dt1
```