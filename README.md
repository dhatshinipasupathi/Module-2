# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program
a = 16
b = bin(a)
print("Binary representation:", b)

## Output
<img width="1132" height="140" alt="image" src="https://github.com/user-attachments/assets/64e69635-006a-49ac-af25-5f673ef6e4b8" />


## Result
Thus, the Python program to convert the decimal number 16 into its binary representation using the built-in bin() function was successfully executed, and the output was verified as 0b10000.

# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
def result(a, b):
    print("Modulo:", a % b)

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

result(a, b)

## Output
<img width="1127" height="311" alt="image" src="https://github.com/user-attachments/assets/3060d9f2-dde6-43cd-a540-238fe4b5e373" />

## Result
Thus, the Python program to calculate the modulo of two numbers using a user-defined function and the % operator was successfully executed, and the output was verified.

# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

f = lambda a, b: a + b

print("Sum:", f(a, b))

## Output
<img width="1117" height="275" alt="image" src="https://github.com/user-attachments/assets/a1c121b7-d4c8-40c4-abb1-aec2e53dbefd" />

## Result
Thus, the Python program to find the sum of two numbers using a lambda function was successfully executed, and the output was verified.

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

## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not a Palindrome")
## Output
<img width="1122" height="245" alt="image" src="https://github.com/user-attachments/assets/bb2f12d5-f1e1-43f2-a7a7-344d7e233d90" />

## Result
Thus, the Python program to check whether a given number is a palindrome using a while loop was successfully executed, and the output was verified.
