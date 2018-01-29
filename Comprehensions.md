Comprehensions are concise, syntactic constructs that allow sequences to be built from other sequences. Python 2.0 introduced list comprehensions and Python 3.0 comes with a dictionary and set comprehensions.

<div>

## Table of contents

<ul id="">
<li><a href="#lists-comprehensions" id="">List Comprehensions</a></li>
<li><a href="#dictionary-comprehensions" id="">Dictionary Comprehensions</a></li>
<li><a href="#sets-comprehensions" id="">Sets Comprehensions</a></li>
</ul>
</div>

## List Comprehensions

List Comprehensions provides a concise way of creating a list. It creates a new list by applying an expression to each element in the iterable.


    [ <expression> for <element> in <iterable> ]

There is also  an optional ‘if’ condition: 


    [ <expression> for <element> in <iterable> if <condition> ]

Each **element** is plugged into **expression** if the **condition** evaluates to true.

## Dictionary Comprehensions

