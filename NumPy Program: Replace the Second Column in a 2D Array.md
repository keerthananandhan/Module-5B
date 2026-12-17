# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

# Get dimensions and elements for a 2D NumPy array from the user
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

if cols < 2:
    raise ValueError("The 2D array must have at least 2 columns to replace the second column.")

elements = []
print("Enter the elements row by row:")
for _ in range(rows):
    row = list(map(float, input().split()))
    if len(row) != cols:
        raise ValueError(f"Expected {cols} elements in the row, got {len(row)}.")
    elements.append(row)

arr = np.array(elements)

# Get the new column (one value per row) from the user
print(f"Enter {rows} elements for the new second column:")
new_col_vals = list(map(float, input().split()))
if len(new_col_vals) != rows:
    raise ValueError(f"Expected {rows} elements for the new column, got {len(new_col_vals)}.")

new_col = np.array(new_col_vals)

# Delete the second column (index 1) and insert the new column at index 1
arr_without_col1 = np.delete(arr, 1, axis=1)
updated_arr = np.insert(arr_without_col1, 1, new_col, axis=1)

# Display the result
print("\nOriginal 2D Array:")
print(arr)
print("\nUpdated 2D Array (Second Column Replaced):")
print(updated_arr)
```

## Output
```
Enter the number of rows: 3
Enter the number of columns: 3
Enter the elements row by row:
1 2 3
4 5 6
7 8 9
Enter 3 elements for the new second column:
20 50 80

Original 2D Array:
[[1. 2. 3.]
 [4. 5. 6.]
 [7. 8. 9.]]

Updated 2D Array (Second Column Replaced):
[[ 1. 20.  3.]
 [ 4. 50.  6.]
 [ 7. 80.  9.]]
```
## Result
The NumPy program successfully accepts a 2D array and a new column from the user, deletes the second column (index 1) using np.delete(), and inserts the new column at index 1 using np.insert().
