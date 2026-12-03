---
layout: quote
---

# Exercise: Treasure Map

Mark a spot on a 3x3 grid using letter-number coordinates.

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

This is a difficult challenge. 💪

</v-click>

<v-click>

You are going to write a program that will mark a spot on a map with an `X`.

</v-click>

<v-click>

In the starting code you will find a variable called `map`. It contains a **nested list**. When `map` is printed, this is what it looks like:

</v-click>

<v-click>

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
Hiding your treasure! X marks the spot.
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
Hiding your treasure! X marks the spot.
['O', 'X', 'O']
['O', 'O', 'O']
['O', 'O', 'O']
```


---
layout: quote
zoom: 0.9
---

# Starting code

```python
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input() # Where do you want to put the treasure?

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
zoom: 0.85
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

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")
```

```python {10-11}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")

# Your code below
letter = position[0].lower()
```

```python {13-18}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")

# Your code below
letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2
```

```python {20-21}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")

# Your code below
letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {23-26}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")

# Your code below
letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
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

```python {*}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")

# Your code below
letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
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
zoom: 0.85
---

# How the spot is found

Say the player types `B3`:

````md magic-move {lines:true}
```python {*|1}
position = input("Choose a location: ")

letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {1}
position = 'B3'

letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {3}
position = 'B3'

letter = 'B3'[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {3}
position = 'B3'

letter = 'B'.lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {3}
position = 'B3'

letter = 'b'

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {5}
position = 'B3'

letter = 'b'

if 'b' == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {5}
position = 'B3'

letter = 'b'

if False:
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {7}
position = 'B3'

letter = 'b'

if False:
    letter_index = 0
elif 'b' == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {7}
position = 'B3'

letter = 'b'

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

letter = 'b'

if False:
    letter_index = 0
elif True:
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

```python {12}
position = 'B3'

letter = 'b'

if False:
    letter_index = 0
elif True:
    letter_index = 1
else:
    letter_index = 2

number_index = int('B3'[1]) - 1
map[number_index][letter_index] = "X"
```

```python {12}
position = 'B3'

letter = 'b'

if False:
    letter_index = 0
elif True:
    letter_index = 1
else:
    letter_index = 2

number_index = int('3') - 1
map[number_index][letter_index] = "X"
```

```python {12}
position = 'B3'

letter = 'b'

if False:
    letter_index = 0
elif True:
    letter_index = 1
else:
    letter_index = 2

number_index = 3 - 1
map[number_index][letter_index] = "X"
```

```python {12|13}
position = 'B3'

letter = 'b'

if False:
    letter_index = 0
elif True:
    letter_index = 1
else:
    letter_index = 2

number_index = 2
map[number_index][letter_index] = "X"
```

```python {13}
position = 'B3'

letter = 'b'

if False:
    letter_index = 0
elif True:
    letter_index = 1
else:
    letter_index = 2

number_index = 2
map[2][1] = "X"
```

```python {13}
position = 'B3'

letter = 'b'

if False:
    letter_index = 0
elif True:
    letter_index = 1
else:
    letter_index = 2

number_index = 2
map[2][1] = "X"   # row 3, column B
```

```python {*}
position = input("Choose a location: ")

letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"
```

````

<v-click>

Letters become **column** indexes, numbers become **row** indexes. That's why the row comes first: `map[row][column]`.

</v-click>


---
layout: quote
---

# Improved version

Same program, but now it prints the map as a proper grid.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/e3bd238cbf95?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.7
---

# Improved solution

````md magic-move {lines:true}
```python {*|24-26}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")

# Your code below
letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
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

```python {24-31}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")

# Your code below
letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"

print()
print("  | A | B | C |")
print("---------------")
for i in range(len(map)):
    row = map[i]
    print(f"{i+1} | ", end='')
    for item in row:
        print(f"{item} | ", end='')
    print()
```

```python {*}
map = [
    ["O", "O", "O"],
    ["O", "O", "O"],
    ["O", "O", "O"]
]

print("Hiding your treasure! X marks the spot.")
position = input("Choose a location: ")

# Your code below
letter = position[0].lower()

if letter == 'a':
    letter_index = 0
elif letter == 'b':
    letter_index = 1
else:
    letter_index = 2

number_index = int(position[1]) - 1
map[number_index][letter_index] = "X"

print()
print("  | A | B | C |")
print("---------------")
for i in range(len(map)):
    row = map[i]
    print(f"{i+1} | ", end='')
    for item in row:
        print(f"{item} | ", end='')
    print()
```

````
