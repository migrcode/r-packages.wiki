> A suite of tools to build attractive command line interfaces ('CLIs'), from semantic elements: headings, lists, alerts, paragraphs,
etc. Supports custom themes via a 'CSS'-like language. It also contains a number of lower level 'CLI' elements: rules, boxes, trees,
and 'Unicode' symbols with 'ASCII' alternatives. It support ANSI colors and text styles as well.

### Basic warnigns
```r
library(cli)
cli_alert("Alert")
cli::cli_alert_success("Alert")
cli::cli_alert_danger("Alert")
cli::cli_alert_warning("Alert")
cli::cli_alert_info("Alert")
```
### Headings

```r
cli::cli_h1("Heading 1")
cli::cli_h2("Heading 2")
cli:::cli_h3("Heading 3")
```

### Command Substitution

```r
size <- 123143123
dt <- 1.3454
cli_alert_info(c(
  "Downloaded {prettyunits::pretty_bytes(size)} in ",
  "{prettyunits::pretty_sec(dt)}"))
```

### Progress Bar

```r
clean <- function() {
  cli_progress_bar("Cleaning data", total = 100)
  for (i in 1:100) {
    Sys.sleep(5/100)
    cli_progress_update()
  }
}
clean()
```

