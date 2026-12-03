---
layout: quote
---

# Exercise: Password Generator

Generates a random 8-character password using letters, numbers, and symbols.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/5ddaa6c738a9?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

```mermaid {scale: 0.75}
flowchart LR
    A["Create lists of<br>letters, numbers, symbols"] --> B["Pick 4 random<br>letters"]
    B --> C["Pick 2 random<br>numbers"]
    C --> D["Pick 2 random<br>symbols"]
    D --> E["Combine into<br>password string"]
    E --> F["Display the<br>password"]
```


---
layout: quote
---

# Instructions

<v-clicks>

1. Create three lists: letters (a-z, A-Z), numbers (0-9), and symbols (!, @, #, etc.)
2. Randomly pick 4 letters from the letters list
3. Randomly pick 2 numbers from the numbers list
4. Randomly pick 2 symbols from the symbols list
5. Combine all characters into one password string
6. Display the generated password

</v-clicks>

<v-click>

**Example output:** `kRmT72!@` (will be different each time!)

</v-click>


---
layout: quote
---

# A new tool: random.choice()

`random.choice()` gets a random item from a list:

````md magic-move {lines:true}
```python {*|4}
import random

colors = ["red", "green", "blue"]
print(random.choice(colors))
```

```python {4}
import random

colors = ["red", "green", "blue"]
print("green")
```

```python {4}
import random

colors = ["red", "green", "blue"]
print("green")   # green
```

```python {*}
import random

colors = ["red", "green", "blue"]
print(random.choice(colors))
```

````

<v-click>

Run it again and you might get `red` or `blue`.

</v-click>


---
layout: quote
zoom: 0.9
---

# Starting code

```python
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']

# Start with an empty password string
password = ""

# you can use random.choice() function to get a random item from a list.
# Pick 4 random letters and add them to password

# Pick 2 random numbers and add them to password

# Pick 2 random symbols and add them to password

# Print the password
```


---
layout: quote
zoom: 0.9
---

# Solution 1

```python {*|14-15|17-18|20-21|23-26}
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']

# Pick 4 random letters
password_letters = random.choice(letters) + random.choice(letters) + random.choice(letters) + random.choice(letters)

# Pick 2 random numbers
password_numbers = random.choice(numbers) + random.choice(numbers)

# Pick 2 random symbols
password_symbols = random.choice(symbols) + random.choice(symbols)

# concatenate letters, numbers and symbols.
password = password_letters + password_numbers + password_symbols

print(f"\nYour password: {password}")
```


---
layout: quote
zoom: 0.8
---

# Solution 2

````md magic-move {lines:true}
```python {*}
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']
```

```python {14}
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']

password = ""
```

```python {16-20}
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']

password = ""

# Pick 4 random letters
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)
```

```python {22-24}
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']

password = ""

# Pick 4 random letters
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)

# Pick 2 random numbers
password += random.choice(numbers)
password += random.choice(numbers)
```

```python {26-28}
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']

password = ""

# Pick 4 random letters
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)

# Pick 2 random numbers
password += random.choice(numbers)
password += random.choice(numbers)

# Pick 2 random symbols
password += random.choice(symbols)
password += random.choice(symbols)
```

```python {30}
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']

password = ""

# Pick 4 random letters
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)

# Pick 2 random numbers
password += random.choice(numbers)
password += random.choice(numbers)

# Pick 2 random symbols
password += random.choice(symbols)
password += random.choice(symbols)

print(f"\nYour password: {password}")
```

```python {*}
import random

print("=== Password Generator ===")

letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]
numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
symbols = ['!', '@', '#', '$', '%', '&', '*', '+']

password = ""

# Pick 4 random letters
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)
password += random.choice(letters)

# Pick 2 random numbers
password += random.choice(numbers)
password += random.choice(numbers)

# Pick 2 random symbols
password += random.choice(symbols)
password += random.choice(symbols)

print(f"\nYour password: {password}")
```
````


---
layout: quote
---

# Your turn

[TRY IT] Generate a few passwords!

[MODIFY] Can you make it pick 6 letters instead of 4? What about adding more symbol options?
