# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

# Get dimensions and elements for a 2D NumPy array from the user
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

elements = []
print("Enter the elements row by row:")
for _ in range(rows):
    row = list(map(float, input().split()))
    if len(row) != cols:
        raise ValueError(f"Expected {cols} elements in the row, got {len(row)}.")
    elements.append(row)

arr = np.array(elements)

# Sort each column in ascending order (axis=0)
sorted_arr = np.sort(arr, axis=0)

# Display the original and column-wise sorted arrays
print("\nOriginal 2D Array:")
print(arr)
print("\nColumn-wise Sorted 2D Array (Ascending):")
print(sorted_arr)
```

## Output
```
Enter the number of rows: 3
Enter the number of columns: 3
Enter the elements row by row:
12 4 19
3 25 7
9 11 15

Original 2D Array:
[[12.  4. 19.]
 [ 3. 25.  7.]
 [ 9. 11. 15.]]

Column-wise Sorted 2D Array (Ascending):
[[ 3.  4.  7.]
 [ 9. 11. 15.]
 [12. 25. 19.]]
```
## Result
The NumPy program successfully accepts a 2D array from the user, sorts each column independently in ascending order using np.sort(arr, axis=0), and displays both the original and sorted 2D arrays.
