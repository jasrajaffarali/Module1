# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```
a = int(input("Enter real part: "))
b = int(input("Enter imaginary part: "))

x = complex(a, b)

print("Complex Number:", x)
print("Real Part:", x.real)
print("Imaginary Part:", x.imag)
```

## Output
<img width="1265" height="674" alt="{C2932F14-D8A4-48A1-8375-6FC9C25FB88B}" src="https://github.com/user-attachments/assets/610038eb-a107-47a2-ac8c-49ff15522042" />


## Result
The Python program to create a complex number from two integers and print its real and imaginary parts was executed successfully and the output was verified.
