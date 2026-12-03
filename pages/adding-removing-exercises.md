---
layout: quote
---

# Exercises: adding and removing items

Solutions appear on click.


---
layout: quote
zoom: 0.85
---

# 1. Build a shopping list

```python
# Start with an empty list called shopping
# Add "milk", "bread", and "eggs" one at a time using .append()
# Print the list after each addition
```

<v-click>

**Solution**

```python
shopping = []

shopping.append("milk")
print(shopping)  # ["milk"]

shopping.append("bread")
print(shopping)  # ["milk", "bread"]

shopping.append("eggs")
print(shopping)  # ["milk", "bread", "eggs"]
```

</v-click>


---
layout: quote
zoom: 0.7
---

# 2. Party guest list

```python
guests = ["Alice", "Bob", "Charlie"]

# 1. Add "Diana" to the end
# 2. Charlie can't make it — remove him
# 3. Add "Eve" and "Frank" at once using .extend()
# 4. Remove the last person using .pop()
# 5. Print the final guest list and how many guests
```


---
layout: quote
zoom: 0.7
---

# 2. Party guest list: solution

```python
guests = ["Alice", "Bob", "Charlie"]

# 1. Add "Diana" to the end
guests.append('Diana')
print(f"Added Diana: {guests}")
print()

# 2. Charlie can't make it — remove him
guests.remove("Charlie")
print(f"Removed Charlie: {guests}")
print()

# 3. Add "Eve" and "Frank" at once using .extend()
guests.extend(['Eve', 'Frank'])
print(f"Added Eve and Frank: {guests}")
print()

# 4. Remove the last person using .pop()
last_person = guests.pop()
print(f"Removed last person: '{last_person}'")
print()

# 5. Print the final guest list and how many guests
print(f"Final list: {guests}")
print(f"Total guests: {len(guests)}")
```


---
layout: quote
zoom: 0.8
---

# 3. Todo list manager

```python
todos = ["Buy groceries", "Clean room", "Do homework"]

# Print the current todo list and how many tasks
# Add "Walk the dog" to the list
# The user finished "Clean room" — remove it
# Print the updated list
# Pop the first item (it's done!) and print what was completed
# Print the final list
```


---
layout: quote
zoom: 0.8
---

# 3. Todo list manager: solution

```python
todos = ["Buy groceries", "Clean room", "Do homework"]

print(f"Todo list: {todos}")
print(f"Tasks remaining: {len(todos)}")

todos.append("Walk the dog")
todos.remove("Clean room")
print(f"Updated: {todos}")

done = todos.pop(0)
print(f"Completed: {done}")
print(f"Final list: {todos}")
```
