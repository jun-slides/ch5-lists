---
layout: quote
---

# Exercises: Organizing a list

Solutions appear on click.


---
layout: quote
zoom: 0.8
---

# 1. Sort and reverse

```python
temperatures = [22, 35, 18, 29, 41, 15, 27]

# Sort from lowest to highest and print
# Print the coldest and hottest day
# Sort from highest to lowest using reverse=True and print
```

<v-click>

**Solution**

```python
temperatures = [22, 35, 18, 29, 41, 15, 27]

temperatures.sort()
print(temperatures)
print(f"Coldest: {temperatures[0]}")
print(f"Hottest: {temperatures[-1]}")

temperatures.sort(reverse=True)
print(temperatures)
```

</v-click>


---
layout: quote
zoom: 0.85
---

# 2. Vote counter

```python
responses = ["yes", "no", "yes", "yes", "no", "yes", "no", "yes"]

# Count how many said "yes" and how many said "no"
# Print the result
```

<v-click>

**Solution**

```python
yes_count = responses.count("yes")
no_count = responses.count("no")
print(f"Yes: {yes_count}, No: {no_count}")
```

</v-click>


---
layout: quote
zoom: 0.8
---

# 3. The copy trap

```python
team_a = ["Alice", "Bob", "Charlie"]
team_b = team_a

team_b.append("Diana")

# Before running: what do you think team_a contains?
print(team_a)
print(team_b)

# Now fix it so team_b is a real independent copy
```

<v-click>

**Solution**

```python
team_a = ["Alice", "Bob", "Charlie"]
team_b = team_a.copy()  # or team_a[:]

team_b.append("Diana")

print(team_a)  # ["Alice", "Bob", "Charlie"]
print(team_b)  # ["Alice", "Bob", "Charlie", "Diana"]
```

</v-click>
