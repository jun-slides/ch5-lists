---
layout: quote
---

# Quick Reference: Random module

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Import module</td><td><code>import random</code></td></tr>
    <tr v-click><td>Random integer</td><td><code>random.randint(1, 10)</code></td></tr>
    <tr v-click><td>Random choice</td><td><code>random.choice(items)</code></td></tr>
  </tbody>
</table>


---
layout: quote
zoom: 0.9
---

# Quick Reference: Working with lists (1/2)

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Create list</td><td><code>fruits = ["Apple", "Pear"]</code></td></tr>
    <tr v-click><td>Access item</td><td><code>fruits[0]</code> → <code>"Apple"</code></td></tr>
    <tr v-click><td>Last item</td><td><code>fruits[-1]</code></td></tr>
    <tr v-click><td>Change item</td><td><code>fruits[0] = "Cherry"</code></td></tr>
    <tr v-click><td>List length</td><td><code>len(fruits)</code></td></tr>
    <tr v-click><td>Check if in list</td><td><code>"a" in items</code></td></tr>
    <tr v-click><td>Nested list</td><td><code>[[1, 2], [3, 4]]</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: Working with lists (2/2)

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Add item</td><td><code>fruits.append("Grape")</code></td></tr>
    <tr v-click><td>Add several items</td><td><code>fruits.extend(["Fig", "Kiwi"])</code></td></tr>
    <tr v-click><td>Remove item by index</td><td><code>fruits.pop(index)</code></td></tr>
    <tr v-click><td>Remove last</td><td><code>fruits.pop()</code></td></tr>
    <tr v-click><td>Remove item by value</td><td><code>fruits.remove("Apple")</code></td></tr>
  </tbody>
</table>


---
layout: quote
zoom: 0.9
---

# Quick Reference: Slicing

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Slice range</td><td><code>fruits[1:3]</code></td></tr>
    <tr v-click><td>From start</td><td><code>fruits[:3]</code></td></tr>
    <tr v-click><td>To end</td><td><code>fruits[2:]</code></td></tr>
    <tr v-click><td>Full copy</td><td><code>fruits[:]</code></td></tr>
    <tr v-click><td>With step</td><td><code>numbers[::2]</code> (every 2nd)</td></tr>
    <tr v-click><td>Reverse</td><td><code>fruits[::-1]</code></td></tr>
    <tr v-click><td>String slice</td><td><code>"Hello"[:3]</code> → <code>"Hel"</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Quick Reference: Useful list methods

<table>
  <thead>
    <tr><th>Concept</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Sort ascending</td><td><code>items.sort()</code></td></tr>
    <tr v-click><td>Sort descending</td><td><code>items.sort(reverse=True)</code></td></tr>
    <tr v-click><td>Reverse in place</td><td><code>items.reverse()</code></td></tr>
    <tr v-click><td>Find position of value</td><td><code>items.index("apple")</code></td></tr>
    <tr v-click><td>Count occurrences</td><td><code>items.count("yes")</code></td></tr>
    <tr v-click><td>Copy a list</td><td><code>items.copy()</code> or <code>items[:]</code></td></tr>
  </tbody>
</table>
