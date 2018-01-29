Comprehensions are concise, syntactic constructs that allow sequences to be built from other sequences. Python 2.0 introduced list comprehensions and Python 3.0 comes with a dictionary and set comprehensions.

<div>

## Table of contents

<ul id="">
<li><a href="#lists-comprehensions" id="">List Comprehensions</a></li>
<!--<li><a href="#dictionary-comprehensions" id="">Dictionary Comprehensions</a></li>
<li><a href="#sets-comprehensions" id="">Sets Comprehensions</a></li>-->
</ul>
</div>

## List Comprehensions

List Comprehensions provides a concise way of creating a list. It creates a new list by applying an expression to each element in the iterable.


    [ <expression> for <element> in <iterable> ]

There is also  an optional ‘if’ condition: 


    [ <expression> for <element> in <iterable> if <condition> ]

Each **element** is plugged into **expression** if the **condition** evaluates to true.  All the results are returned to the new list.

To create a list of squared integers:

```python

squares = [x * x for x in (1,2,3,4)]
# squares: [1, 4, 9, 16]

```
For loop expression sets element x value in turn from the tuple (1, 2, 3, 4). The result of expression x * x is appended to an internal list which is assigned to variable squares when completed.

Above list comprehension is roughly equivalent to the following for-loop:

```python

squares = []
for x in (1,2, 3, 4):
    squares.append(x * x)
# squares: [1, 4, 9, 16]

```
**if clause**

```python

# Syntax: [ <expression> for <element> in <iterable> if <condition> ]
# Get a list of uppercase characters from string if element is equal character 'h'

str = [s.upper() for s in 'hello' if s == 'h']
# str: ['H']

```

**else clause**

```python

# If/else clause should be used before the for loop.
# Syntax: [ <expression> if <condition> else <statement>  for <element> in <iterable> ]

str = [s if s in 'arial' else '*' for s in 'apple']
# str: ['a', '*', '*', 'l', '*']

```
