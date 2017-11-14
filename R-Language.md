[Google R Style Guide](https://google.github.io/styleguide/Rguide.xml)
***
**TWO THINGS TO REMEMBER WHEN WORKING W/ R:**
1. Everything that exists is an object.
2. Everything that happens is a function call.

### Syntax
* Nouns in R are called objects, and verbs are called functions or commands.
* R is technically an _expression language_.
* R is case sensitive.
* The entities that R creates and manipulates are known as _objects_. 
* For _assignment_, use the `<-` operator (not `=`).

### Objects
* R is an "object-oriented" language, meaning anything in R can be stored as an object.
* During an R session, objects are created and stored by name. 

```
# To remove an object:
> rm()
```

### Operations
* R operates on named _data structures_. The simplest kind of such structures are numeric _atomic vectors_, which consist of a set of elements of the same type and length. 
* R _functions_ are invoked by calling up their name. They are followed by parentheses, which contain arguments. 

