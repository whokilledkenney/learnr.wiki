# Basic Data Types
1. Logical (`TRUE`/`FALSE`)
2. Integer (numbers but no decimals)
3. Numeric/Double (numbers + decimals)
4. Character/Strings (categorical; words and letters)
5. Complex (i.e. 4i)

### Coercion 
```
# The as. command forces an object to belong to a certain class
> as.numeric
> as.integer
> as.character
> as.factor
```
* COMMAND: `as.(object, class, strict=TRUE)`

`object`: any R object.

`class`: the target class in which the object should be coerced.

`strict=`: if `TRUE`, then the returned object must be strictly from the target class.

### Attributes
* All objects can have arbitrary additional attributes, used to store metadata about the object.
* Attributes can be thought of as a named list (with unique names)
* There are three important object attributes to note: 
 * _Names_ – a character vector (string) giving each element a name
 * _Dimensions_ – used to turn vectors into matrices and arrays
 * _Class_

```
> names()
> dim()
> class()
``` 
### Functions
* Functions are objects; they're stored within R
***
# Data Structures
* [Atomic Vectors](https://github.com/whokilledkenney/learnr/wiki/Objects#atomic-vectors)
* [Lists](https://github.com/whokilledkenney/learnr/wiki/Objects#lists)
* [Factors](https://github.com/whokilledkenney/learnr/wiki/Objects#factors)
* [Matrices & Arrays](https://github.com/whokilledkenney/learnr/wiki/Objects#matrices)
* Data frames

**_The Two Ways to Define an R Object_: Dimensions & Hetero/Homogeneity**

* _HOMOGENEOUS_: atomic vectors (1D), matrices (2D) and arrays (nD)
* _HETEROGENEOUS_: lists (1D) and data frames (2D)

## Atomic Vectors
* Most basic data structure (objects' storage method)
* A one-dimensional set of elements of the same `typeof()` and `length()`

```
# "a" is an atomic vector w/ a length of 1:
> a <- 107
> length(a)
## [1] 1
```
* The `c()` function is the primary way to combine elements to create an atomic vector
```
> ages <- c(47, 28, 77)
> ages

## [1] 47 28 77
```

* But vectors can also contain a series/sequence of elements, by using `:` instead of `c()`
```
sequence.vector <- 2:14
```

**CHANGE A VECTOR'S NAME**
```
# HOW TO NAME A VECTOR:
# Create a newly named vector:
> x <- c(a=1, b=2, c=3)
# Or, rename an existing vector:
> x <- 1:3
> names(x) <- c("a", "b", "c")
```

**TYPES OF ATOMIC VECTORS:**
* Logical
* Double (numeric)
* Strings (character)
* Complex

## Lists
* aka "Generic Vectors"
* Set of elements that can be of different type and length
* Instead of using `c()`, as with atomic vectors, use `list()`

```
> x <- list(1:3, "a", c(TRUE, FALSE), c(2.3, 5.9))
> str(x)

## List of 4
## $ : int [1:3] 1 2 3
## $ : chr "a"
## $ : logi [1:3] TRUE, FALSE
## $ : num [1:2] 2.3 5.9
``` 

* Lists are also known as _recursive vectors_
```
# Find out if an object is a list or not
> is.recursive(x)
```

## Factors
* A vector that can only contain predefined values.
* Is used to store and represent categorical data.
* Factors are built on top of integer vectors using two attributes: the `class` is makes factors behave differently than regular integer vectors, and the `levels` define the set of allowed values.
* They look like character vectors, but they're actually just integers that have categorical labels on them. However for simplicity, factors can be thought of as categorical variables.
* Factors can be created using `factor()`, with the input being a character vector.

```
> x <- factor(c("yes", "no", "no"))
> x

> table(x) # Returns a frequency table of the factor
```

* It's important to know what the baseline level (the first level) of the factor is. By default, levels are in alphabetical order in R. You can change this by specifying the levels of the factor.

```
> x <- factor(c("yes", "no", "no"), levels = c("yes", "no"))
```

## Matrices
* A matrix is a two-dimensional atomic vector, which means it has columns and rows. 
* Essentially, matrices are atomic vectors with dimensions, `dim()`, added to it.
* The `dim()` command can only be used with matrices and data frames.
* Matrices are constructed column-wise. This means that the default of `byrow` is `FALSE`; that is, the matrix is filled by column vectors, and therefore, R reads the matrix by its columns. 
* COMMAND: `matrix(x, nrow=, ncol=, byrow=TRUE/FALSE)`
