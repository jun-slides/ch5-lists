---
layout: quote
---

# Exercise: Roulette

Randomly picks someone from a group of people.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/d21ffcb77f7c?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

You are going to write a program that will select a random name from a list of names.

<v-click>

The person selected will have to pay for everybody's food bill. 💸

</v-click>


---
layout: quote
zoom: 0.9
---

# Starting code

```python
import random

names = [
    'Alice', 'Bob', 'Charlie', 'David', 'Eric', 'Fred', 'George', 'Hannah',
    'Ian', 'Jack', 'Karen', 'Liam', 'Mona', 'Nathan', 'Olivia', 'Paul',
    'Quincy', 'Rachel', 'Sam', 'Tina', 'Uma', 'Victor', 'Wendy', 'Xavier',
    'Yara', 'Zach'
]

# Get the total number of items in list.

# Generate random numbers between 0 and the last index.

# Choose and print a random name.
```


---
layout: quote
zoom: 0.9
---

# Solution

````md magic-move {lines:true}
```python {*}
import random

names = [
    'Alice', 'Bob', 'Charlie', 'David', 'Eric', 'Fred', 'George', 'Hannah',
    'Ian', 'Jack', 'Karen', 'Liam', 'Mona', 'Nathan', 'Olivia', 'Paul',
    'Quincy', 'Rachel', 'Sam', 'Tina', 'Uma', 'Victor', 'Wendy', 'Xavier',
    'Yara', 'Zach'
]
```

```python {10-11}
import random

names = [
    'Alice', 'Bob', 'Charlie', 'David', 'Eric', 'Fred', 'George', 'Hannah',
    'Ian', 'Jack', 'Karen', 'Liam', 'Mona', 'Nathan', 'Olivia', 'Paul',
    'Quincy', 'Rachel', 'Sam', 'Tina', 'Uma', 'Victor', 'Wendy', 'Xavier',
    'Yara', 'Zach'
]

# Get the total number of items in list.
num_items = len(names)
```

```python {13-14}
import random

names = [
    'Alice', 'Bob', 'Charlie', 'David', 'Eric', 'Fred', 'George', 'Hannah',
    'Ian', 'Jack', 'Karen', 'Liam', 'Mona', 'Nathan', 'Olivia', 'Paul',
    'Quincy', 'Rachel', 'Sam', 'Tina', 'Uma', 'Victor', 'Wendy', 'Xavier',
    'Yara', 'Zach'
]

# Get the total number of items in list.
num_items = len(names)

# Generate random numbers between 0 and the last index.
random_choice = random.randint(0, num_items - 1)
```

```python {16-17}
import random

names = [
    'Alice', 'Bob', 'Charlie', 'David', 'Eric', 'Fred', 'George', 'Hannah',
    'Ian', 'Jack', 'Karen', 'Liam', 'Mona', 'Nathan', 'Olivia', 'Paul',
    'Quincy', 'Rachel', 'Sam', 'Tina', 'Uma', 'Victor', 'Wendy', 'Xavier',
    'Yara', 'Zach'
]

# Get the total number of items in list.
num_items = len(names)

# Generate random numbers between 0 and the last index.
random_choice = random.randint(0, num_items - 1)

# Choose and print a random name.
print(f"{names[random_choice]} is paying the bill! 🎉")
```

```python {*}
import random

names = [
    'Alice', 'Bob', 'Charlie', 'David', 'Eric', 'Fred', 'George', 'Hannah',
    'Ian', 'Jack', 'Karen', 'Liam', 'Mona', 'Nathan', 'Olivia', 'Paul',
    'Quincy', 'Rachel', 'Sam', 'Tina', 'Uma', 'Victor', 'Wendy', 'Xavier',
    'Yara', 'Zach'
]

# Get the total number of items in list.
num_items = len(names)

# Generate random numbers between 0 and the last index.
random_choice = random.randint(0, num_items - 1)

# Choose and print a random name.
print(f"{names[random_choice]} is paying the bill! 🎉")
```
````


---
layout: quote
---

# How the random name is picked

To keep it short, say there are only 5 names:

````md magic-move {lines:true}
```python {*|3|5}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = len(names)
random_choice = random.randint(0, num_items - 1)
print(f"{names[random_choice]} is paying the bill! 🎉")
```

```python {5|6}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = 5
random_choice = random.randint(0, num_items - 1)
print(f"{names[random_choice]} is paying the bill! 🎉")
```

```python {6}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = 5
random_choice = random.randint(0, 5 - 1)
print(f"{names[random_choice]} is paying the bill! 🎉")
```

```python {6}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = 5
random_choice = random.randint(0, 4)
print(f"{names[random_choice]} is paying the bill! 🎉")
```

```python {6}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = 5
random_choice = 2
print(f"{names[random_choice]} is paying the bill! 🎉")
```

```python {7}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = 5
random_choice = 2
print(f"{names[2]} is paying the bill! 🎉")
```

```python {7}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = 5
random_choice = 2
print(f"Charlie is paying the bill! 🎉")
```

```python {7}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = 5
random_choice = 2
print(f"Charlie is paying the bill! 🎉")   # Charlie is paying the bill! 🎉
```

```python {*}
import random

names = ['Alice', 'Bob', 'Charlie', 'David', 'Eric']

num_items = len(names)
random_choice = random.randint(0, num_items - 1)
print(f"{names[random_choice]} is paying the bill! 🎉")
```

````


---
layout: quote
---

# Why the - 1?

<v-click>

A list with 5 items has the indexes `0, 1, 2, 3, 4`. The last index is always **length - 1**.

</v-click>

<v-click>

`random.randint(0, 5)` could give `5`, and `names[5]` would be an **IndexError**. We'll meet that error soon.

</v-click>

<v-click>

[TRY IT] Run it a few times. Who keeps getting picked?

</v-click>

<v-click>

[MODIFY] Add your own name and your friends' names to the list.

</v-click>
