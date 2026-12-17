# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```
import numpy as np

# Define two NumPy arrays with the same shape
x = np.array([10, 25, 15, 40, 5])
y = np.array([10, 20, 30, 40, 12])

# Boolean conditions: greater than (x > y) or equal to (x == y)
greater_than = x > y
equal_to = x == y
condition = greater_than | equal_to  # equivalent to x >= y

# Find indices where x >= y holds true
indices = np.where(x >= y)[0]

print("Array x:", x)
print("Array y:", y)
print("x > y:  ", greater_than)
print("x == y: ", equal_to)
print("Indices where x >= y:", indices)
```

## Output
```
Array x: [10 25 15 40  5]
Array y: [10 20 30 40 12]
x > y:   [False  True False False False]
x == y:  [ True False False  True False]
Indices where x >= y: [0 1 3]
```
## Result
The NumPy program successfully defines arrays x and y of equal shape, evaluates where elements in x are greater than or equal to corresponding elements in y, and prints the matching indice
