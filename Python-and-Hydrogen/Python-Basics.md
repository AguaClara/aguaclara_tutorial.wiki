***NOTE: This is not a comprehensive guide to Python!*** We've only put the basics that would be useful in the context of an AguaClara research report. To continue learning Python, review [these external resources](https://github.com/AguaClara/aguaclara_tutorial/wiki/Python-and-Hydrogen#external-resources).

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Writing Python](#writing-python)
  - [How this tutorial works](#how-this-tutorial-works)
- [Basic Operations](#basic-operations)
  - [Printing](#printing)
  - [Comments](#comments)
  - [Math](#math)
  - [Logic](#logic)
- [Data Structures](#data-structures)
  - [Variables](#variables)
  - [Lists](#lists)
  - [Dictionaries](#dictionaries)
- [Conditional Statements and Loops](#conditional-statements-and-loops)
  - [`if elif else`](#if-elif-else)
  - [`for`](#for)
  - [`while`](#while)
  - [Nesting](#nesting)
- [Functions](#functions)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Writing Python

Like with Markdown, we'll be using **Atom** to edit Python files:

1. Open **Atom** and open the `aguaclara_tutorial/` repository folder that you cloned (or any other project folder you have).
2. Click on one of the `*.py` files in the left Project pane to open it.

All Python files must be **files with the `.py` file extension**.

## How this tutorial works

Some code examples will look like this:

```python
>>> print('Hydrate or diedrate')
Hydrate or diedrate
```

The triple greater-than symbols `>>>` indicate that that line of Python code is being run in the **interactive Python interpreter** in the command line. The next line is what that line of Python code would output.

The **interactive Python interpreter** will be explained later on.

# Basic Operations

## Printing

```python
>>> print('You can keep strings in single quotes,')
You can keep strings in single quotes,
>>> print("or double quotes!")
or double quotes!
```

## Comments

```python
print('This code will run,') # but this will not.

"""
Here's a
block comment!
"""
```

## Math

```python
>>> 5 + 2
7
>>> 5 - 2
3
>>> 5 * 2
10
>>> 5 / 2 # Dividing integers will round floats (decimals) down.
2
>>> 5.0 / 2.0 # Dividing floats will return floats.
2.5
>>> 5 ** 2 # Exponentiation
25
>>> 5 % 2 # Modulo
1
>>> (5 + 2) * 5 + 2 # PEMDAS
37
```

## Logic

```python
>>> True and False # Note that all of these are case-sensitive.
False
>>> False or True
True
# Visit here for more on and/or: https://bit.ly/2vA64pM

>>> 5 == 5
True
>>> 5 == 2
False

>>> 5 != 5
False
>>> 5 != 2
True

>>> 5 > 2
True
>>> 5 < 2
False
>>> 5 <= 5
True
>>> 5 >= 5
True
```

# Data Structures

## Variables

```python
variables = 'can store strings'
or_integers = 5
or_floats = 2.0
or_booleans = True
```

## Lists

```python
>>> a_list = ['can store anything!', 5, 2.0, True]

>>> a_list
['can store anything!', 5, 2.0, True]
>>> a_list[0]
can store anything!
>>> a_list[3]
True

>>> a_list.append('add an entry to the end')
>>> a_list
['can store anything!', 5, 2.0, True, 'add an entry to the end']

>>> a_list.pop() # remove an entry from the end
>>> a_list
['can store anything!', 5, 2.0, True]

>>> a_list[0] = 'change an entry'
>>> a_list
['change an entry', 5, 2.0, True]
```

## Dictionaries

```python
>>> a_dict = {'key': 'value', 'integer': 5, 'float': 2.0, 'boolean': True} # Think of a real-life dictionary, word: definition.

>>> a_dict
{'key': 'value', 'integer': 5, 'float': 2.0, 'boolean': True}
>>> a_dict['key']
value
>>> a_dict['integer']
5

>>> a_dict['key'] = 'change an entry'
>>> a_dict
{'key': 'change an entry', 'integer': 5, 'float': 2.0, 'boolean': True}
```

# Conditional Statements and Loops

## `if elif else`

```python
>>> x = 10
>>> if(x > 10):
...     print('x is greater than 10.')
... elif(x < 10):
...     print('x is less than 10.')
... else:
...     print('x is exactly 10.')
... # elif and else are optional.
x is exactly 10.

# What if x was something different?

>>> x = 8
>>> # Pretend the if-elif-else statement is here
x is less than 10.

>>> x = 12
>>> # Pretend the if-elif-else statement is here
x is greater than 10.
```

## `for`
Like `if` statements, `for` loops must end with a colon `:` at the end of your header. You must also include an `in` when writing your header. When ending a for loop, you don't need an `end` statement like in MATLAB. However, any code written after the `for` and indented to the right of the `for` will be interpreted as Python to be executed within the loop. To start new code out side the loop, you must write your code such that it is no longer indented pas the `for`. A good `for` loop looks as such:

```python
for i in range(10):
  print('i is now: ', i)

for j in range(10):
  print('j is now: ', j)
  print('Iteration has ended') # This is bad because "Iteration has ended" will be printed 10 times
```

## `while`
`while` loops in Python work exactly like in MATLAB, but with similar syntax as a Python `for` loop. A colon `:` is needed after your conditional, and indentation is important to separate code that's executed within the loop and code that's executed outside the loop. Below is what a `while` loop looks like.

```python
x = 0
while x != 10:
  print('x is ', x)
  x = x + 1
```

## Nesting

# Functions
During the semester, you may find yourself performing a repetitive calculation for which we don't have a function written in one of the `aide_design` modules. The most efficient way to perform the repetitive calculations is to write a function for it.

These are the important steps to take when writing a function:
* A function block always starts with `def` followed by the name of your function and parentheses.
* In your parentheses go your input parameters or arguments.
* After the parentheses, you must end with a colon `:`.
* When you start adding to the body of your below your function header, there should be an indentation, which Atom will do for you.
* A fruitful function, one in which we obtain a useable result, ends with a `return` statement.
  - An empty `return` statement is the same thing as getting nothing back from your function that you can use later.
* A good function always describes what it does in good detail.
  - Your function should always start with a docstring, or `"""` followed by a description of what the function does, and end with `"""`.
  - Comments using `#` should be used liberally to describe what a line does, and why it's being used.

Say for example I want to write a function to determine the number of moles of an ideal gas given a pressure, volume, and temperature. I can do this in two ways as shown below.

```python
def nmoles(P, V, T):
  """This function takes in values of pressure, temperature, and volume to determine the number of moles of an ideal gas."""
  P = P * u.atm # Applies units to pressure
  V = V * u.liter # Applies units to volume
  T = T * u.kelvin # Applies units to temperature
  n = (P * V / (u.R * T)).to_base_units() # Calculates the number of moles
  return n

def nmoles_alt(P, V, T):
  """This function also takes in values of pressure, temperature, and volume to determine the number of moles of an ideal gas."""
  P = P * u.atm # Applies units to pressure
  V = V * u.liter # Applies units to volume
  T = T * u.kelvin # Applies units to temperature
  return ((P * V / (u.R * T)).to_base_units())
```

You might look at the two functions and wonder why you would choose one over the other. They both perform the same calculation and return the same result, so what's the big difference? Mostly it goes down to the complexity of your function. If you have a very long function with lots of calculations, you might opt for the top form as it greatly reduces the clutter in the `return` statement. If you're writing a relatively simple function with one or few calculations, you might be better off with the bottom form as it's slightly more concise. In the end, it's really up to your team's preference as long as you remain consistent.