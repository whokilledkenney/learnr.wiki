_R objects can be organized by their **dimensionality** (1D, 2D, nD) or whether they're **homogenous** (all elements must be the same type) or **heterogenous** (elements can be of different types)_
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
4. character (categorical; words and letters)
5. complex (i.e. 4i)
### Functions to Understand Atomic R Objects:
      typeof() # What is it? 
      class() # What is it?
      storage.mode() # What is it?
      length() # How long is it?
  

***

# Basic Types of R Objects
## Vectors
* The simplest R object type; most basic unit of data in R 
* A single integer (i.e. `[1]`) is represented as a vector with a length of 1
* Vectors can be **atomic** or **generic**...
 * **Atomic vectors** = 
