---
layout: quote
---

# Accessing items by position

Each item has a position (**index**), starting from `0`:


````md magic-move {lines:true}
```python {*|1-2|1-2,4}
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3

print(fruits[0])
print(fruits[1])
print(fruits[2])
```

```python {1-2,4}
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3

print("apple")
print(fruits[1])
print(fruits[2])
```

```python {1-2,4|1-2,5}
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3

print("apple")    # Output: apple
print(fruits[1])
print(fruits[2])
```

```python {1-2,5}
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3

print("apple")    # Output: apple
print("banana")
print(fruits[2])
```

```python {1-2,5|1-2,6}
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3

print("apple")    # Output: apple
print("banana")   # Output: banana
print(fruits[2])
```

```python {1-2,6}
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3

print("apple")    # Output: apple
print("banana")   # Output: banana
print("orange")
```

```python {1-2,6}
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3

print("apple")    # Output: apple
print("banana")   # Output: banana
print("orange")   # Output: orange
```

```python {*}
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3

print(fruits[0])    # Output: apple
print(fruits[1])    # Output: banana
print(fruits[2])    # Output: orange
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
Python also supports negative index, starts from the `-1`

```python
fruits = ["apple", "banana", "orange", "grape"]
#            0         1        2         3
#           -4        -3       -2        -1


print(fruits[-1])  # grape (last item)
print(fruits[-2])  # orange (second to last)
```


---
layout: quote
zoom: 1.2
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
