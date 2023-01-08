A list in R is an object which can contain different types of data such as other lists, vectors or data frames. You can create a list using the `list()` function.

The following is an example of a list that contains numbers, logicals, text and even a data frame:

```R
list1 <- list(1:10, c(TRUE, FALSE), "Hello", mtcars)
```

Elements from a list can be extracted in different ways. If you use `list1[1]`, you get the first element of the list in the form of another list. You can check that by using `str(list[1])`, which will yield a list of length 1. 

By using double brackets like `list[[1]]`, you can remove the list as a layer of structure and get the object that lies inside the first element of the list. 

If you assign names to the elements in your list, you can extract the elements by referring to these names via the `$` symbol. This method is similar to using double brackets `[[]]`:

```R
list2 <- list(numbers = 1:10, logicals = c(TRUE, FALSE), text = "Hello")
list2$numbers
```

Another way of extracting elements from the list would be to specifically refer to them by name. By using `list2[["text"]]`, you will get 'Hello'.

There is a great analogy by Hadley Wickham that uses a pepper shaker to explain lists: https://r4ds.had.co.nz/vectors.html#lists-of-condiments