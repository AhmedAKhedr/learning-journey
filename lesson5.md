# Lesson 5 – Intro to Lists

## What I Learned

### 1. Creating Lists

A list stores multiple values in a single variable.

Lists are created using square brackets `[]`, and each element is separated by a comma `,`.

```python
fruits = ["apple", "banana", "orange"]
```

Lists can contain strings, integers, floats, booleans, and other data types.

---

## 2. Zero-Based Indexing

Python uses **zero-based indexing**, meaning the first element has an index of `0`.

```python
fruits = ["apple", "banana", "orange"]

print(fruits[0])   # apple
print(fruits[1])   # banana
print(fruits[2])   # orange
```

You can use an element's index to access a specific item.

---

## 3. Negative Indexing

Python also lets you count from the end of the list.

```python
fruits[-1]   # Last element
fruits[-2]   # Second-to-last element
```

This is a shortcut for accessing elements near the end of a list.

---

## 4. Getting the Length of a List

Use `len()` to return the number of elements in a list.

```python
numbers = [10, 20, 30]

print(len(numbers))
```

Output:

```text
3
```

Remember:

* `len(list)` → Number of elements.
* `len(list) - 1` → Index of the last element.

---

## 5. Slicing Lists

Slicing creates a **new list** containing part of the original list.

```python
my_list[start:end]
```

Common forms:

```python
my_list[:3]      # First 3 elements
my_list[2:]      # From index 2 to the end
my_list[1:4]     # Indexes 1, 2, and 3
my_list[-2:]     # Last 2 elements
my_list[:-1]     # Everything except the last element
```

Important:

* The start index is included.
* The end index is excluded.
* Slicing does **not** modify the original list.

---

## 6. Adding Elements

### `append()`

Adds one element to the end of a list.

```python
my_list.append(item)
```

### `insert()`

Inserts an element at a specific index.

```python
my_list.insert(index, item)
```

Existing elements at that index and after it shift one position to the right.

---

## 7. Removing Elements

### Remove by value

```python
my_list.remove(item)
```

Removes the first occurrence of the specified value.

### Remove by index and keep the value

```python
item = my_list.pop(index)
```

`pop()` removes the element and returns it.

### Remove by index without keeping it

```python
del my_list[index]
```

Mental model:

* `pop()` = **Cut**
* `del` = **Delete**
* `remove()` = **Find and delete**

---

## 8. Built-in Functions for Lists

These are **functions**, not list methods.

```python
len(my_list)
min(my_list)
max(my_list)
sum(my_list)
```

* `len()` → Number of elements.
* `min()` → Smallest element.
* `max()` → Largest element.
* `sum()` → Sum of all numeric elements.

For strings, `min()` and `max()` compare alphabetically, **not** by string length.

---

## 9. Functions vs Methods

Functions wrap around the list:

```python
len(my_list)
min(my_list)
max(my_list)
sum(my_list)
```

Methods belong to the list:

```python
my_list.append(item)
my_list.remove(item)
my_list.insert(index, item)
my_list.pop(index)
```

`del` is a Python keyword, not a method:

```python
del my_list[index]
```

---

## 10. Converting a String to a List

Use the string's `split()` method.

```python
text = "apple,banana,orange"

fruits = text.split(",")
```

Output:

```python
['apple', 'banana', 'orange']
```

If no separator is provided, `split()` separates the string by whitespace.

---

## Key Takeaways

* Lists store multiple values in one variable.
* Python uses zero-based indexing.
* Negative indexes count from the end.
* Slicing returns a new list without changing the original.
* `append()` adds to the end; `insert()` adds at a chosen position.
* `remove()` removes by value, `pop()` removes by index and returns the item, and `del` removes by index without returning it.
* `len()`, `min()`, `max()`, and `sum()` are built-in functions.
* `split()` converts a string into a list.

## New Vocabulary

* **List** – An ordered collection of values.
* **Element (Item)** – A value stored in a list.
* **Index** – The position of an element.
* **Zero-based indexing** – Counting starts at `0`.
* **Negative indexing** – Counting backward from the end.
* **Slice** – A portion of a list.
* **Method** – A function that belongs to an object.
* **Built-in function** – A function provided by Python that works on many types of objects.
