---
layout: quote
---

# Simple exercises to practice in

Solutions appear on click.


---
layout: quote
---

# 1. Is it on the menu?

```python
menu = ["burger", "pizza", "pasta", "salad", "soup"]

# Ask the user what they want to order
# If the item is on the menu, print "Great choice! One [item] coming up!"
# If not, print "Sorry, we don't have [item]."
```

<v-click>

**Solution**

```python
menu = ["burger", "pizza", "pasta", "salad", "soup"]

order = input("What would you like to order? ").lower()

if order in menu:
    print(f"Great choice! One {order} coming up!")
else:
    print(f"Sorry, we don't have {order}.")
```

</v-click>


---
layout: quote
---

# 2. Vowel checker

```python
vowels = ["a", "e", "i", "o", "u"]

# Ask the user for a single letter
# Check if it's a vowel or consonant using the list
# Print the result
```

<v-click>

**Solution**

```python
vowels = ["a", "e", "i", "o", "u"]

letter = input("Enter a letter: ").lower()

if letter in vowels:
    print(f"{letter} is a vowel.")
else:
    print(f"{letter} is a consonant.")
```

</v-click>
