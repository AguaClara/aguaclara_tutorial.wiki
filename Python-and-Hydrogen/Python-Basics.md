# Python Guide
## Basic Math Operations
Python follows PEMDAS when performing basic math operations, but when you're working with a lot of math operations, use parentheses liberally as it will ensure the calculation is performed exactly how you want. The list below shows you these basic operations in Python language.

```python
3 + 4 # This is addition
3 - 4 # This is subtraction
3 / 4 # This is division
3 ** 4 # This is raising to a power
```

## Basic Logical Operations
When writing a conditional statement, you'll typically use logical operators to set the conditions for which a statement will be executed. These operators are shown in Python syntax as follows:

```python
x == y # Returns true if x and y are the same, otherwise it returns false
x != y # Returns true if x and y are not the same, otherwise it returns false
x > y # Returns true if x > y, otherwise it returns false
x < y # Returns true if x < y, otherwise it returns false
x >= y # Returns true if x >= y, otherwise it returns false
x <= y # Returns true if x <= y, otherwise it returns false
```

## Conditionals and Loops
Just like MATLAB, Python has `if else` statements, `for` loops, and `while loops`.

### `if else` Statements
When writing an `if else` statement, your condition must always be followed by a colon `:`. This is what a good `if else` statement looks like:

```python
if x == 5:
  print('x is 5')
else:
  print('x is not 5')
```

### `elif`
If you have more than two conditions, you can add `elif` to add actions for your extra conditions.

```python
if x == 5:
  print('x is 5')
elif X == 6:
  print('x is 6')
else:
  print('x is neither 5 nor 6')  
```

### `for` Loops
Like `if` statements, `for` loops must end with a colon `:` at the end of your header. You must also include an `in` when writing your header. When ending a for loop, you don't need an `end` statement like in MATLAB. However, any code written after the `for` and indented to the right of the `for` will be interpreted as Python to be executed within the loop. To start new code out side the loop, you must write your code such that it is no longer indented pas the `for`. A good `for` loop looks as such:

```python
for i in range(10):
  print('i is now: ', i)

for j in range(10):
  print('j is now: ', j)
  print('Iteration has ended') # This is bad because "Iteration has ended" will be printed 10 times
```

### `while` Loops
`while` loops in Python work exactly like in MATLAB, but with similar syntax as a Python `for` loop. A colon `:` is needed after your conditional, and indentation is important to separate code that's executed within the loop and code that's executed outside the loop. Below is what a `while` loop looks like.

```python
x = 0
while x != 10:
  print('x is ', x)
  x = x + 1
```

### Nested Conditionals and Loops
Nested conditionals and loops in Python work exactly like they do in MATLAB, but be sure to use correct Python syntax for your loops and conditionals.

## Arrays and Lists in Python
Python has no native array type. Instead, it has lists, which are defined using `[ ]`:

```python
myList = [0, 1, 2, 3]
```

In order to use arrays, we will utilize the NumPy package, which comes with the Anaconda installation. Like the `math` package, NumPy has to be imported into your code. Typically, we will import it via `aide_design.play` as `np` as you will see in a lot of AguaClara code. To turn my list into an array, I would simply write this code:

```python
from aide_design.play import*
myArray = np.array(myList)
```

To make a 2D array, I can use the same `np.array()` command. Below is an example of how to make a 2D array.

```python
my2DArray = np.array([[1 ,2, 3], [4, 5, 6], [7, 8, 9]])
```

If I want to pull out a single row or column from my 2D array, I would do the following:

```python
my2DArray[:,1] # This will give me the middle column

my2DArray[1,:] # This will give me the middle row
```

To find the length of a 1D array or size or shape of a 2D array, I can do the following:

```python
len(myArray) # This tells me the length of myArray

np.size(my2DArray) # This tells me the size of my2DArray

np.shape(my2DArray) # This tells me the dimensions of my2DArray
```

NumPy arrays also support units, which are mentioned later in this guide. If I wanted to apply units to my array, I would run this code:

```python
myArrayUnits = myArray * u.m
```

Say I want an array of a specified size starting from 0, something that would be helpful for generating a plot. I could use `np.arange()` to do this. If I want an array from 0 to 9, or of size 10, I would simply run `np.arange(10)`. I can also specify two bounds and a step size if I want to have even greater control over my array. To do this, I would still use `np.arange()`, but with 3 inputs as such: `np.arange(low, high, step size)`, so `np.arange(0, 1, 0.1)` would give me an array from 0 to, but not including, 1 in 0.1 increments.

NumPy has many capabilities, which I won't be able to discuss in-depth on the Wiki, but [here's](https://www.dataquest.io/blog/numpy-cheat-sheet/) a great guide to learn more about NumPy's power.

## Writing a Function in Python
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
