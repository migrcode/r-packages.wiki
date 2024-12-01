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
