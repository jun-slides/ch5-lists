---
layout: quote
---

# The random module


---
layout: quote
---

# Why computers need help with randomness

<v-click>

Randomness is essential for unpredictable programs, especially **games**!

</v-click>

<v-click>

Computers are **deterministic**: they follow the same steps and always produce the same output.

</v-click>

<v-click>

To introduce randomness, Python uses a special **module** called `random`.

</v-click>


---
layout: quote
---

# Importing the random module

```python
import random
```

<v-click>

A **module** is a separate Python file containing code you can use.

</v-click>


---
layout: quote
---

# Generating random integers

Use `random.randint(a, b)` to generate a random whole number between `a` and `b` (**inclusive**):


<v-click>

```python
import random

random_integer = random.randint(1, 10)
print(random_integer)  # Could be any number 1-10
```

</v-click>

<v-click>

Inclusive means both `a` and `b` can be picked.

</v-click>


---
layout: quote
---

# Example: randint

Say Python happens to pick `7`:

````md magic-move {lines:true}
```python {*|1|3}
import random

random_integer = random.randint(1, 10)
print(random_integer)
```

```python {3}
import random

random_integer = 7
print(random_integer)
```

```python {4}
import random

random_integer = 7
print(7)
```

```python {4}
import random

random_integer = 7
print(7)   # 7
```

```python {*}
import random

random_integer = random.randint(1, 10)
print(random_integer)
```

````

<v-click>

Run it again and the `7` could be anything from 1 to 10.

</v-click>
