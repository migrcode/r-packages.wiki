```r
# Define a function that may produce an error
problematic_function <- function(x) {
  if (x < 0) {
    stop("Negative value error!")  # This will throw an error
  } else {
    return(sqrt(x))
  }
}

# Use tryCatch to handle the potential error
result <- tryCatch(
  {
    # Code that might throw an error
    value <- problematic_function(-1)
    paste("The result is:", value)
  },
  error = function(e) {
    # Code to handle the error
    paste("An error occurred:", e$message)
  },
  finally = {
    # Code that should always be executed (optional)
    message("Execution completed.")
  }
)

# Print the result
print(result)
```