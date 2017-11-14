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
* Objects are either **Atomic Vectors** (all elements are the same type and same length) or **Generic Vectors/Lists** (elements can be different types and lengths)

**_All R objects have a specific class, type, and dimension._**
* _Class_ = what the object looks like; classes are attached to an object as attributes (what is it?)
* _Type_ = the object's specific data structure (what is it?)
* _Attributes_ = primarily arbitrary metadata (does the object have any metadata?)
* _Dimensions_ = rows and columns
```
> class()
> typeof()
> dim()
```