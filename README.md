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
