First day of a month
```r
floor_date(Sys.Date(), unit = "month")
```

Last day of a month
```r
ceiling_date(Sys.Date(), unit = "month") - days(1)
```