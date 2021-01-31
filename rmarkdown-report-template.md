A minimalistic template using github's primer CSS and some custom css on top.

style.css:
```css
@import "https://unpkg.com/@primer/css/dist/primer.css"; 

body {
	font-size: 15px;
}

title {
	font-weight:600;
	font-size:32px;
	background-color: #ccc;
}

h1.title.toc-ignore {
	font-weight:600;
	font-size:40px;
	background-color: #ccc;
	width: 100vw;
	position: relative;
	margin-left: -50vw;
	height: 100px;
	margin-top: 0px;
	left: 50%;
	padding-left:20px;
	padding-top: 50px;
}

h4.date {
	font-size: 18px;
	font-weight: 600;
	margin-top: 30px;
	margin-bottom: 50px;
}

h1.display-1 {
	margin-block-start: 0.67em;
    margin-block-end: 0.67em;
    margin-inline-start: 0px;
    margin-inline-end: 0px;
	border-bottom: 1px solid #ccc;
	margin-bottom:2px;
	padding-bottom:10px;
}

h2 {
	font-weight:600;
	font-size:32px;
	margin-block-start: 0.67em;
    margin-block-end: 0.67em;
    margin-inline-start: 0px;
    margin-inline-end: 0px;
	border-bottom: 1px solid #ccc;
	margin-bottom:2px;
	margin-top: 40px;
	padding-bottom:10px;
}

h3 {
	font-weight:600;
	font-size:26px;
	margin-block-start: 0.67em;
    margin-block-end: 0.67em;
    margin-inline-start: 0px;
    margin-inline-end: 0px;
	border-bottom: 1px solid #ccc;
	margin-bottom:20px;
	margin-top:30px;
	padding-bottom:10px;
}

```

test.Rmd:

```r
---
title: "Fancy Report"
date: "2021/02/01"
output:
  html_document:
    css: style.css
---



## This is my upper headline

### This is my lower headline

This is an R Markdown document. Markdown is a simple formatting syntax for authoring HTML, PDF, and MS Word documents. For more details on using R Markdown see <http://rmarkdown.rstudio.com>.

When you click the **Knit** button a document will be generated that includes both content as well as the output of any embedded R code chunks within the document. You can embed an R code chunk like this:

```{r cars}
summary(cars)
```
You can also embed plots, for example:

```{r pressure, echo=FALSE}
plot(pressure)
```

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.


```