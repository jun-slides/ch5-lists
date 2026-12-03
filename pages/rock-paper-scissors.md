---
layout: quote
---

# Project: Rock Paper Scissors

Play Rock Paper Scissors against the computer!

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/5af2874f46d6?outputOnly=true&runOption=run&start=result"
    class="w-full h-95 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>



---
layout: quote
---

# Game rules

<v-clicks>

- Rock beats Scissors
- Scissors beats Paper
- Paper beats Rock
- Same choice = Draw

</v-clicks>


---
layout: quote
---

# Instructions

<v-clicks>

1. Get user input (0 = Rock, 1 = Paper, 2 = Scissors)
2. Generate the computer's random choice
3. Display both choices with ASCII art
4. Determine and display the winner

</v-clicks>




---
layout: quote
zoom: 0.8
---

# Starting code: the ASCII art

```python
rock = '''
    _______
---'   ____)
      (_____)
      (_____)
      (____)
---.__(___)
'''

paper = '''
    _______
---'   ____)____
          ______)
          _______)
         _______)
---.________)
'''

scissors = '''
    _______
---'   ____)____
          ______)
       __________)
      (____)
---.__(___)
'''
```


---
layout: quote
zoom: 0.85
---

# Starting code: your turn

```python
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

# Step 1: Get user choice (and validate it!)

# Step 2: Show user's choice image

# Step 3: Generate computer choice (0, 1, or 2)

# Step 4: Show computer's choice image

# Step 5: Determine winner using if/elif/else
```


---
layout: quote
zoom: 0.7
---

# Solution

````md magic-move {lines:true}
```python {*}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]
```

```python {7-10}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")

# user types an input
player = int(input("Type 0 for Rock, 1 for Paper, or 2 for Scissors: "))
```

```python {12-13}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")

# user types an input
player = int(input("Type 0 for Rock, 1 for Paper, or 2 for Scissors: "))

# computer makes a choice
computer = random.randint(0, 2)
```

```python {15-17}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")

# user types an input
player = int(input("Type 0 for Rock, 1 for Paper, or 2 for Scissors: "))

# computer makes a choice
computer = random.randint(0, 2)

# display user choice
print("You chose: ")
print(game_images[player])
```

```python {19-21}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")

# user types an input
player = int(input("Type 0 for Rock, 1 for Paper, or 2 for Scissors: "))

# computer makes a choice
computer = random.randint(0, 2)

# display user choice
print("You chose: ")
print(game_images[player])

# display computer choice
print("Computer chose: ")
print(game_images[computer])
```

```python {23-33}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")

# user types an input
player = int(input("Type 0 for Rock, 1 for Paper, or 2 for Scissors: "))

# computer makes a choice
computer = random.randint(0, 2)

# display user choice
print("You chose: ")
print(game_images[player])

# display computer choice
print("Computer chose: ")
print(game_images[computer])

# determine the outcome: draw/winning/losing
if player == computer:
    print("Draw")
elif player == 0 and computer == 2:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

```python {*}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")

# user types an input
player = int(input("Type 0 for Rock, 1 for Paper, or 2 for Scissors: "))

# computer makes a choice
computer = random.randint(0, 2)

# display user choice
print("You chose: ")
print(game_images[player])

# display computer choice
print("Computer chose: ")
print(game_images[computer])

# determine the outcome: draw/winning/losing
if player == computer:
    print("Draw")
elif player == 0 and computer == 2:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```
````


---
layout: quote
zoom: 0.85
---

# Example: you win

Say you pick Rock (`0`) and the computer picks Scissors (`2`):

````md magic-move {lines:true}
```python {*|4}
player = 0
computer = 2

if player == computer:
    print("Draw")
elif player == 0 and computer == 2:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

```python {4}
player = 0
computer = 2

if 0 == 2:
    print("Draw")
elif player == 0 and computer == 2:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

```python {4}
player = 0
computer = 2

if False:
    print("Draw")
elif player == 0 and computer == 2:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

