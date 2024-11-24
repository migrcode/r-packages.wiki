```r
# Define the file paths (adjust the directory as needed)
files <- list.files(path = "path/to/directory", pattern = "*.csv", full.names = TRUE)

# Use Map() to read files and add a "Source" column
read_with_source <- function(file) {
  df <- read.csv(file)
  df$Source <- basename(file)  # Add the filename as a column
  return(df)
}

# Apply the function to all files
data_list <- Map(read_with_source, files)

# Combine all data frames into one
combined_data <- do.call(rbind, data_list)

# View the result
print(combined_data)
```