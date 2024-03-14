## Resources

* https://janmarvin.github.io/ox2-book/ (book, wip)

## Example: Create an .xlsx file based on a template

* An .xlsx file is created based on a template file
* A custom font is used for the precise size of the data.table
* The workbook is saved to a local path and opened for inspection
* Set auto column widths

```r
# Libraries
library(openxlsx2)
library(data.table)

# Sample data
data <- setDT(copy(airquality))

# Definitions
sheet_1_name = "mysheet"
sheet_1_start_row = 3

# wb_load() reads an existing Excel file
wb <- wb_load(r"(path_input.xlsx)")

# Write data.table to the sheet (wb, sheet name, data.table)
wb <- 
  wb_add_data_table(wb, 
                    sheet = sheet_1_name, 
                    x = data,
                    start_row = 3,
                    start_col = 1,
                    table_style = "TableStyleLight9")

wb <- 
  wb_add_font(wb, 
              sheet = sheet_1_name, 
              dims = wb_dims(rows = 3:(nrow(data)+sheet_1_start_row), cols = 1:ncol(data)),
              name = "Consolas", size = 11)  # Set desired font properties

wb <- wb_set_col_widths(
  wb,
  sheet = sheet_1_name,
  cols = 1:ncol(data),
  widths = "auto",
  hidden = FALSE
)

# Save the workbook as an Excel file
wb_save(wb, r"(path_output.xlsx)")

# Open the temp workbook
wb_open(wb)
```

## Read xlsx file

### Basic import

```r
wb_to_df(xlsxFile, 
         sheet = 1, 
         detect_dates = TRUE, 
         dims = wb_dims(rows = 2:5, cols = 1:3), 
         skip_empty_rows = TRUE, 
         skip_empty_cols = TRUE,
         start_row = 5,
         )
```



## Components

### Add comment

```r
wb <- wb_add_comment(wb, sheet = "mysheet", dims = wb_dims(rows = 2, cols = 2), comment = "hello world!")
```
### Add threaded comment

```r
wb <- wb_add_thread(wb, sheet = "mysheet", dims = wb_dims(rows = 2, cols = 3), person_id = "john", comment = "hello world!")
```
### Set col widths

```r
wb <- wb_set_col_widths(
  wb,
  sheet = "mysheet",
  cols = 1:10,
  widths = "auto",
  hidden = FALSE
)
```

```r
wb <- wb_set_col_widths(
  wb,
  sheet = "mysheet",
  cols = c(1,2,3),
  widths = c(8,7,6),
  hidden = FALSE
)
```
### Add a pivot table

```r
# Specify the data using wb_Data(), here from an existing sheet where data start in row 3
df <- wb_data(wb, sheet = "mysheet", dims = wb_dims(rows = 3:(nrow(data)+sheet_1_start_row), cols = 1:ncol(data)))

# Create the pivot table
wb <- 
  wb_add_pivot_table(wb,
                     df,
                     dims = "A3",
                     filter = "Month", rows = "Day", cols = "Temp", data = "Wind"
                     )
```

### Add a slicer to a pivot table

```r
wb <- wb_workbook() %>%
  wb_add_worksheet() %>% wb_add_data(x = mtcars)

df <- wb_data(wb, sheet = 1)

wb <- wb %>%
  wb_add_pivot_table(
    df, dims = "A3", slicer = "vs", rows = "cyl", cols = "gear", data = "disp",
    pivot_table = "mtcars"
  ) %>%
  wb_add_slicer(x = df, slicer = "vs", pivot_table = "mtcars")

# Open the temp workbook
wb_open(wb)
```

### Modify properties

```r
wb$set_properties(title = "my title")

# Available options:
wb_set_properties(
  wb,
  creator = NULL,
  title = NULL,
  subject = NULL,
  category = NULL,
  datetime_created = [Sys.time](https://rdrr.io/r/base/Sys.time.html)(),
  modifier = NULL,
  keywords = NULL,
  comments = NULL,
  manager = NULL,
  company = NULL
)
```

### Create sparklines

```r
 sl <- create_sparklines("Sheet 1", dims = "A3:K3", sqref = "L3")
 wb <- wb_workbook() %>%
   wb_add_worksheet() %>%
   wb_add_data(x = mtcars) %>%
   wb_add_sparklines(sparklines = sl)
```

### Remove grid lines 

```r
wb$set_grid_lines("Sheet 2", show = FALSE)
```

### Convert Excel column to integer

```r
col2int(x)
```

### Options

```r
options("openxlsx2.dateFormat" = "dd/mm/yyyy")
options("openxlsx2.borderStyle" = "thin")
options("openxlsx2.accountingFormat" = 4)
options("openxlsx2.currencyFormat" = 4)
```