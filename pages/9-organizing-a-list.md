---
layout: quote
---

# In-place modification: a key idea

<v-clicks>

- String methods like `.upper()` and `.replace()` always **return a new value**. The original string is never changed, because strings are **immutable**.
- Lists are **mutable**, so some list methods work differently: they **modify the list directly in memory** and return `None`.
- This is called **in-place modification**.

</v-clicks>


---
layout: quote
zoom: 0.8
---

# Example: new value vs in-place

````md magic-move {lines:true}
```python {*|1-2}
name = "hello"
result = name.upper()
print(name)
print(result)

fruits = ["banana", "apple", "cherry"]
result = fruits.sort()
print(fruits)
print(result)
```

```python {2}
name = "hello"
result = "HELLO"
print(name)
print(result)

fruits = ["banana", "apple", "cherry"]
result = fruits.sort()
print(fruits)
print(result)
```

```python {3}
name = "hello"
result = "HELLO"
print(name)   # "hello" — original unchanged
print(result)

fruits = ["banana", "apple", "cherry"]
result = fruits.sort()
print(fruits)
print(result)
```

```python {4}
name = "hello"
result = "HELLO"
print(name)   # "hello" — original unchanged
print(result)   # "HELLO" — new value returned

fruits = ["banana", "apple", "cherry"]
result = fruits.sort()
print(fruits)
print(result)
```

```python {7}
name = "hello"
result = "HELLO"
print(name)   # "hello" — original unchanged
print(result)   # "HELLO" — new value returned

fruits = ["banana", "apple", "cherry"]
result = fruits.sort()   # sorts the list in place and returns None
print(fruits)
print(result)
```

```python {8}
name = "hello"
result = "HELLO"
print(name)   # "hello" — original unchanged
print(result)   # "HELLO" — new value returned

fruits = ["banana", "apple", "cherry"]
result = fruits.sort()   # sorts the list in place and returns None
print(fruits)   # ["apple", "banana", "cherry"] — list IS changed
print(result)
```

```python {9}
name = "hello"
result = "HELLO"
print(name)   # "hello" — original unchanged
print(result)   # "HELLO" — new value returned

fruits = ["banana", "apple", "cherry"]
result = fruits.sort()   # sorts the list in place and returns None
print(fruits)   # ["apple", "banana", "cherry"] — list IS changed
print(result)   # None — nothing is returned!
```

```python {*}
name = "hello"
result = name.upper()
print(name)
print(result)

fruits = ["banana", "apple", "cherry"]
result = fruits.sort()
print(fruits)
print(result)
```

````

<v-click>

[QUESTION] Why do you think Python makes `.sort()` modify in place rather than returning a new list?

</v-click>


---
layout: quote
---

# Sorting with .sort()

`.sort()` sorts the list in **ascending** order by default:

````md magic-move {lines:true}
```python {*|2}
scores = [45, 12, 99, 3, 67]
scores.sort()
print(scores)
```

```python {2}
scores = [45, 12, 99, 3, 67]
scores.sort()   # scores is now [3, 12, 45, 67, 99]
print(scores)
```

```python {3}
scores = [45, 12, 99, 3, 67]
scores.sort()   # scores is now [3, 12, 45, 67, 99]
print(scores)   # [3, 12, 45, 67, 99]
```

```python {*}
scores = [45, 12, 99, 3, 67]
scores.sort()
print(scores)
```

````


---
layout: quote
---

# Descending order

To sort in **descending** order, pass the `reverse` keyword argument:

```python
scores = [3, 12, 45, 67, 99]
scores.sort(reverse=True)
print(scores)  # [99, 67, 45, 12, 3]
```

<v-click>

A **keyword argument** is when you pass a value by naming it explicitly (`reverse=True`) rather than just by position. You'll see this pattern a lot in Python.

</v-click>


---
layout: quote
---

# Sorting strings

It works on lists of strings too (alphabetically):

```python
names = ["Charlie", "Alice", "Bob"]
names.sort()
print(names)  # ["Alice", "Bob", "Charlie"]

names.sort(reverse=True)
print(names)  # ["Charlie", "Bob", "Alice"]
```

<v-click>

[TRY IT] Create a list of 5 numbers in random order and sort it both ascending and descending.

