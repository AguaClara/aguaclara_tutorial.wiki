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