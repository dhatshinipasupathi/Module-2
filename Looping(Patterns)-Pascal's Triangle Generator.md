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
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
n = int(input("Enter number of rows: "))

for i in range(n):
    print(" " * (n - i), end="")
    num = 1

    for j in range(i + 1):
        print(num, end=" ")
        num = num * (i - j) // (j + 1)

    print()
## Sample Output
<img width="1112" height="332" alt="image" src="https://github.com/user-attachments/assets/92f34bbd-c95f-4094-b1ac-5da2d53f5656" />


## Result
Thus, the Python program to generate Pascal's Triangle for the given number of rows using looping statements was successfully executed, and the output was verified.
Do you like this personality?
