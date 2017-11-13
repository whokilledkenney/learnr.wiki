_R objects can be organized by their **dimensionality** (1D, 2D, nD) or whether they're **homogenous** (all elements must be the same class) or **heterogenous** (elements can be of different classes)_
### Homogenous Objects
* Atomic vector (1D)
* Matrix (2D)
* Array (nD)
### Heterogenous Objects
* List (1D)
* Data frame (2D)

## The 5 Basic Atomic R Classes:
1. logical (i.e. `TRUE`/`FALSE`)
2. integer (number; no decimals)
3. numeric (number + decimals)
4. character/string (categorical; words and letters)
5. complex (i.e. 4i)
### Functions to Understand Characteristics of R Objects:
      typeof() / class() # What is it? 
      storage.mode() / mode() # How is it stored?
      length() # How long is it?
      dim() # How many rows & columns? (for generic objects) 


***

# Basic Types of R Objects
## Vectors
* The simplest R object type; most basic unit of data in R 
* A single integer (i.e. `[1]`) is represented as a vector with a length of 1
* Vectors can be **atomic** or **generic**...
 * **Atomic vectors** = linear vectors (1D) with elements of a single object class
 * **Lists**(Generic vectors) = elements can be of different object classes
