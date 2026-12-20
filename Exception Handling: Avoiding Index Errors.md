# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
~~~ Python
list1 = [10, 20, 30]

try:
    value = list1[5]
except IndexError:
    print("You're out of list range")
else:
    print(f"Accessed element: {value}")
~~~

## Output
~~~ Test
You're out of list range
~~~

## Result
try-except block use panni Python list-la varra IndexError-ah success-ah handle pannirukkom. List-oda range-ah thaandi element-ah access panna try pannumbodhu, program crash aagadhukku badhila "You're out of list range" nu custom message print aagudhu.
