_R objects can be organized by their **dimensionality** (1D, 2D, nD) or whether they're **homogenous** (all elements must be the same class) or **heterogenous** (elements can be of different classes)_
### Homogenous Objects
* Atomic vector (1D)
* Matrix (2D)
* Array (nD)
### Heterogenous Objects
* List (1D)
* Data frame (2D)

## The 5 Basic Atomic R Classes:
1. logical (i.e. `TRUE`/`FALSE` & `NA`)
2. integer (number; no decimals)
3. numeric/double (number + decimals)
4. character/string (categorical; words and letters)
5. complex (i.e. 4i)

### Functions to Examine Vectors:

```
typeof() / class() # What is it? 
      
storage.mode() / mode() # How is it stored?
      
length() # How long is it?
     
str() # Overall structure
      
dim() # How many rows & columns? (for matrices and data frames) 
```

***

# R Type System
**_Fundamental/Basic Types of R Objects_:**
## Vectors
* The simplest R object type; most basic unit of data in R 
* A single integer (i.e. `[1]`) is represented as a vector with a length of 1
* Vectors can be **atomic** or **generic** (use `is.atomic()` and `is.list()` to see what kind of vector an object is)
 * **Atomic vectors** = linear vectors with elements of a single object class and the same length
 * **Lists** (Generic vectors) = linear vectors and elements can be of different object classes and different lengths

**Vectors have three common properties:** 
 * Class/Type `typeof()` – _what it is_
 * Length `length()` – _how many elements it contains_
 * Attributes `dim()` – _additional arbitrary metadata_

***

### Atomic Vectors
_There are two ways to create vectors: specific elements w/ `c()` and sequence of numbers w/ `:`_
* Created using `c()`, which means "combine"

```
# Assign a name to the vector 
> a <- c(1, 2, 3, 4)  
> a  

## [1] 1 2 3 4
```
      
* Since all elements within an atomic vector must be of the same class, **coercion** happens when you try to put objects of different classes into the same vector

```
> str(c("a", 1)) 

# This output shows that combining an integer and a character produces a character
## chr [1:2] "a" "1" 
```

* Coercion primarily happens automatically, but you can also manually coerce vectors explicitly with `as.`

      as.numeric(x)
      as.character(x)
      as.logical(x)


* You can also create vectors made up of a sequence of numbers, using a colon `:`

```
sequence.vector <- 2:14
```

***

### Lists (Generic Vectors)
* The objects in a list don't have to be the same length or class
* Sometimes called "recursive vectors" because they can contain other lists, which makes them different from atomic vectors 

```
# Find out if `x` is a list
> is.list(x)
```

* Instead of `c()`, lists use `list()`
```
> x <- list(1:3, "a", c(TRUE, FALSE), c(2.3, 5.9))
> str(x) 
```
```
## List of 4
## $ : int [1:3] 1 2 3
## $ : chr "a"
## $ : logi [1:3] TRUE, FALSE
## $ : num [1:2] 2.3 5.9
```
* The `typeof()` of a list is `list`
***

_**Matrices and arrays are special kinds of atomic vectors**_
### Matrices 
* Distinguishing feature is that they have the `dim()` attribute, meaning "dimensions" (number of rows & columns)
 * A matrix has two dimensions: columns and rows 


* Command: `matrix(x..., ncol = , nrow = , byrow = TRUE / FALSE)`
```# Create some vectors with your data   
> a <- c(2, 4, 6)  
> b <- c(8, 4, 1)  
> c <- c(3, 3, 6) 
 
# Make a matrix 
> m <- matrix(c(a, b, c), nrow = 3, byrow = TRUE)
> rownames(m) <- c("a", "b", "c")
> colnames(m) <- c("q1", "q2", "q3")

> m

# Check the attributes
> dim(m)
```

* `byrow`: logical. If `FALSE` (the default), the matrix is filled w/ columns. If `TRUE`, the matrix is filled w/ rows. 
* `x...`: 


```
# Find out if the object is a matrix
> is.matrix(x)
```
* If `is.matrix` returns `TRUE`, then `x` is a matrix. That means it has a `dim` attribute of `length` and `FALSE` otherwise. 
* Dimensions turn vectors into matrices
* **Arrays** are matrices that can have more than two dimensions

```
>cbind()
```