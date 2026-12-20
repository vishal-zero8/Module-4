## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~ Python
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}

def merge(d1, d2):
    return {**d1, **d2}

merged_dict = merge(dict1, dict2)
print(merged_dict)
~~~

## Output
~~~ Test
{'a': 1, 'b': 3, 'c': 4}
~~~

## Result
The Python program to merge two dictionaries (dict1 and dict2) using the ** unpacking operator inside the merge() function has been executed successfully, and the expected output was obtained.
