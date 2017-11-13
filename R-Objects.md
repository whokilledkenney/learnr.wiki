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

### Functions to Examine Atomic Objects (Vectors):
      typeof() / class() # What is it? 
      storage.mode() / mode() # How is it stored?
      length() # How long is it?
      str() # Overall structure
      dim() # How many rows & columns? (for generic objects) 


***

# R Type System
**_Fundamental/Basic Types of R Objects_:**
## Vectors
* The simplest R object type; most basic unit of data in R 
* A single integer (i.e. `[1]`) is represented as a vector with a length of 1
* Vectors can be **atomic** or **generic** (use `is.atomic()` and `is.list()` to see what kind of vector an object is)
 * **Atomic vectors** = linear vectors (1D) with elements of a single object class
 * **Lists** (Generic vectors) = linear vectors (1D) and elements can be of different object classes

* Vectors have three common properties: 
 * Class/Type `typeof()` – _what it is_
 * Length `length()` – _how many elements it contains_
 * Attributes `attributes()` – _ additional arbitrary metadata_

### Atomic Vectors
_There are two ways to create vectors: specific elements w/ `c()` and sequence of numbers w/ `:`_
* Created using `c()`, which means "combine"

     `a <- c(1, 2, 3, 4) # Assign a name to the vector`  
     `a`  
     `## [1] 1 2 3 4`
      
* Since all elements within an atomic vector must be of the same class, **coercion** happens when you try to put objects of different classes into the same vector

     `str(c("a", 1))`  
     `## chr [1:2] "a" "1" # This output shows that combining an integer and a character produces a character`

* Coercion primarily happens automatically, but you can also manually coerce vectors explicitly with `as.`

      as.numeric(x)
      as.character(x)
      as.logical(x)


* You can also create vectors made up of a sequence of numbers, using a colon `:`; below `x` is an atomic vector

     `sequence.vector <- 2:14`

