## Numeric vectors

- `floor(x)` rounds down to nearest integer.
- `ceiling(x)` rounds up
- `trunc(x)` rounds towards zero
- `round(x)`rounds towards nearest number

## Logical vectors

R checks equality with a small tolerance using `all.equal`:
```r
all.equal(0.1+0.1+0.1, 0.3)
```

## Lists and attributes

`Unlust()` to convert a list to a vector. 


## Vector indexing

- `x[1]` first element of a vector
- `y[-1]` all but first element of a vector
- `x[c(1, length(x)]` first and last element of a vector

## Character vectors

- `r"(...)"`
- `paste()` for concatenate or collapse into a single string.
- `sprintf()` turns atomic vectors into strings
- `readLines()` to read text data into memory, representing as character vector.
- `writeLines()` as equivalent for writing
- `grepl()` to search for fixed patterns
- `agrepl()` approximate matches based on Levenshtein distance.
- `grepl(..., perl = TRUE)` you can use regex
- `sub()` replaces first matches to a pattern
- `gsub()` replaces all matches to a pattern
- `strsplit()` to divide each string into chunks
- `substring()` to extract parts of a string
- `toupper()` / `tolower()` uppercase, lowercase
- `chartr()` to replace specific characters
- `suppressPackageStartupMessages()`

## Functions

- `{}` group many calls that are to be evaluated one after another by curly braces.
- `do.call()` 
- `system2` to call external functions
- `stopifnot()` if any condition in `stopifnot` fails, R throws an error.
- `browser()` function for debugging

