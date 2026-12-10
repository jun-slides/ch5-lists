---
layout: quote
---

# Exercises: Indexing

Work through these exercises. Solutions appear on click.


---
layout: quote
zoom: 1.3
---

# 1. Basic indexing

````md magic-move {lines:true}
```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]

# Print the first animal
# Print the third animal
# Print the last animal using a positive index
# Print the last animal using a negative index
```

```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]
#            0      1         2         3        4          5          6

# Print the first animal
# Print the third animal
# Print the last animal using a positive index
# Print the last animal using a negative index
```



```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]
#            0      1         2         3        4          5          6

# Print the first animal
print(animals[0])    # cat

# Print the third animal
print(animals[2])    # elephant

# Print the last animal using a positive index
print(animals[6])    # iguana

# Print the last animal using a negative index
print(animals[-1])   # iguana

```
````


---
layout: quote
zoom: 1.3
---

# 2. Negative indexing

````md magic-move {lines:true}
```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]

# Print the second-last item (hamster) 
# Print the third-last item  (giraffe)
```

```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]
#           -7     -6        -5        -4       -3         -2         -1

# Print the second-last item (hamster) 
# Print the third-last item  (giraffe)
```

```python
animals = ["cat", "dog", "elephant", "fish", "giraffe", "hamster", "iguana"]
#           -7     -6        -5        -4       -3         -2         -1

# Print the second-last item (hamster) 
print(animals[-2])   # hamster

# Print the third-last item  (giraffe)
print(animals[-3])   # giraffe
```
````

---
layout: quote
zoom: 1.3
---

# 3. Find the middle item

````md magic-move {lines:true}
```python
names = ["alice", "bob", "charlie", "david", "eric"]

# Print the middle name
```


```python
names = ["alice", "bob", "charlie", "david", "eric"]

# Print the middle name
# Hint: use len() and // (integer division)
```


```python
names = ["alice", "bob", "charlie", "david", "eric"]

# Print the middle name
middle = len(names) // 2
print(names[middle])   # charlie
```
````


---
layout: quote
zoom: 1.3
---

# 4. Swap first and last

````md magic-move {lines:true}
```python
colors = ["red", "green", "blue", "yellow"]

# Swap the first and last items
# Print the modified list
# Expected: ["yellow", "green", "blue", "red"]
```



```python
colors = ["red", "green", "blue", "yellow"]

first = colors[0]
colors[0] = colors[-1]
colors[-1] = first
print(colors)  # ["yellow", "green", "blue", "red"]
```
````


---
layout: quote
zoom: 1.2
---

# More exercises

<v-clicks>

- **3-1. Names:** Store the names of a few of your friends in a list called `names`. Print each person's name by accessing each element in the list, one at a time.
- **3-2. Greetings:** Start with the list you used in Exercise 3-1, but instead of just printing each person's name, print a message to them. The text of each message should be the same, but each message should be personalized with the person's name.
- **3-3. Your Own List:** Think of your favorite mode of transportation, such as a motorcycle or a car, and make a list that stores several examples. Use your list to print a series of statements about these items, such as "I would like to own a Honda motorcycle."

</v-clicks>
