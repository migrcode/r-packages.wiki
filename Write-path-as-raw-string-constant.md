From [R 4.0.0](https://cran.r-project.org/doc/manuals/r-release/NEWS.html) you can use r"(...)" to write a path as [raw string constant](https://en.wikipedia.org/wiki/String_literal#Raw_strings), which avoids the need for escaping:

```r
r"(E:\RStuff\test.r)"
# [1] "E:\\RStuff\\test.r"
```

See https://stackoverflow.com/questions/14185287/escaping-backslash-in-string-or-paths-in-r/63078969#63078969