</v-click>


---
layout: quote
---

# Reversing with .reverse()

`.reverse()` flips the list order in place. It doesn't sort, it just reverses whatever order the items are already in.

````md magic-move {lines:true}
```python {*|2}
steps = ["wake up", "shower", "breakfast", "go to work"]
steps.reverse()
print(steps)
```

```python {3}
steps = ["wake up", "shower", "breakfast", "go to work"]
steps.reverse()
print(steps)   # ["go to work", "breakfast", "shower", "wake up"]
```

```python {*}
steps = ["wake up", "shower", "breakfast", "go to work"]
steps.reverse()
print(steps)
```

````


---
layout: quote
---

# .reverse() vs [::-1]

[QUESTION] What's the difference between `steps.reverse()` and `steps[::-1]`?

<v-click>

**Answer:** `.reverse()` modifies the original list in place and returns `None`. `[::-1]` returns a **new** reversed list and leaves the original untouched.

</v-click>


---
layout: quote
zoom: 0.9
---

# Copying a list: the trap

This is one of the most common mistakes beginners make. Watch carefully:

````md magic-move {lines:true}
```python {*|1|2}
original = ["apple", "banana", "cherry"]
my_list = original  # ⚠️ This is NOT a copy!

my_list.append("date")
print(original)
```

```python {4}
original = ["apple", "banana", "cherry"]
my_list = original  # ⚠️ This is NOT a copy!

my_list.append("date")
print(original)
```

```python {5}
original = ["apple", "banana", "cherry"]
my_list = original  # ⚠️ This is NOT a copy!

my_list.append("date")
print(original)   # ["apple", "banana", "cherry", "date"] 😱
```

```python {*}
original = ["apple", "banana", "cherry"]
my_list = original  # ⚠️ This is NOT a copy!

my_list.append("date")
print(original)
```

````


---
layout: quote
---

# Why did original change?

When you write `my_list = original`, both variables **point to the same list in memory**.

```mermaid {scale: 0.8}
flowchart LR
    A["original"] --> L["📋 the one and only list<br>apple, banana, cherry, date"]
    B["my_list"] --> L
```

<v-click>

There is only **one** list. Changing one changes the other.

</v-click>


---
layout: quote
zoom: 0.9
---

# Copying a list: the right way

To make an **actual independent copy**, use `.copy()` or slicing `[:]`:

````md magic-move {lines:true}
```python {*|3-4}
original = ["apple", "banana", "cherry"]

my_list = original.copy()  # ✅ A real copy
# or: my_list = original[:]

my_list.append("date")
print(original)
print(my_list)
```

```python {6}
original = ["apple", "banana", "cherry"]

my_list = original.copy()  # ✅ A real copy
# or: my_list = original[:]

my_list.append("date")
print(original)
print(my_list)
```

```python {7}
original = ["apple", "banana", "cherry"]

my_list = original.copy()  # ✅ A real copy
# or: my_list = original[:]

my_list.append("date")
print(original)   # ["apple", "banana", "cherry"] — untouched
print(my_list)
```

```python {8}
original = ["apple", "banana", "cherry"]

my_list = original.copy()  # ✅ A real copy
# or: my_list = original[:]

my_list.append("date")
print(original)   # ["apple", "banana", "cherry"] — untouched
print(my_list)   # ["apple", "banana", "cherry", "date"]
```

```python {*}
original = ["apple", "banana", "cherry"]

my_list = original.copy()  # ✅ A real copy
# or: my_list = original[:]

my_list.append("date")
print(original)
print(my_list)
```

````


---
layout: quote
---

# Same address or new house?

```mermaid {scale: 0.8}
flowchart LR
    A["original"] --> L1["📋 apple, banana, cherry"]
    B["my_list"] --> L2["📋 apple, banana, cherry, date"]
```

<v-click>

`my_list = original` gives both variables the **same address**.

</v-click>

<v-click>

`.copy()` builds a **new house with the same contents**.

</v-click>


---
layout: quote
---

# Your turn

[QUESTION] Can you think of a situation in a real program where accidentally modifying the original list could cause a bug?

<v-click>

[TRY IT] Create a list, assign it to a second variable *without* `.copy()`, modify the second one, and observe what happens to the first.

</v-click>
