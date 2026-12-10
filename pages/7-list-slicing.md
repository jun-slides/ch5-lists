---
layout: quote
zoom: 1.3
---

# List slicing

Slicing lets you extract a **portion** of a list by specifying a range of indices.

```python
list[start:end]
```

<v-clicks>

- `start`: the index where the slice **begins** (included)
- `end`: the index where the slice **stops** (NOT included)

</v-clicks>


---
layout: quote
zoom: 1.3
---

# Example: fruits[1:4]

````md magic-move {lines:true}
```python {*|4}
fruits = ["apple", "banana", "cherry", "date", "melon"]
#            0         1         2        3        4

print(fruits[1:4])
```

```python {4}
fruits = ["apple", "banana", "cherry", "date", "melon"]
#            0         1         2        3        4

print(["banana", "cherry", "date"])
```

```python {*}
fruits = ["apple", "banana", "cherry", "date", "melon"]
#            0         1         2        3        4

print(fruits[1:4])
```

````

<v-click>

[QUESTION] Why does `fruits[1:4]` give 3 items, not 4?

</v-click>

<v-click>

**Answer:** the end index is exclusive. It stops just *before* it.

</v-click>


---
layout: quote
zoom: 1.3
---

# Leaving out the start or the end

You can simplify your slicing code by omitting the start or the end index

<v-clicks>

- Leave out the **start** and Python begins from index 0, so `fruits[:3]` is the same as `fruits[0:3]`
- Leave out the **end** and Python goes all the way to the last item
- Leave out **both** and you get a full copy of the list

</v-clicks>


---
layout: quote
zoom: 1.3
---

# Example: start and end left out

````md magic-move {lines:true}
```python {*|3}
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

print(fruits[:3])
print(fruits[2:])
print(fruits[:])
```

```python {3|4}
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

print(["apple", "banana", "cherry"])
print(fruits[2:])
print(fruits[:])
```

```python {4|5}
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

print(["apple", "banana", "cherry"])
print(["cherry", "date", "elderberry"])
print(fruits[:])
```

```python {5}
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

print(["apple", "banana", "cherry"])
print(["cherry", "date", "elderberry"])
print(["apple", "banana", "cherry", "date", "elderberry"])
```

```python {*}
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

print(fruits[:3])
print(fruits[2:])
print(fruits[:])
```

````


---
layout: quote
zoom: 1.2
---

# Using a step

You can add a third number to skip items:

```python
list[start:end:step]
```

````md magic-move {lines:true}
```python {*|3}
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print(numbers[::2])
print(numbers[1::2])
```

```python {3}
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print([0, 2, 4, 6, 8])
print(numbers[1::2])
```

```python {4}
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print([0, 2, 4, 6, 8])
print([1, 3, 5, 7, 9])
```

```python {*}
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print(numbers[::2])
print(numbers[1::2])
```

````

<v-click>

`[::2]` is every 2nd item. `[1::2]` is every 2nd item **starting from index 1**.

</v-click>


---
layout: quote
zoom: 1.3
---

# Reversing a list with slicing

Use a step of `-1` to reverse:

````md magic-move {lines:true}
```python {*|3}
colors = ["red", "green", "blue", "yellow"]

print(colors[::-1])
```

```python {3}
colors = ["red", "green", "blue", "yellow"]

print(["yellow", "blue", "green", "red"])
```

```python {*}
colors = ["red", "green", "blue", "yellow"]

print(colors[::-1])
```

````


