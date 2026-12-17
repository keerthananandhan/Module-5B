# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

# Create first DataFrame from dictionary student_data1
student_data1 = pd.DataFrame(
    {
        "student_id": ["S1", "S2", "S3", "S4"],
        "name": ["Ananya", "Rohan", "Meera", "Karthik"],
        "marks": [88, 92, 79, 85],
    }
)

# Create second DataFrame from dictionary student_data2
student_data2 = pd.DataFrame(
    {
        "student_id": ["S5", "S6", "S7"],
        "name": ["Divya", "Siddharth", "Pooja"],
        "marks": [91, 76, 94],
    }
)

# Concatenate both DataFrames along rows (axis=0) into a new DataFrame
combined_df = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)

# Display the new combined DataFrame
print(combined_df)
```
## Output
```
student_id       name  marks
0         S1     Ananya     88
1         S2      Rohan     92
2         S3      Meera     79
3         S4    Karthik     85
4         S5      Divya     91
5         S6  Siddharth     76
6         S7      Pooja     94
```
## Result
Result
The Python program successfully creates student_data1 and student_data2, concatenates them row-wise using pd.concat() with axis=0, assigns the result to a new DataFrame (combined_df), and displays the combined records.
