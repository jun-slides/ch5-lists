---
layout: quote
zoom: 0.85
---

# Adding to the end with .append()

`.append()` adds a single item to the **end** of a list. Each call grows the list by one.

````md magic-move {lines:true}
```python {*|1-2}
guests = ["Alice", "Bob"]
print(guests)

guests.append("Charlie")
print(guests)

guests.append("Diana")
print(guests)
```

```python {2}
guests = ["Alice", "Bob"]
print(guests)   # ["Alice", "Bob"]

guests.append("Charlie")
print(guests)

guests.append("Diana")
print(guests)
```

```python {4}
guests = ["Alice", "Bob"]
print(guests)   # ["Alice", "Bob"]

guests.append("Charlie")
print(guests)

guests.append("Diana")
print(guests)
```

```python {5}
guests = ["Alice", "Bob"]
print(guests)   # ["Alice", "Bob"]

guests.append("Charlie")
print(guests)   # ["Alice", "Bob", "Charlie"]

guests.append("Diana")
print(guests)
```

```python {7}
guests = ["Alice", "Bob"]
print(guests)   # ["Alice", "Bob"]

guests.append("Charlie")
print(guests)   # ["Alice", "Bob", "Charlie"]

guests.append("Diana")
print(guests)
```

```python {8}
guests = ["Alice", "Bob"]
print(guests)   # ["Alice", "Bob"]

guests.append("Charlie")
print(guests)   # ["Alice", "Bob", "Charlie"]

guests.append("Diana")
print(guests)   # ["Alice", "Bob", "Charlie", "Diana"]
```

```python {*}
guests = ["Alice", "Bob"]
print(guests)

guests.append("Charlie")
print(guests)

guests.append("Diana")
print(guests)
```

````

<v-click>

[TRY IT] Start with an empty list `[]` and add 3 names to it.

</v-click>


---
layout: quote
zoom: 0.9
---

# Adding multiple items with .extend()

`.extend()` adds every item from another list onto the end of your list. It's useful when you want to combine two lists together.

````md magic-move {lines:true}
```python {*|3}
guests = ["Alice", "Bob", "Charlie", "Diana"]

guests.extend(["Eric", "Fred"])
print(guests)
```

```python {4}
guests = ["Alice", "Bob", "Charlie", "Diana"]

guests.extend(["Eric", "Fred"])
print(guests)   # ["Alice", "Bob", "Charlie", "Diana", "Eric", "Fred"]
```

```python {*}
guests = ["Alice", "Bob", "Charlie", "Diana"]

guests.extend(["Eric", "Fred"])
print(guests)
```

````


---
layout: quote
zoom: 0.8
---

# Removing items with .pop()

`.pop()` removes and **returns** an item from the list. With no argument it removes the last item. Pass an index to remove a specific position.

````md magic-move {lines:true}
```python {*|3}
colors = ["red", "green", "blue", "yellow"]

removed = colors.pop()  # Remove last item
print(f"Removed: {removed}")
print(colors)

removed = colors.pop(0)  # Remove first item
print(f"Removed: {removed}")
print(colors)
```

```python {3}
colors = ["red", "green", "blue", "yellow"]

removed = "yellow"  # Remove last item
print(f"Removed: {removed}")
print(colors)

removed = colors.pop(0)  # Remove first item
print(f"Removed: {removed}")
print(colors)
```

```python {4}
colors = ["red", "green", "blue", "yellow"]

removed = "yellow"  # Remove last item
print(f"Removed: {removed}")   # Removed: yellow
print(colors)

removed = colors.pop(0)  # Remove first item
print(f"Removed: {removed}")
print(colors)
```

```python {5}
colors = ["red", "green", "blue", "yellow"]

removed = "yellow"  # Remove last item
print(f"Removed: {removed}")   # Removed: yellow
print(colors)   # ["red", "green", "blue"]

removed = colors.pop(0)  # Remove first item
print(f"Removed: {removed}")
print(colors)
```

```python {7}
colors = ["red", "green", "blue", "yellow"]

removed = "yellow"  # Remove last item
print(f"Removed: {removed}")   # Removed: yellow
print(colors)   # ["red", "green", "blue"]

removed = "red"  # Remove first item
print(f"Removed: {removed}")
print(colors)
```

```python {8}
colors = ["red", "green", "blue", "yellow"]

removed = "yellow"  # Remove last item
print(f"Removed: {removed}")   # Removed: yellow
print(colors)   # ["red", "green", "blue"]

removed = "red"  # Remove first item
print(f"Removed: {removed}")   # Removed: red
print(colors)
```

```python {9}
colors = ["red", "green", "blue", "yellow"]

removed = "yellow"  # Remove last item
print(f"Removed: {removed}")   # Removed: yellow
print(colors)   # ["red", "green", "blue"]

removed = "red"  # Remove first item
print(f"Removed: {removed}")   # Removed: red
print(colors)   # ["green", "blue"]
```

```python {*}
colors = ["red", "green", "blue", "yellow"]

removed = colors.pop()  # Remove last item
print(f"Removed: {removed}")
print(colors)

removed = colors.pop(0)  # Remove first item
print(f"Removed: {removed}")
print(colors)
```

````


---
layout: quote
zoom: 0.9
---

# Removing items with .remove()

`.remove()` searches for the first occurrence of a value and removes it. Unlike `.pop()`, you pass the **value** itself, not its index.

````md magic-move {lines:true}
```python {*|3}
tasks = ["email", "meeting", "lunch", "report"]

tasks.remove("meeting")  # Remove by value
print(tasks)
```

```python {4}
tasks = ["email", "meeting", "lunch", "report"]

tasks.remove("meeting")  # Remove by value
print(tasks)   # ["email", "lunch", "report"]
```

```python {*}
tasks = ["email", "meeting", "lunch", "report"]

tasks.remove("meeting")  # Remove by value
print(tasks)
```

````

<v-click>

`.remove()` deletes only the **first** occurrence of the value. If the same value appears more than once, you'll need a loop to remove every occurrence.

</v-click>


---
layout: quote
---

# .pop() vs .remove()

<table>
  <thead>
    <tr><th>Method</th><th>You pass in...</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>.pop()</code></td><td>nothing (removes the last item)</td><td><code>colors.pop()</code></td></tr>
    <tr v-click><td><code>.pop(index)</code></td><td>the position of the item</td><td><code>colors.pop(0)</code></td></tr>
    <tr v-click><td><code>.remove(value)</code></td><td>the value itself</td><td><code>tasks.remove("meeting")</code></td></tr>
  </tbody>
</table>
