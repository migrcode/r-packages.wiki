# Standard functions

## purrr::map

### Functionality

You can use `purrr::map` to apply a function to each element of a list or vector.

Examples
```R
map(c(2, 4, 16), sqrt) # take the square root of 2, 4 and 16
map(c(2, 4, 16), function(x) x + 1) # add 1 to each number in the list
```

### Anonymous function

You will often need an anonymous function when using the purrr package. An anonymous function is a function that is created and used, but never assigned to a variable. It takes the following form in base R:

```R
purrr::map(mylist, function(x) x + 1)
```

Or, even shorter when using the syntax of the `purrr` package:

```R
purrr::map(mylist, ~.x + 1)
```

The function would look like:
```R
function(.x) {
  .x + 1
}
```
Note that we used the `map` function of the `purrr` package to apply a function to each element of a list. 

## purrr::reduce

This function iteratively applies a binary function to elements of a vector, accumulating a result.

```R
reduce(c(1, 2, 3, 4, 5), `+`)
```

## purrr::map2

This function applies a binary function to corresponding elements of two lists or vectors.

```R
# Create two vectors
vector1 <- c(1, 2, 3)
vector2 <- c(4, 5, 6)

# Add corresponding elements using map2()
summed_values <- map2(vector1, vector2, `+`)
print(summed_values)
```

## purrr::map_chr(), purrr::map_int(), purrr::map_dbl()

Instead of returning a list, you might want to return an atomic vector. You can use specific functions designed for that purpose:

```R
map_int(c(2, 4, 16), function(x) x + 1L)
```

## purrr::keep(), purrr::discard(), purrr::compact()

In purrr, keep() and discard() are functions used to filter elements from a list or vector based on a logical condition. They allow you to selectively retain or remove elements that satisfy a particular criterion. Here's how they work:

### keep
keep() retains elements from a list or vector that satisfy a specified logical condition. It returns a new list or vector containing only those elements for which the condition is TRUE.

```r
library(purrr)

# List of numbers
numbers <- list(1, 2, 3, 4, 5)

# Keep even numbers
even_numbers <- keep(numbers, function(x) x %% 2 == 0)

print(even_numbers)
```

### compact
compact() removes NULL elements from a list.
It returns a new list with all NULL elements removed, preserving the order of non-NULL elements.

```r
library(purrr)

# List with NULL elements
list_with_nulls <- list(1, NULL, 3, NULL, 5)

# Remove NULL elements
compact_list <- compact(list_with_nulls)

print(compact_list)
```

### discard
discard() removes elements from a list or vector that satisfy a specified logical condition.
It returns a new list or vector containing only those elements for which the condition is FALSE.

```r
library(purrr)

# List of numbers
numbers <- list(1, 2, 3, 4, 5)

# Discard odd numbers
even_numbers <- discard(numbers, function(x) x %% 2 != 0)

print(even_numbers)
```
## purrr::cross2()

In purrr, the cross2() function is used to create a cross-product of two vectors or lists, applying a specified function to each pair of elements.

```r
# All combinations of .x and .y
list1 <- list(a = "Mike", b = "Jenny")
list2 <- list(c = "Lars", d = "Heide")
list3 <- list(a = "Mike", b = "Jenny", c = "Lars", d = "Heide")
cross2(list1, list2)
```
```r
library(purrr)

# Define two vectors
vector1 <- c(1, 2, 3)
vector2 <- c(4, 5, 6)

# Create a cross-product and calculate the sum of each pair
crossed_sum <- cross2(vector1, vector2, `+`)

print(crossed_sum)
```
# Special topics

## Applying function to all columns in a list of data frames

`purrr::map(mylist, ~as.character(.$mpg))`

`purrr::map(mylist, ~mean(.$mpg))`


## Read multiple files into a list of data.tables

```r
library(data.table)
library(purrr)

file_paths <- c("file1.csv", "file2.csv", "file3.csv")
data_tables <- map(file_paths, fread)
```

