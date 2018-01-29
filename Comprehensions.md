Comprehensions are concise, syntactic constructs that allow sequences to be built from other sequences. Python 2.0 introduced list comprehensions and Python 3.0 comes with dictionary and set comprehensions.

Table of contents

- List Comprehensions
- Dictionary Comprehensions
- Sets Comprehensions

## List Comprehensions

List Comprehensions provides an concise way of creating list. It creates a new list by applying expression to each element in the iterable.


    [ <expression> for <element> in <iterable> ]

There is also  an optional ‘if’ condition: 


    [ <expression> for <element> in <iterable> if <condition> ]

Each **element** is plugged into **expression** if the **condition** evaluates to true.

## Dictionary Comprehensions

