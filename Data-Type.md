## Page Contents

1. [Introduction](https://github.com/whokilledkenney/learnr/wiki/Data-Type#1-introduction)

   1.1. [Three Fundamental Kinds of Data Types/Structures/Variables](https://github.com/whokilledkenney/learnr/wiki/Data-Type#11-three-fundamental-kinds-of-data-typesstructuresvariables)
   
   1.2. [Five Basic Object Classes](https://github.com/whokilledkenney/learnr/wiki/Data-Type#12-five-basic-object-classes)

   1.3. [Object Attributes](https://github.com/whokilledkenney/learnr/wiki/Data-Type#13-object-attributes)

   1.4. [Overview of Basic Object Types](https://github.com/whokilledkenney/learnr/wiki/Data-Type#14-overview-of-the-basic-data-types)

2. [Vectors](https://github.com/whokilledkenney/learnr/wiki/Data-Type#2-vectors)
   
   2.1. [Atomic Vectors](https://github.com/whokilledkenney/learnr/wiki/Data-Type#21-atomic-vectors)

## Commands of This Topic:


***
# 1. Introduction

* **_Classes_** define how objects of a certain **_type_** will look. Classes are attached to an object in the form of an _**attribute**_.
* Each of the five basic object classes have attributes. Think of attributes as "identifiers" of the classes; that is, names or numbers which identifies the object class.
* Object attributes should be thought of as a set, not a vector or list. This is because attributes aren't stored internally in R. 

## 1.1. Three Fundamental Kinds of Data Types/Structures/Variables

* _Scalar Variables_ – A single number.
* _Vector Variables_ – A sequence of numeric values of the same type/class. 
* _Matrix Variables_ – A two-dimensional tabular (rectangular) display of data with both rows and columns. Like vectors, objects must be of the same type. The columns of a matrix must be of the same length as well.

#### 1.1.1. RELATED COMMANDS:
```
> str(x) # Examine the structure of an object.
> typeof(x) # What is it?
> class(x) # What is it?
> length(x) # How many elements in a matrix-like object?
```

## 1.2. Five Basic Object Classes

* _Numeric_ – Numbers, including decimals.
* _Integer_ – Numbers, but no decimals.
* _Character_ – Categorical values; words and letters.
* _Complex_
* _Logical_ – True or false.

#### 1.2.1. RELATED COMMANDS:
```
> class(x)
> typeof(x)
> mode(x)
```
## 1.3. Object Attributes

* Names (dimension names)
* Dimensions (number of rows and columns)
* Class
* Length 

#### 1.3.1. RELATED COMMANDS:
```
> attributes(obj) # Returns the object's attribute list

# ATTRIBUTE COMMANDS:
> class(x)
> names(x) # Gives names of columns and rows, or the dimensions.
> dim(x) # Retrieves the dimensions attribute of an object.
> class(x)
> length(x)
```

## 1.4. Overview of the Basic Data Types

* Vectors
* Lists
* Factors
* Matrices & Arrays
* Data Frames
```
# Output is logical (TRUE/FALSE)

> is.atomic(x)
> is.list(x)
> is.factor(x)
> is.matrix(x)
> is.array(x)
> is.data.frame(x)
```

# 2. Vectors

* _**Vectors**_ are one-dimensional sequences of values of the same type (character or numeric). 
* Vectors come in two varieties:
  * **Atomic Vectors** – All elements in the vector are of the same type/class.
      * Matrices and arrays are also homogeneous.
  * **Lists (Generic Vectors)** – Elements in the vector can be of different types/classes).
      * Data frames are also heterogeneous.

## 2.1. Atomic Vectors

* Atomic vectors are the most basic object; they are a series of values (either numeric or character) of the same type. 
