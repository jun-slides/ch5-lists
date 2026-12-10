---
layout: quote
zoom: 1.3
---

# Slicing works on strings too!

Strings and lists are both **sequences**, so slicing works identically:

````md magic-move {lines:true}
```python {*|4}
name = "Alexander"
#       012345678

print(name[0:4])
print(name[:4])
print(name[4:])
print(name[::-1])
```

```python {4|5}
name = "Alexander"
#       012345678

print("Alex")
print(name[:4])
print(name[4:])
print(name[::-1])
```

```python {5|6}
name = "Alexander"
#       012345678

print("Alex")
print("Alex")
print(name[4:])
print(name[::-1])
```

```python {6|7}
name = "Alexander"
#       012345678

print("Alex")
print("Alex")
print("ander")
print(name[::-1])
```

```python {7}
name = "Alexander"
#       012345678

print("Alex")
print("Alex")
print("ander")
print("rednaxelA")
```

```python {*}
name = "Alexander"
#       012345678

print(name[0:4])
print(name[:4])
print(name[4:])
print(name[::-1])
```

````

<v-click>

[TRY IT] Slice your own name in different ways.

</v-click>


---
layout: quote
---

# Lists and strings: more in common than you think

Both are **sequences** in Python, so many operations work on both:

<table>
  <thead>
    <tr><th>Operation</th><th>List example</th><th>String example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Indexing</td><td><code>fruits[0]</code></td><td><code>name[0]</code></td></tr>
    <tr v-click><td>Negative index</td><td><code>fruits[-1]</code></td><td><code>name[-1]</code></td></tr>
    <tr v-click><td>Slicing</td><td><code>fruits[1:3]</code></td><td><code>name[1:3]</code></td></tr>
    <tr v-click><td>Length</td><td><code>len(fruits)</code></td><td><code>len(name)</code></td></tr>
    <tr v-click><td>Membership</td><td><code>"apple" in fruits</code></td><td><code>"a" in name</code></td></tr>
  </tbody>
</table>


---
layout: quote
zoom: 1.3
---

# Strings are *immutable*

The main difference: strings are **immutable** (can't change individual characters), while lists are **mutable** (can change items).

```python {*|1-3|5-7}
# Lists — mutable (can change items)
fruits = ["apple", "banana"]
fruits[0] = "cherry"  # Works!

# Strings — immutable (can't change characters)
name = "Hello"
name[0] = "J"  # TypeError! Strings can't be changed this way
```
