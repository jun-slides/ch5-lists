---
layout: quote
zoom: 1.3
---

# Handy list methods

Python lists come with built-in methods that make common tasks much easier. First up: **finding** and **counting**.


---
layout: quote
---

# Finding items with .index()

`.index()` tells you **where** an item is in the list. It returns the first index where the value is found.

````md magic-move {lines:true}
```python {*|2}
colors = ["red", "green", "blue", "green"]
print(colors.index("green"))
```

```python {2}
colors = ["red", "green", "blue", "green"]
print(1)
```

```python {2}
colors = ["red", "green", "blue", "green"]
print(1)   # 1 — first occurrence
```

```python {*}
colors = ["red", "green", "blue", "green"]
print(colors.index("green"))
```

````

<v-click>

You could write it yourself

</v-click>

<v-click>

```python
colors = ["red", "green", "blue", "green"]

for i in range(len(colors)):
    if colors[i] == "green":
        print(i)
        break
```

</v-click>


<v-click>

`.index()` is just a convenient shortcut. You don't need to memorise it, but it's good to know it exists.

</v-click>

<v-click>

[TRY IT] Create a list and use `.index()` to find the position of one of the items.

</v-click>


---
layout: quote
---

# Counting with .count()

`.count()` tells you how many times a value appears in a list.

````md magic-move {lines:true}
```python {*|2-3}
votes = ["yes", "no", "yes", "yes", "no", "yes"]
print(votes.count("yes"))
print(votes.count("no"))
```

```python {2}
votes = ["yes", "no", "yes", "yes", "no", "yes"]
print(4)
print(votes.count("no"))
```

```python {3}
votes = ["yes", "no", "yes", "yes", "no", "yes"]
print(4)
print(2)
```

```python {*}
votes = ["yes", "no", "yes", "yes", "no", "yes"]
print(votes.count("yes"))
print(votes.count("no"))
```

````

<v-click>

[QUESTION] When might `.count()` be useful in a real app? (Think: votes, survey results, game scores...)

</v-click>

<v-click>

Again, you could write it yourself

</v-click>

<v-click>


```python
votes = ["yes", "no", "yes", "yes", "no", "yes"]

total = 0
for vote in votes:
    if vote == "yes":
        total += 1
print(total)  # 4
```

</v-click>