```python {6}
player = 0
computer = 2

if False:
    print("Draw")
elif 0 == 0 and 2 == 2:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

```python {6}
player = 0
computer = 2

if False:
    print("Draw")
elif True and True:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

```python {6}
player = 0
computer = 2

if False:
    print("Draw")
elif True:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

```python {7}
player = 0
computer = 2

if False:
    print("Draw")
elif True:
    print("You win")   # You win
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

```python {*}
player = 0
computer = 2

if player == computer:
    print("Draw")
elif player == 0 and computer == 2:
    print("You win")
elif player == 1 and computer == 0:
    print("You win")
elif player == 2 and computer == 1:
    print("You win")
else:
    print("You lose")
```

````


---
layout: quote
---

# Rigged example

In this version, the user **always loses**.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/806b76ae5aca?outputOnly=true&runOption=run&start=result"
    class="w-full h-95 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.75
---

# Rigged solution

````md magic-move {lines:true}
```python {*}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]
```

```python {7-8}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")
user_choice = int(input("Type 0 for Rock, 1 for Paper or 2 for Scissors.\n"))
```

```python {10-15}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")
user_choice = int(input("Type 0 for Rock, 1 for Paper or 2 for Scissors.\n"))

# Validate input first!
if user_choice >= 3 or user_choice < 0:
    print("You typed an invalid number. You lose!")
else:
    print("You chose:")
    print(game_images[user_choice])
```

```python {17-22}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")
user_choice = int(input("Type 0 for Rock, 1 for Paper or 2 for Scissors.\n"))

# Validate input first!
if user_choice >= 3 or user_choice < 0:
    print("You typed an invalid number. You lose!")
else:
    print("You chose:")
    print(game_images[user_choice])

    if user_choice == 0:
        computer_choice = 1
    elif user_choice == 1:
        computer_choice = 2
    else:
        computer_choice = 0
```

```python {24-25}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")
user_choice = int(input("Type 0 for Rock, 1 for Paper or 2 for Scissors.\n"))

# Validate input first!
if user_choice >= 3 or user_choice < 0:
    print("You typed an invalid number. You lose!")
else:
    print("You chose:")
    print(game_images[user_choice])

    if user_choice == 0:
        computer_choice = 1
    elif user_choice == 1:
        computer_choice = 2
    else:
        computer_choice = 0

    print("Computer chose:")
    print(game_images[computer_choice])
```

```python {27}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")
user_choice = int(input("Type 0 for Rock, 1 for Paper or 2 for Scissors.\n"))

# Validate input first!
if user_choice >= 3 or user_choice < 0:
    print("You typed an invalid number. You lose!")
else:
    print("You chose:")
    print(game_images[user_choice])

    if user_choice == 0:
        computer_choice = 1
    elif user_choice == 1:
        computer_choice = 2
    else:
        computer_choice = 0

    print("Computer chose:")
    print(game_images[computer_choice])

    print("You lose!")
```

```python {*}
import random

# (rock, paper and scissors ASCII art goes here, see the previous slide)

game_images = [rock, paper, scissors]

print("What do you choose?")
user_choice = int(input("Type 0 for Rock, 1 for Paper or 2 for Scissors.\n"))

# Validate input first!
if user_choice >= 3 or user_choice < 0:
    print("You typed an invalid number. You lose!")
else:
    print("You chose:")
    print(game_images[user_choice])

    if user_choice == 0:
        computer_choice = 1
    elif user_choice == 1:
        computer_choice = 2
    else:
        computer_choice = 0

    print("Computer chose:")
    print(game_images[computer_choice])

    print("You lose!")
```
````


---
layout: quote
---

# How is it rigged?

<v-click>

Whatever the user picks, the computer picks the choice that **beats** it.

</v-click>

<v-click>

Rock (`0`) loses to Paper (`1`), Paper (`1`) loses to Scissors (`2`), and Scissors (`2`) loses to Rock (`0`).

</v-click>

<v-click>

So the final `print("You lose!")` is always correct.

</v-click>
