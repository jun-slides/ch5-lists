---
layout: quote
---

# Exercises: List slicing

Solutions appear on click.


---
layout: quote
zoom: 0.85
---

# 1. First three colors

```python
colors = ["red", "orange", "yellow", "green", "blue", "indigo", "violet"]

# Print the first 3 colors using slicing
# Expected: ["red", "orange", "yellow"]
```

<v-click>

**Solution**

```python
print(colors[:3])
```

</v-click>


---
layout: quote
zoom: 0.85
---

# 2. Last two colors

```python
colors = ["red", "orange", "yellow", "green", "blue", "indigo", "violet"]

# Print the last 2 colors using slicing
# Expected: ["indigo", "violet"]
```

<v-click>

**Solution**

```python
print(colors[-2:])
# or: print(colors[5:])
```

</v-click>


---
layout: quote
zoom: 0.85
---

# 3. Middle section

```python
colors = ["red", "orange", "yellow", "green", "blue", "indigo", "violet"]

# Print colors from index 1 to 4 (orange through blue)
# Expected: ["orange", "yellow", "green", "blue"]
```

<v-click>

**Solution**

```python
print(colors[1:5])
```

</v-click>


---
layout: quote
zoom: 0.85
---

# 4. Every other color

```python
colors = ["red", "orange", "yellow", "green", "blue", "indigo", "violet"]

# Print every other color starting from the first
# Expected: ["red", "yellow", "blue", "violet"]
```

<v-click>

**Solution**

```python
print(colors[::2])
```

</v-click>


---
layout: quote
zoom: 0.85
---

# 5. String slicing

```python
message = "Hello, World!"

# Print just "Hello" using slicing
# Print just "World" using slicing
# Print the message reversed
```

<v-click>

**Solution**

```python
message = "Hello, World!"

print(message[:5])      # "Hello"
print(message[7:12])    # "World"
print(message[::-1])    # "!dlroW ,olleH"
```

</v-click>
