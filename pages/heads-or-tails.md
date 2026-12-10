---
layout: quote
zoom: 1.1
---

# Exercise: Heads or Tails

A virtual coin toss that randomly displays "Heads" or "Tails".

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/9dd6cebf8896?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 1.3
---

# Instructions

<v-click>

You are going to write a virtual coin toss program. It will randomly tell the user "Heads" or "Tails".

</v-click>

<v-click>

There are many ways of doing this. But to practice what we learnt, you should generate a random number, either `0` or `1`. Then use that number to print out "Heads" or "Tails".

</v-click>

<v-click>

e.g. `1` means Heads, `0` means Tails

</v-click>


---
layout: quote
zoom: 1.3
---

# Starting code

```python
import random

# Generate a random number: 0 or 1

# If the number is 1, print "Heads"
# Otherwise, print "Tails"
```


---
layout: quote
zoom: 1.3
---

# Solution

```python 
import random

random_side = random.randint(0, 1)
if random_side == 1:
    print("🙂 Heads")
else:
    print("🦎 Tails")
```


---
layout: quote
zoom: 1.3
---

# Example: heads

Say the random number is `1`:

````md magic-move {lines:true}
```python {*|3}
import random

random_side = random.randint(0, 1)
if random_side == 1:
    print("🙂 Heads")
else:
    print("🦎 Tails")
```

```python {3|4}
import random

random_side = 1
if random_side == 1:
    print("🙂 Heads")
else:
    print("🦎 Tails")
```

```python {4}
import random

random_side = 1
if 1 == 1:
    print("🙂 Heads")
else:
    print("🦎 Tails")
```

```python {4}
import random

random_side = 1
if True:
    print("🙂 Heads")
else:
    print("🦎 Tails")
```

```python {5}
import random

random_side = 1
if True:
    print("🙂 Heads")   # 🙂 Heads
else:
    print("🦎 Tails")
```

```python {*}
import random

random_side = random.randint(0, 1)
if random_side == 1:
    print("🙂 Heads")
else:
    print("🦎 Tails")
```

````
