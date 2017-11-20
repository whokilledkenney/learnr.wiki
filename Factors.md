## Understanding Factors
* Factors represent categorical data. They can be ordered or unordered.
* Factors are stored as integers, and are attached to corresponding categorical/character labels that are unique to these integers.
* They're a good way to store your character values.

***
# Create a Factor
Factors are created using a vector. 
```
# Create a factor with a vector.

> apple_colors <- c("green", "red", "yellow")
> apple_colors

# Then, create a factor object.

> factor.apple <- factor(apple_colors)

# View the new factor.

> print(factor.apple)
> print(nlevels(factor.apple))
```
