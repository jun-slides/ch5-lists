---
layout: quote
---

# Exercise: Treasure Map


Mark a spot on a 3x3 grid using letter-number coordinates.


<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/e3bd238cbf95?outputOnly=true&runOption=run&start=result"
    class="w-full h-100 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Exercise: Treasure Map (Simpler Version)
Simpler print and no error handling


<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/0ae6d75a4cbb?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions


<v-click>

In the starting code you will find a variable called `map`. It contains a **nested list**. 

```python
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

```


</v-click>

<v-click>

When `map` is printed, this is what it looks like:


```text
['O', 'O', 'O']
['O', 'O', 'O']
['O', 'O', 'O']
```

</v-click>


---
layout: quote
---

# From a nested list to coordinates

Now it looks a bit more like the coordinates of a real map. Your job is to mark a square using a **letter-number** system.

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

<table>
  <thead>
    <tr><th></th><th>A</th><th>B</th><th>C</th></tr>
  </thead>
  <tbody>
    <tr><td><b>1</b></td><td>O</td><td>O</td><td>O</td></tr>
    <tr><td><b>2</b></td><td>O</td><td>O</td><td>O</td></tr>
    <tr><td><b>3</b></td><td>O</td><td>O</td><td>O</td></tr>
  </tbody>
</table>

</div>
</div>


---
layout: quote
---

# Example 1

Input:

```text
B3
```

Output:

```text
['O', 'O', 'O']
['O', 'O', 'O']
['O', 'X', 'O']
```


---
layout: quote
---

# Example 2

Input:

```text
B1
```

Output:

```text
['O', 'X', 'O']
['O', 'O', 'O']
['O', 'O', 'O']
```


---
layout: quote
zoom: 1.2
---

# Starting code

```python {1-5|7-8|11-12|13-14|15|16|*} {lines:true}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

# Where do you want to put the X?
position = input("Choose a location: ") 

# Your code below
# 1. Get the letter from position (first character)
# 2. Get the number from position (second character)
# 3. Convert the letter to a column index (A=0, B=1, C=2)
# 4. Convert the number to a row index (1=0, 2=1, 3=2)
# 5. Place "X" at the correct position in the map
# 6. Print the map
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]
```

```python {7-8}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

position = input("Choose a location: ")
```

```python {9}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

position = input("Choose a location: ")

letter = position[0].upper()
```

```python {11-16}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

position = input("Choose a location: ")

letter = position[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2
```

```python {18}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

position = input("Choose a location: ")

letter = position[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1])
```

```python {18}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

position = input("Choose a location: ")

letter = position[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
```


```python {19}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

position = input("Choose a location: ")

letter = position[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {21-24|*}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

position = input("Choose a location: ")

letter = position[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"

print()
print(map[0])
print(map[1])
print(map[2])
```

````


---
layout: quote
---

# How the spot is found

Say the player types `B3`:

````md magic-move {lines:true}
```python {*|1}
position = input("Choose a location: ")

letter = position[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {1|3}
position = 'B3'

letter = position[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {3}
position = 'B3'

letter = 'B3'[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {3}
position = 'B3'

letter = 'B'.upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {3|5}
position = 'B3'

letter = 'B'

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {5}
position = 'B3'

letter = 'B'

if 'B' == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {5|7}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif letter == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {7}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif 'B' == 'B':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {7|8}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif True:
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {8|12}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif True:
    letter_index = 1       # letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {12}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif True:
    letter_index = 1       # letter_index = 1
else:
    letter_index = 2

number_index = int('B3'[1]) - 1
map[number_index][letter_index] = "X"
```

```python {12}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif True:
    letter_index = 1       # letter_index = 1
else:
    letter_index = 2

number_index = int('3') - 1
map[number_index][letter_index] = "X"
```

```python {12}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif True:
    letter_index = 1       # letter_index = 1
else:
    letter_index = 2

number_index = 3 - 1
map[number_index][letter_index] = "X"
```

```python {12|13}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif True:
    letter_index = 1       # letter_index = 1
else:
    letter_index = 2

number_index = 2
map[number_index][letter_index] = "X"
```

```python {13}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif True:
    letter_index = 1       # letter_index = 1
else:
    letter_index = 2

number_index = 2
map[2][1] = "X"
```

```python {13}
position = 'B3'

letter = 'B'

if False:
    letter_index = 0
elif True:
    letter_index = 1       # letter_index = 1
else:
    letter_index = 2

number_index = 2
map[2][1] = "X"   # row 3, column B
```

```python {*}
position = input("Choose a location: ")

letter = position[0].upper()

if letter == 'A':
    letter_index = 0
elif letter == 'B':
    letter_index = 1       # letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

````

<v-click>

Letters become **column** indexes, numbers become **row** indexes. That's why the row comes first: `map[row][column]`.

</v-click>