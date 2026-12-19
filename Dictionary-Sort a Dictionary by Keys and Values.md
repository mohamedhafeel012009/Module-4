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
dictionary = {'b': 3, 'a': 1, 'c': 2}

sort_keys = dict(sorted(dictionary.items()))

sort_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original Dictionary:", dictionary)

print("Sorted by Keys:", sort_keys)

print("Sorted by Values:", sort_values)

## Sample Output
Original Dictionary: {'b': 3, 'a': 1, 'c': 2}

Sorted by Keys: {'a': 1, 'b': 3, 'c': 2}

Sorted by Values: {'a': 1, 'c': 2, 'b': 3}

<img width="547" height="212" alt="Screenshot 2026-12-19 195118" src="https://github.com/user-attachments/assets/6d3792a4-cfcc-40b8-aa32-8b3e2650c902" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully.
