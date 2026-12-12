# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula: `C(n, k) = n! / (k! * (n - k)!)`
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
from math import factorial

rows = int(input("Enter the number of rows: "))
for n in range(rows):
    for s in range(rows - n + 1):
        print(end=" ")
    for k in range(n + 1):
        val = factorial(n) // (factorial(k) * factorial(n - k))
        print(val, end=" ")
    print()
```
## Sample Output
<img width="368" height="247" alt="{5840E5AA-3E12-4D09-B32D-3C8E1B0B540B}" src="https://github.com/user-attachments/assets/784f6ccb-f1cc-404d-8c80-ebee7929de31" />

## Result
The Python program to generate Pascal's Triangle for a given number of rows using loops was executed successfully and the output was verified.
