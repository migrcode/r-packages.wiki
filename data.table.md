# 1. Basics

### What is the data.table package?

* The `data.table` package is an extension of the data.frame package.
* The `data.table` package is an extremely fast and memory efficient package for transforming data in R.
* It has a fast file reader, is very fast when it comes to adding/updating/deleting columns

### Why is data.table extremely fast?

### Basic usage

**dt[i, j, by]**
* Take data.table **dt**, 
* subset rows using **i** and
* manipulate columns with **j**, 
* grouped according to **by**.


# 2. Operations

## Create a data.table

```r
# Convert a data frame or a list to a data.table
setDT(df)

# Convert to a data table (this will copy the object)
mydata <- as.data.table(mydata)

```
Use `setDT()` when working with very large data sets that are heavy on RAM as each object is modified in place, conserving memory. As in R, data is stored in memory, you will at some point run out of memory if your data is copied several times. The data.table package tries to avoid that while being memory efficient and modifying data in place. Hence, `setDT()` is the more preferable option. See also [this post](https://stackoverflow.com/questions/41917887/when-should-i-use-setdt-instead-of-data-table-to-create-a-data-table) on stackoverflow.


## Subset rows using `i`

```r
# Based on row numbers
dt[1:2,]

# Based on values in one or more columns
dt[a>5,]

# Using multiple conditions
DT[V1 == 1 & V4 == "A"]

# Fast filtering using binary search method
DT["a", on="x"]

# Fast %in% for characters
DT[V4 %chin% c("A", "C")]

# Regular expressions (regex)
DT[V4 %like% "^B"]

# Between
DT[V2 %between% c(3, 5)]

(Operators: `%in%`, `%like%`, `%between%`, `|`, `%`, `is.na()` ...)

```







## Subset rows using i



(see also: [data.table vs. dplyr](https://atrebas.github.io/post/2019-03-03-datatable-dplyr/) )

## fcase / fifelse

```r
airquality <- 
  data.table(airquality)[, NextMonth := fcase(Month == 5, 
                                              Month + 1, 
                                              default = NA)]
```

```r
airquality <- 
  data.table(airquality)[, NextMonth := fifelse(Month == 5,
                                                Month + 1,
                                                Month)]
```

```r 
airquality <-
  data.table(airquality)[, Category := fcase(
  Wind > 8 & Temp > 70, "A",
  Wind <= 8 & Temp <= 70, "B",
  Wind > 8 & Temp <= 70, "C",
  Wind <= 8 & Temp > 70, "D"
)]
```

## Manipulate colums with j

`dt[, c(2)]` – extract columns by number or drop columns with "-"

`dt[, .(b,c)]` – extract columns by name

## Summarize

`dt[, .(x = sum(a))]` – create a data.table with new columns based on summarized values of rows. 

(Functions: `mean()`, `median()`, `max()`, ...)

## Convert

`dt[, b := as.integer(b)]` – convert the type of a column

## Group according to by

`dt[,j, by = .(a)]` – group rows by values in specific columns

`dt[,j, keyby = .(a)]` – group and sort rows by values in specific columns

## Unique rows

`uniqueN(dt, by = c("a", "b"))` – count the number of unique rows based on columns specified in "by". leave out the "N" to really extract unique rows

## Rename columns

`setnames(dt, c("a", "b"), c("x","y"))` – rename columns

## Subset columns

`dt[, list(col1)]` or `dt[, .(col1)]` or `dt[, col1]` if output should be a vector instead of a data table

`mydt <- dt[, .(col_new = col_old)]` to select a column and rename it on the fly

`dt[, !c("col1","col2")]`to exclude columns 1 and 2 from the data table

`DT[!2:4]` or `DT[-(2:4)]` to exclude columns 2-4

## Frequency table

```dt[, .N ,by = mygroup][]```

```dt[, .N ,by = mygroup][order(-N)][]``` sort descending

## Inner join

`dt_a[dt_b, on = .(b = y)]` – join data.tables on rows with equal values

## Mutate columns

```dt <- data.table(mtcars)[, `:=` (v1 = disp/cyl, v2 = hp/drat)]```

```dt[,{tmp1=mean(mpg); tmp2=mean(abs(mpg-tmp1)); tmp3=round(tmp2, 2)}, by=cyl]```- only the last expression in curly brackets is in output

```dt[, col2 := ifelse(col1 %like% "X", TRUE, FALSE)]```

## Chaining

`ans <- flights[carrier == "AA", .N, by = .(origin, dest)][order(origin, -dest)]` chaining expressions

## Shift vectors

```r
dt <- data.table(mtcars)[,.(mpg, cyl)]
dt[,mpg_lag1:=shift(mpg, 1)]
dt[,mpg_forward1:=shift(mpg, 1, type='lead')]
head(dt)
```

(from http://brooksandrew.github.io/simpleblog/articles/advanced-data-table/)

## Import data

If data are available as comma separated text files (.csv), the `data.table` package is typically the fastest option:

```r
library(data.table)

df <- fread(file.csv, sep = ";", dec = ".", data.table = TRUE, showProgress = TRUE)
```
## Export data

My method of choice is fwrite from the `data.table` package.

```r
library(data.table)

fwrite(df, mypath, sep = ";", dec = ".", showProgress = TRUE, 
```

Many parts were extracted from a [cheat sheet](https://raw.githubusercontent.com/rstudio/cheatsheets/master/datatable.pdf) by Erik Petrovski ([CC BY SA](https://creativecommons.org/licenses/by-sa/4.0/), www.petrovski.dk)

* Great data table cheat sheet: https://s3.amazonaws.com/assets.datacamp.com/img/blog/data+table+cheat+sheet.pdf
* Another great data.table intro: https://atrebas.github.io/post/2020-06-17-datatable-introduction/
