# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
~~~ Python
dictionary = {
    'c': 'banana',
    'a': 'apple',
    'b': 'cherry'
}

print("Original dictionary:", dictionary)

sorted_by_keys = dict(sorted(dictionary.items()))
print("Sorted by keys:", sorted_by_keys)

sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Sorted by values:", sorted_by_values)
~~~

## Sample Output
~~~ Test
Original dictionary: {'c': 'banana', 'a': 'apple', 'b': 'cherry'}
Sorted by keys: {'a': 'apple', 'b': 'cherry', 'c': 'banana'}
Sorted by values: {'a': 'apple', 'c': 'banana', 'b': 'cherry'}
~~~

## Result
The Python program to sort a dictionary alphabetically by keys and by values using sorted() and dict() has been executed successfully, and the expected output was obtained.

