# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
~~~ Python
count = 0

with open("story.txt", "r", encoding="utf-8") as file:
    for line in file:
        line = line.lstrip()  # Ignore leading spaces/tabs if needed; remove this if strict column-0 check is required
        if line and not line.startswith("T"):
            count += 1

print(f"Number of lines not starting with 'T': {count}")
~~~
## Output
~~~ Test
The boy is playing there.
There is a playground.
An aeroplane is in the sky.
The sky is pink.
Alphabets and numbers are allowed in the password.
Number of lines not starting with 'T': 2
~~~

## Result
Thus, the Python program to open story.txt in read mode, count the number of lines that do not start with 'T', and display the final count has been executed successfully.
