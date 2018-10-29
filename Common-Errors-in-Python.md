# Syntax Errors
## If you get an error when you run the code...
### Attribute Error
Call a method on wrong type of object. 
Example:
```python
>>> number = 8
>>> number.append(5)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'int' object has no attribute 'append'
```
Reasoning: different object types have different attributes. For example, lists have insert, remove, and sort, etc. However, not all objects have these attributes. So if we try to access attributes on an object type that does not have these attributes, we may run into an error. Above, we use append on an integer and receive an AttributeError because integer types do not have that attribute. 

### Syntax Error
Made a typo, such as:
- Forgot quotes around a string
- Forgot a colon at the end of a def/if/for line
- Different number of open and close brackets in a statement
```python
whille x%2 == 0:
    print('You have entered an even number.')
else:
    print('You have entered an odd number.')
```
Since the keyword *whille* is misspelled, the python interpreter will give the following error: 
```python
File "filename.py", line 1
  whille x%2 == 0:
         ^
SyntaxError: invalid syntax
```
### Type Error
Used an operator on the wrong type of objects
Object which you think has a value is actually None
Used non-integer numbers in a list slice 
Called a method or function with the wrong number or type of arguments 

### Indentation Error
Used a mixture of tabs and spaces
Haven't indented all lines in a block equally

### Name Error
Misspelled variable function or method name 
Forgotten to import a module
Forgotten to define a variable
Uses a variable outside scope of where it's defined
Code calls a function before it's defined
Tries to print a single word and forgot the quotes

### IO Error
Tries to open a file that doesn't exist

### Key Error
Tries to look up a key that doesn't exist in a dict 