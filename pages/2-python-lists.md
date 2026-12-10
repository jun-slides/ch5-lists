---
layout: quote
zoom: 1.4
---

# Lists

---
layout: quote
zoom: 1.2
---

# Lists are everywhere


Almost everything in the digital world is a list:

<v-clicks>

- On YouTube, each video has a **list of comments**
- On Instagram, each account has a **list of posts**
- An ecommerce store has a **list of products**
- On Preply, each tutor has a **list of students** and each student has a **list of lessons**
- A chat history is simply a **list of messages**
- On your PC, a folder is simply a **list of files and folders**

</v-clicks>

<v-click>

Once you learn lists, you'll start seeing them everywhere.

</v-click>


---
layout: quote
zoom: 1.4
---

# What is a list?

A **list** is a data structure for storing multiple related items together.


---
layout: quote
zoom: 1.4
---

# The problem without lists

```python
state1 = "Delaware"
state2 = "Pennsylvania"
state3 = "New Jersey"
# ...50 variables? That's tedious!
```


---
layout: quote
zoom: 1.4
---

# The solution: lists

```python
states = ["Delaware", "Pennsylvania", "New Jersey", "Georgia"]
```

**Key syntax:**

<v-clicks>

- Square brackets `[]` contain the list
- Items are separated by commas
- Items can be any data type (strings, numbers, even mixed!)

</v-clicks>


---
layout: quote
zoom: 1.4
---

# Why lists matter

<v-clicks>

1. **Grouping**: keep related data together
2. **Order**: items maintain their position
3. **Efficiency**: one variable instead of many
4. **Iteration**: performing the same action on each of the items

</v-clicks>




---
layout: quote
zoom: 1.2
---

# More list examples

```python
# list containing string values
fruits = ["apple", "banana", "orange"]
print(fruits)
```

<br>

<v-click>

```python
# list containing numerical values
numbers = [10, 20, 30, 40, 50]
print(numbers)
```

</v-click>


---
layout: quote
zoom: 1.3
---

# Nested lists

Lists can contain other lists:

````md magic-move {lines:true}
```python {*|4}
fruits = ["Strawberries", "Apples", "Grapes"]
vegetables = ["Spinach", "Kale", "Celery"]

food = [fruits, vegetables]  # List of lists!
```


```python {4}
fruits = ["Strawberries", "Apples", "Grapes"]
vegetables = ["Spinach", "Kale", "Celery"]

food = [["Strawberries", "Apples", "Grapes"], ["Strawberries", "Apples", "Grapes"]] 
```

```python {4-7|*}
fruits = ["Strawberries", "Apples", "Grapes"]
vegetables = ["Spinach", "Kale", "Celery"]

food = [
    ["Strawberries", "Apples", "Grapes"], 
    ["Strawberries", "Apples", "Grapes"]
] 
```
````


---
layout: quote
---

# Length of a list

`len()` is a versatile function: it behaves differently depending on the *type* of value you pass in. 
<br>
For a string it counts characters, for a list it counts the **items**.

````md magic-move {lines:true}
```python {*|1|3}
names = ["Alice", "Bob", "Charlie", "Diana"]

print(len(names))
```

```python {3}
names = ["Alice", "Bob", "Charlie", "Diana"]

print(4)
```

```python {3}
names = ["Alice", "Bob", "Charlie", "Diana"]

print(4)           # Output: 4
```

```python {*}
names = ["Alice", "Bob", "Charlie", "Diana"]

print(len(names))  # Output: 4
```

````

<v-click>

It's `4` because there are 4 names in the list.

</v-click>
