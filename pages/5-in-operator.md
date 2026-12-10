---
layout: quote
zoom: 1.2
---

# Check if an item exists

It is very common to check whether an item is present in a list. 

<v-clicks> 

- For example an ecommerce store needs to check if an item is in inventory before allowing to place an order
- Imagine Facebook recommending people to add as friends. Before recommending someone, it needs to make sure that person isn't **already** in your friends list.

</v-clicks> 


<v-click>

That's the job of the `in` operator.

</v-click>


---
layout: quote
zoom: 1.1
---

# The in operator

````md magic-move {lines:true}
```python {*|3}
fruits = ["apple", "banana", "orange"]

if "banana" in fruits:
    print("Yes, we have bananas!")
```

```python {3}
fruits = ["apple", "banana", "orange"]

if True:
    print("Yes, we have bananas!")
```

```python {4}
fruits = ["apple", "banana", "orange"]

if True:
    print("Yes, we have bananas!")    # Output: Yes, we have bananas!
```

```python {*}
fruits = ["apple", "banana", "orange"]

if "banana" in fruits:
    print("Yes, we have bananas!")    # Output: Yes, we have bananas!
```

````


---
layout: quote
zoom: 1.1
---

# not in

````md magic-move {lines:true}
```python {*|3}
friends = ['Alice', 'Bob', 'Charlie']

if "Eric" not in friends:
    print("Do you want to be Eric's friend?")
```

```python {3}
friends = ['Alice', 'Bob', 'Charlie']

if True:
    print("Do you want to be Eric's friend?")
```

```python {4}
friends = ['Alice', 'Bob', 'Charlie']

if True:
    print("Do you want to be Eric's friend?")    # Output: Do you want to be Eric's friend?
```

```python {*}
friends = ['Alice', 'Bob', 'Charlie']

if "Eric" not in friends:
    print("Do you want to be Eric's friend?")    # Output: Do you want to be Eric's friend?
```

````



---
layout: quote
zoom: 1.3
---

# in works in strings too

```python
# checks for a substring
'Alice' in "My friend's name is Alice Smith"  # -> True

# checks for a value in the list
'Muhammad' in ['Muhammad Junaid', 'John Doe', 'Alice Smith']  # -> False
```

<v-click>

With a list, `in` compares **whole items**: `'Muhammad'` is not the same item as `'Muhammad Junaid'`.

</v-click>


---
layout: quote
zoom: 1.1
---

# Same check, easier to type

Essentially we are checking if a character is a digit. The string version is a lot easier to type:

```python
'1' in '0123456789'  # -> True
'1' in ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']  # -> True
```
