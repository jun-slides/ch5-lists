---
layout: quote
---

# Exercises: Indexing

Work through these in the shared editor. Solutions appear on click.


---
layout: quote
zoom: 0.85
---

# 1. Basic indexing

```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]

# Print the first animal
# Print the third animal
# Print the last animal using a positive index
# Print the last animal using a negative index
```

<v-click>

**Solution**

```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]

print(animals[0])    # cat
print(animals[2])    # elephant
print(animals[6])    # iguana
print(animals[-1])   # iguana
```

</v-click>


---
layout: quote
zoom: 0.85
---

# 2. Negative indexing

```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]

# Print the second-to-last item in the list
# Print the third-to-last item in the list
```

<v-click>

**Solution**

```python
print(animals[-2])   # hamster
print(animals[-3])   # giraffe
```

</v-click>


---
layout: quote
zoom: 0.85
---

# 3. Find the middle item

```python
names = ["alice", "bob", "charlie", "david", "eric"]

# Print the middle name
# Hint: use len() and // (integer division)
```

<v-click>

**Solution**

```python
names = ["alice", "bob", "charlie", "david", "eric"]

middle = len(names) // 2
print(names[middle])   # charlie
```

</v-click>


---
layout: quote
zoom: 0.85
---

# 4. Swap first and last

```python
colors = ["red", "green", "blue", "yellow"]

# Swap the first and last items
# Print the modified list
# Expected: ["yellow", "green", "blue", "red"]
```

<v-click>

**Solution**

```python
colors = ["red", "green", "blue", "yellow"]

first = colors[0]
colors[0] = colors[-1]
colors[-1] = first
print(colors)  # ["yellow", "green", "blue", "red"]
```

</v-click>


---
layout: quote
zoom: 0.9
---

# More exercises

Try these short programs to get some firsthand experience with Python's lists.

<v-clicks>

- **3-1. Names:** Store the names of a few of your friends in a list called `names`. Print each person's name by accessing each element in the list, one at a time.
- **3-2. Greetings:** Start with the list you used in Exercise 3-1, but instead of just printing each person's name, print a message to them. The text of each message should be the same, but each message should be personalized with the person's name.
- **3-3. Your Own List:** Think of your favorite mode of transportation, such as a motorcycle or a car, and make a list that stores several examples. Use your list to print a series of statements about these items, such as "I would like to own a Honda motorcycle."

</v-clicks>
