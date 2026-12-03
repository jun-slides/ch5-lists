---
layout: quote
zoom: 0.9
---

# The IndexError

Trying to access an index that doesn't exist causes an **IndexError**:


```python {*|2}
friends = ["Alice", "Bob", "Charlie", "David", "Eric"]  # 5 friends (index 0-4)
last_friend = friends[5]  # IndexError: list index out of range
print(last_friend)
```

<v-click>

```text
IndexError: list index out of range
```

</v-click>

<br>

<v-click>


<table>
  <thead>
    <tr><th>index</th><th>0</th><th>1</th><th>2</th><th>3</th><th>4</th></tr>
  </thead>
  <tbody>
    <tr><td>item</td><td><code>"Alice"</code></td><td><code>"Bob"</code></td><td><code>"Charlie"</code></td><td><code>"David"</code></td><td><code>"Eric"</code></td></tr>
  </tbody>
</table>

</v-click>


---
layout: quote
---

# Avoiding off-by-one errors

````md magic-move {lines:true}
```python {*|3}
friends = ["Alice", "Bob", "Charlie", "David", "Eric"]

total_friends = len(friends)
print(friends[total_friends - 1])
```

```python {3|4}
friends = ["Alice", "Bob", "Charlie", "David", "Eric"]

total_friends = 5
print(friends[total_friends - 1])
```

```python {4}
friends = ["Alice", "Bob", "Charlie", "David", "Eric"]

total_friends = 5
print(friends[5 - 1])
```

```python {4}
friends = ["Alice", "Bob", "Charlie", "David", "Eric"]

total_friends = 5
print(friends[4])
```

```python {4}
friends = ["Alice", "Bob", "Charlie", "David", "Eric"]

total_friends = 5
print("Eric")
```

```python {4}
friends = ["Alice", "Bob", "Charlie", "David", "Eric"]

total_friends = 5
print("Eric")   # Eric
```

```python {*}
friends = ["Alice", "Bob", "Charlie", "David", "Eric"]

total_friends = len(friends)
print(friends[total_friends - 1])
```

````

<v-click>

**Remember:** if you have 50 items, the last index is 49 (not 50).

</v-click>
