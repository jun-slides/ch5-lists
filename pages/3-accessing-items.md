---
layout: quote
---

# Accessing items by position

Each item has a position (**index**), starting from `0`:

<table>
  <thead>
    <tr><th>index</th><th>0</th><th>1</th><th>2</th><th>3</th></tr>
  </thead>
  <tbody>
    <tr><td>item</td><td><code>"apple"</code></td><td><code>"banana"</code></td><td><code>"orange"</code></td><td><code>"grape"</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Example: indexing

````md magic-move {lines:true}
```python {*|3}
fruits = ["apple", "banana", "orange", "grape"]

print(fruits[0])
print(fruits[1])
print(fruits[2])
```

```python {3}
fruits = ["apple", "banana", "orange", "grape"]

print("apple")
print(fruits[1])
print(fruits[2])
```

```python {3|4}
fruits = ["apple", "banana", "orange", "grape"]

print("apple")   # apple
print(fruits[1])
print(fruits[2])
```

```python {4}
fruits = ["apple", "banana", "orange", "grape"]

print("apple")   # apple
print("banana")
print(fruits[2])
```

```python {4|5}
fruits = ["apple", "banana", "orange", "grape"]

print("apple")   # apple
print("banana")   # banana
print(fruits[2])
```

```python {5}
fruits = ["apple", "banana", "orange", "grape"]

print("apple")   # apple
print("banana")   # banana
print("orange")
```

```python {5}
fruits = ["apple", "banana", "orange", "grape"]

print("apple")   # apple
print("banana")   # banana
print("orange")   # orange
```

```python {*}
fruits = ["apple", "banana", "orange", "grape"]

print(fruits[0])
print(fruits[1])
print(fruits[2])
```

````

<v-click>

[PREDICT] What will `fruits[3]` print?

</v-click>


<v-click>

[QUESTION] Why do you think computers start counting at 0?

</v-click>

---
layout: quote
---

# Negative indexing (from the end)

<table>
  <thead>
    <tr><th>index</th><th>0</th><th>1</th><th>2</th><th>3</th></tr>
  </thead>
  <tbody>
    <tr><td>item</td><td><code>"apple"</code></td><td><code>"banana"</code></td><td><code>"orange"</code></td><td><code>"grape"</code></td></tr>
    <tr><td>negative</td><td>-4</td><td>-3</td><td>-2</td><td>-1</td></tr>
  </tbody>
</table>

```python
fruits = ["apple", "banana", "orange", "grape"]

print(fruits[-1])  # grape (last item)
print(fruits[-2])  # orange (second to last)
```

<v-click>

[TRY IT] Create a list of 5 colors and print the first, last, and middle item.

</v-click>


---
layout: quote
zoom: 0.9
---

# Modifying list items

You can update any item by its index:

````md magic-move {lines:true}
```python {*|1-2}
groceries = ["milk", "bread", "eggs"]
print(groceries)

groceries[1] = "whole wheat bread"  # index 1 changes
print(groceries)
```

```python {2|4}
groceries = ["milk", "bread", "eggs"]
print(groceries)   # ["milk", "bread", "eggs"]

groceries[1] = "whole wheat bread"  # index 1 changes
print(groceries)
```

```python {5}
groceries = ["milk", "bread", "eggs"]
print(groceries)   # ["milk", "bread", "eggs"]

groceries[1] = "whole wheat bread"  # index 1 changes
print(groceries)   # ["milk", "whole wheat bread", "eggs"]
```

```python {*}
groceries = ["milk", "bread", "eggs"]
print(groceries)

groceries[1] = "whole wheat bread"  # index 1 changes
print(groceries)
```

````
