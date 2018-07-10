<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Why Code in Python?](#why-code-in-python)
- [Differences Between Python and MATLAB](#differences-between-python-and-matlab)
  - [Some Helpful Resources to Transition Between the Two Languages](#some-helpful-resources-to-transition-between-the-two-languages)
- [Python Guide](#python-guide)
  - [Basic Math Operations](#basic-math-operations)
  - [Basic Logical Operations](#basic-logical-operations)
  - [Conditionals and Loops](#conditionals-and-loops)
    - [`if else` Statements](#if-else-statements)
    - [`elif`](#elif)
    - [`for` Loops](#for-loops)
    - [`while` Loops](#while-loops)
    - [Nested Conditionals and Loops](#nested-conditionals-and-loops)
  - [Built-In Python Functions](#built-in-python-functions)
  - [Python `math` Package](#python-math-package)
  - [Arrays and Lists in Python](#arrays-and-lists-in-python)
  - [Advanced Math Functions](#advanced-math-functions)
  - [`aide_design` Package](#aide_design-package)
  - [Sig-Figs](#sig-figs)
  - [Units](#units)
  - [Writing a Function in Python](#writing-a-function-in-python)
  - [Plotting and Pandas](#plotting-and-pandas)
    - [Functions Within `matplotlib.plt`](#functions-within-matplotlibplt)
- [Doctest](#doctest)
- [AguaClara Coding Standards and Variable Naming](#aguaclara-coding-standards-and-variable-naming)
- [Python Practice and Putting it All Together](#python-practice-and-putting-it-all-together)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Why Code in Python?
Python is an incredibly powerful open-source programming language that's incredibly easy to use and learn. AguaClara is making the switch from Mathcad to Python in order to keep up with the times and stay true to our open-source philosophy. If you're on this Wiki page, chances are good that you're confused or feel uncomfortable around a new programming language. But that's ok! As long as you've learned how to program before, whether in MATLAB or any other language, there's very little difference in the programming methods. The only differences that you might detect are little nuances in syntax.

# Differences Between Python and MATLAB
* **Indentation** - When writing functions or using statements, Python recognizes code blocks from the way they are indented. A code block is a group of statements that, together, perform a task. A block begins with a header that is followed by one or more statements that are indented with respect to the header. The indentation indicates to the Python interpreter, and to programmers that are reading the code, that the indented statements and the preceding header form a code block.
* **Suppressing Statements** - Unlike MATLAB, you do not need a semi-colon to suppress a statement in Python.
* **Indexing** - MATLAB starts at index 1 whereas Python starts at index 0.
* **Functions**
  - In MATLAB, functions are written by invoking the keyword `function`, the return parameter(s), the equal to sign, the function name and the input parameters. A function is terminated with `end`.
  ```
  function y = average(x)
  if ~isvector(x)
      error('Input must be a vector')
  end
  y = sum(x)/length(x);
  end
  ```
  - In Python, functions can be written by using the keyword `def`, followed by the function name and then the input parameters in parentheses followed by a colon. A function is terminated with `return`.
  ```python
  def average(x):
     if ~isvector(x)
         raise VocationError("Input must be a vector")
     return sum(x)/length(x)
  ```

* **Statements** - `for` loops and `if` statements do not require the keyword "end" in Python. The loop header in MATLAB varies from that of Python. Check examples below:
  - In MATLAB:
  ```matlab
  s = 10;                                               
  H = zeros(s);                                                                  
  for c = 1:s                                          
    for r = 1:s                                         
        H(r,c) = 1/(r+c-1);                                                  
    end
  end
  ```
  - In Python:
  ```python
  s = 10
  H = []
  for (r in range(s)):
    for (c in range(s)):
      H[r][c].append(1/(r + c - 1))
  ```

* **Printing in Python** - In Python printing is `print()`, whereas MATLAB uses `disp()`.

## Some Helpful Resources to Transition Between the Two Languages
* [Numpy for MATLAB users](https://docs.scipy.org/doc/numpy-dev/user/numpy-for-matlab-users.html)
* [Stepping from MATLAB to Python](http://stsievert.com/blog/2015/09/01/matlab-to-python/)
* [Python for MATLAB Users, UC Boulder](http://researchcomputing.github.io/meetup_fall_2014/pdfs/fall2014_meetup13_python_matlab.pdf)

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

## Built-In Python Functions
Python has a lot of built-in functions that you can use to code. Read about the syntax and what they do [here](https://docs.python.org/3/library/functions.html).

## Python `math` Package
Python also comes with a pre-installed math package with a whole assortment of different functions and mathematical values like `pi` and `e`. In order to use the package, you'll have to `import` the package at the start of your script. Below I've imported the math function.

```python
import math as m
```

Notice how I abbreviated the `math` package as `m`. This is because Python uses dot notation, so every time I want to use a function within `math`, I have to do `m.function()`, which is much simpler than using `math.function()`. For example, say I want to use `sin()` to get the value of sin(pi), I would have to call it like so:

```python
myValue = m.sin(m.pi)
```
The Python `math` package has a whole bunch of useful mathematical functions that you can read about [here](https://docs.python.org/3/library/math.html).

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

## Advanced Math Functions
In the rare case that your code requires something more than the basic math operations that Python has built-in, you can take advantage of the SciPy package, which also comes with Anaconda. SciPy is great for things like calculus, differential equations, linear algebra, and statistics. You can learn more about it [here](https://docs.scipy.org/doc/scipy/reference/). Additionally, you can perform symbolical calculations using SymPy, which you can learn about [here](http://www.sympy.org/en/index.html).

## `aide_design` Package
AguaClara has a python package called `aide_design`, which comes with many useful modules including `unit_registry`, `physchem`, `utility`, and `pipedatabase`. The `unit_registry` module allows us to apply units to our calculations, which is talked about later. The `physchem` module comes with many pre-defined functions related to hydraulics, flocculation, and sedimentation to name a few. You can explore all the different functions and inputs along with what they calculate [here](https://github.com/AguaClara/aide_design/blob/master/aide_design/physchem.py).The `utility` module comes with many functions that do useful things unrelated to the physical/chemical process of water treatment. To explore the different functions available, go [here](https://github.com/AguaClara/aide_design/blob/master/aide_design/utility.py). Lastly, the `pipedatabase` module contains many functions related to pipe sizing. You can check out the different functions available [here](https://github.com/AguaClara/aide_design/blob/master/aide_design/pipedatabase.py).

In addition to the modules developed by AguaClara, the `aide_design` package imports third party packages that are useful for calculations and data manipulation. These include `numpy`, which is useful for arrays, `matplotlib`, which is used for plotting, and `pandas`, which can be used to extract data from files like a `.csv`.

To install the package, simply run `pip install aide_design` in your Command Shell (PC) or Terminal (Mac). To update the package, use `pip install -U no-deps aide_design` or `sudo pip install aide_design --upgrade` if the other did not work.

In order to use these modules within your Python script, you'll have to import them. At the start of your Python code, you should write the line of code as shown below to take advantage of the packages:

```python
from aide_design.play import*
```

In all code written for AguaClara, the modules are always specified using dot notation with abbreviations for the module names. Here's a quick guide for what the abbreviations are:

* `pc` is used to abbreviate the `physchem` module
* `u` is used to abbreviate the `unit_registry` module
* `ut` is used to abbreviate the `utility` module
* `pipe` is used to abbreviate the `pipedatabase` module
* `exp` is used to abbreviate the `expert_inputs` module
* `mat` is used to abbreviate the `materials_database` mmodule
* `k` is used to abbreviate the `k_value_of_reductions_utility` module
* `pipline` is used to abbreviate the `pipeline_utility` module
* `np` is used to abbreviate the NumPy package
* `pd` is used to abbreviate the Pandas package
* `plt` is used to abbreviate MatPlotLib's plotting module


When I want to use a function or something from these modules, I have to use dot notation. For example, if I want to make use of a Reynolds Number function in `physchem`, I would do this:

```python
pc.re_pipe(1, 1, 1) # Note that the 1s are the function's respective inputs (Flow Rate, Pipe Diameter, and Kinematic Viscosity)
```

## Sig-Figs
When you perform a calculation in Python and print the result, the output tends to be an answer that contains an unnecessary number of decimal places. In order to set the number of significant figures for your printed result, you would simply use the line as shown below:

```python
u.default_format = '.3f' # This will give my printed value in 3 significant figures
print(4 / 7 * u.m) # This will print 0.571 meter

x = 6 / 7 * u.m
print(x) # This will print 0.857 meter
```

To change the number of significant figures displayed, simply change the 3 with your desired number of sig-figs. You only need to have `u.default_format` once in your code for all printed values to have the same number of sig-figs. It should be noted that significant figures only take place if you `print()` your calculated value with units. This means `print(3 / 9)` will still give you a lot of sig-figs.

## Units
In engineering, units are incredibly important to us. They help as a sanity check to confirm our answers or reveal problems with our solutions. We'll be using Pint. The `aide_design` package that you installed comes with the necessary units module. When you use the import code as shown in the `aide_design` packages section of this Wiki, your script will have access to the unit registry.

Now we are ready to use units. As an example of how to use them, say I want to define a flow rate with units of mL/s. I would simply do as follows:

```python
QPlant = 10 * u.mL / u.s
```
Let's say I want to convert the units to its metric base units m<sup>3</sup>/s. I can do this in two ways.

```python
# If I already know the base units, I can do this:
QPlant.to(u.m ** 3 / u.s)

# Or I can do this:
QPlant.to_base_units()
```
Pint also includes constants, which you can find [here](https://github.com/hgrecco/pint/blob/master/pint/constants_en.txt).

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

## Plotting and Pandas
A lot of us are comfortable plotting in Excel or MATLAB, but did you know Python has the same capabilities, and is just as good? With the `pandas` package, Python has the capability of opening and parsing data from a `.csv` file. You can then use this data with `matplotlib.pyplot` to plot your raw data. Anaconda automatically comes with these packages, and by importing `aide_design.play`, these are automatically imported into your file.

Using `pandas` to read and use data is relatively simple, and the developers have created nice tutorials on how to use the package [here](http://pandas.pydata.org/pandas-docs/stable/tutorials.html).

Plotting in Python is relatively straight forward. Below is an example of how to plot the entrance length of fully developed flow of water with velocity of 1 m/s at room temperature as a function of pipe diameter, d, using the Blasius Equation:

<img src="https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/BlasiusEq.png"  width=200>

```python
from aide_design.play import*

xArray = u.Quantity(np.arange(0, 0.5, 0.01), u.m)

@u.wraps(None, [u.m / u.s, u.m, u.m ** 2 / u.s], False)
def re_flat_plate(velocity, dist, nu):
  """This function calculates the Reynolds Number for flow past a plate using fluid velocity, plate length, and kinematic viscosity."""
  return (velocity * dist / nu)

plt.plot(xArray, 5 * xArray / np.sqrt(re_flat_plate(1, xArray, pc.viscosity_kinematic(293 * u.kelvin))), '-', label = 'Blasius Solution')
plt.xlabel('Distance From Leading Edge (Meters)')
plt.ylabel('Boundary Layer Thickness (Meters)')
plt.title('Blasius Solution for Water at 293 K')
plt.minorticks_on()
plt.grid(which = 'major')
plt.grid(which = 'minor')
plt.legend(loc = 'lower right', ncol = 1)
plt.tight_layout()
plt.savefig('./Images/Blasius_Plot.png')
plt.show()
```

When I run the above code, I get the following plot:

[[/Images/Blasius_Plot.png|PlotExample]]

### Functions Within `matplotlib.plt`
* `plt.plot()`
  - This function takes in x values (typically an array), y values (sometimes an array or sometimes a function), a plot type (usually `'.'` for dots and `'-'` for smooth) to generate a plot, and label (a string that identifies the name of your plot).
    - Usually you won't need to insert inputs beyond the plot label
* `plt.xlabel()` and `plt.ylabel()`
  - These functions take in strings to create axes labels
* `plt.title()`
  - This function takes in a string to make a plot title
* `plt.minorticks_on()`
  - Turns on the ability to use minor ticks
* `plt.grid()`
  - Takes in a string (either `'major'` or `'minor'`) to determine which tick lines are displayed on the plot
* `plt.legend()`
  - Takes a string for the location (`loc`) of the plot legend and the number of columns in your legend (`ncol`) to produce a plot legend
* `plt.savefig()`
  - Takes a string for a file path for where you want to save your image (this will usually be an images folder in your repository)
  - When using a path, be sure to use forward slashes
  - If you're saving an image to a folder within the same repository as your Markdown file, you can use a relative path as shown above
* `plt.xlim()` and `plt.ylim()`
  - Takes a range of values (i.e. 0:0.5 for our example above) to restrict the axes range
* `plt.tight_layout()`
  - Ensures that your plot doesn't get cut off when saving as an image
* `plt.show()`
  - Shows the plot in Atom when you run the code with Hydrogen

For more tutorials on plotting, check out this [page](https://matplotlib.org/users/pyplot_tutorial.html) or this [page](https://www.datacamp.com/community/tutorials/matplotlib-tutorial-python). You can also access a `matplotlib` cheatsheet [here](https://s3.amazonaws.com/assets.datacamp.com/blog_assets/Python_Matplotlib_Cheat_Sheet.pdf).

# Doctest
While you're writing your code or are finished with your code, it is always important to test your code. One of the things that has to be tested is any function that you write because you'll want to know whether the output from your new function is correct. You can also test a block of code to make sure all the pieces to your script work together properly. For AguaClara work, your code should always incorporate doctesting.

Doctesting is important to your work because it helps with documentation and debugging. When you use doctesting, you're essentially telling the test that your code should produce a specific output in the development stage it's currently in. This is useful during the transition between semesters when teams are changing personnel. Having that doctest tells the new members what the code was previously producing, so if the code isn't producing what was previously eexpected, they can try to identify the source of the problem. Additionally, doctesting lets you keep track of your code's progress throughout the development stages. If your tests are failing, it can be an indication that an unexpected change occured in the code, which can then be identified and fixed.

Using doctesting is fairly straight forward. There are several key things that your code will need in order to doctest.
* You **must** have your tests in docstrings
  - Docstrings are sets of triple double quotations as follows:
  ```python
  """This is a docstring"""
  ```
* Within your docstring, you must us `>>>` to indicate a Python interpreter input
  - This is what you would see if you called a Python function or ran a block of Python code in Terminal or Command Shell
* Below each input, you **must** put the output that would be displayed in the interpreter if you ran your function or block of code
  - This can be done by running the code that you wish to test using Hydrogen, and copying and pasting the output that it gives you to the doctest
  - For outputs that contain units, which most of your code should have, Hydrogen will not give you the Python interpreter output. To get that output, you must enter the test output as `<Quantity(THE NUMERICAL PART OF THE OUTPUT, 'STRING OF THE UNITS ASSOCIATED WITH YOUR OUTPUT')>`
  - If you're testing a function with a `print()` statement and a `return` value, you must include the output produced by both in your doctest. Usually the `print()` statement output appears before the function's return value. ***Remember that `aide_design.play` automatically sets the number of sigfigs in a print statement to 3 sig figs. Hydrogen will always give the full numerical answer***
  - Array outputs are always enclosed in `[]` if you `print()` it, as nothing if you only assign it to a variable name, or as `array([YOUR ARRAY])` if you don't assign it to a variable name or `print()` it
  - If you're testing a loop or `if-statement`, you must show the indentation in the inout using `...` followed by tabs
* At the start of your code, you should `import doctest` to use the doctest functionality in Python
* At the end of the code, you should have a line with `doctest.testmod(verbose=True)`


Let's use doctesting on the function for the calculating the number of moles for an ideal gas written above.

```python
from aide_design.play import*
import doctest

def nmoles_alt(P, V, T):
  """This function also takes in values of pressure, temperature,
  and volume to determine the number of moles of an ideal gas.

  >>> from aide_design.play import*
  >>> nmoles_alt(1, 10, 100)
  <Quantity(1.2186597134166985, 'mole')>
  """
  P = P * u.atm # Applies units to pressure
  V = V * u.liter # Applies units to volume
  T = T * u.kelvin # Applies units to temperature
  return ((P * V / (u.R * T)).to_base_units())

doctest.testmod(verbose=True)
```
After running the test in the code block above, this is what I got:

[[/Images/TestPass.png|TestPass]]

Now lets say I wrote the code a long time ago and the output that I got during testing at that point in the development gave me an ouput of `<Quantity(10, 'meter')>`. My doctest would look like this:

```python
from aide_design.play import*
import doctest

def nmoles_alt(P, V, T):
  """This function also takes in values of pressure, temperature,
  and volume to determine the number of moles of an ideal gas.

  >>> from aide_design.play import*
  >>> nmoles_alt(1, 10, 100)
  <Quantity(10, 'meter')>
  """
  P = P * u.atm # Applies units to pressure
  V = V * u.liter # Applies units to volume
  T = T * u.kelvin # Applies units to temperature
  return ((P * V / (u.R * T)).to_base_units())

doctest.testmod(verbose=True)
```
Since my new code has been updated to produce the output we previously saw, I should expect my test to fail, which we see in the message below:

[[/Images/TestFail.png|TestFail]]

In the next code block, I've shown how to write doctests for code containing loops, `print()` statements within functions, and arrays.

```python
from aide_design.play import*
import doctest

def nmoles_alt(P, V, T):
  """This function also takes in values of pressure, temperature,
  and volume to determine the number of moles of an ideal gas.

  >>> from aide_design.play import*
  >>> np.array([1, 1, 1, 1])
  array([1, 1, 1, 1])
  >>> print(np.array([1, 1, 1, 1]))
  [1 1 1 1]
  >>> P = np.array([1, 1, 1, 1])
  >>> V = np.array([])
  >>> for i in [1, 2]:
  ...   for j in [3, 4, 5]:
  ...     V = np.append(V, i*j)
  ...     print(i*j)
  3
  4
  5
  6
  8
  10
  >>> nmoles_alt(1, 10, 100)
  1.219 mole
  <Quantity(1.2186597134166985, 'mole')>
  >>> nmoles_alt(P[0], V[5], 100)
  1.219 mole
  <Quantity(1.2186597134166985, 'mole')>
  """
  P = P * u.atm # Applies units to pressure
  V = V * u.liter # Applies units to volume
  T = T * u.kelvin # Applies units to temperature
  print((P * V / (u.R * T)).to_base_units()) # This prints the number of moles
  return ((P * V / (u.R * T)).to_base_units())

doctest.testmod(verbose=True)
```
***It is important to note that any white spaces (spaces in your code) in your inputs or outputs of your doctest will be interpreted in the test. These will throw a failed test even if the output is correct, so it is extremely important to check that your doctests don't have white spaces.***

# AguaClara Coding Standards and Variable Naming
When coding for AguaClara, you should stick closely to our style guide and variable naming conventions.
* For variable naming, check out [this Wiki page](https://github.com/AguaClara/aide_design/wiki/Variable-Naming).
* For coding standards, check out [this Wiki page](https://github.com/AguaClara/aide_design/wiki/Standards).

# Python Practice and Putting it All Together
There are a number of great resources to learn more about coding in Python on the Internet.
* In this repository, there is an interactive tutorial that contains some coding practice problems that supplements this Wiki.
* Cornell's CS 1110 posts lectures on its website [here](https://www.cs.cornell.edu/courses/cs1110/2017fa/index.php).
  - You can learn about general programming using Python by enrolling in CS 1133, which is 2 credits S/U and covers the basics.
* [*Think Python*](http://greenteapress.com/thinkpython2/thinkpython2.pdf) is a great, free book that teaches the basics of programming in Python.
* [StackOverFlow](https://stackoverflow.com) is a community-based website that has millions of questions and answers related to coding.
* Websites like [Code Academy](https://www.codecademy.com/catalog/subject/web-development) and [Learn Python](https://www.learnpython.org) have great interactive tutorials to learn how to code in Python.

At this point, you are now ready to start coding for AguaClara. You and your team should take what you've learned from this short Wiki tutorial and the resources presented here to try to refactor one of your team's Mathcad files. You'll know if your code works if the results in Mathcad are the same as those produced using Python. If your team has no Mathcad files to refactor, try out the tutorial on this repository.
