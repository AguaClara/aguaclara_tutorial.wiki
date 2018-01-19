<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Using Hydrogen in the context of AguaClara](#using-hydrogen-in-the-context-of-aguaclara)
- [How do I write Python code in a `.md` file?](#how-do-i-write-python-code-in-a-md-file)
- [Running the code with Hydrogen](#running-the-code-with-hydrogen)
- [What are some resources for Hydrogen in case I get stuck?](#what-are-some-resources-for-hydrogen-in-case-i-get-stuck)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Using Hydrogen and Markdown in the context of AguaClara
AguaClara research teams will be using Hydrogen within Markdown or `.md` files to run Python code just like Jupyter Notebooks. Within these `.md` files, you'll be able to write text, create tables, insert images, and with the help of Hydrogen, perform calculations in Python. Think of this as a merge between the capabilities of Overleaf and Mathcad, but in a user-friendly, open-source format.

# How do I write Python code in a `.md` file?
Markdown has a wonderfully easy function that enables you to insert blocks of code written in dozens of common programming languages like Python directly into the file itself. To do this, simply type three consecutive backticks/backquotes, that key with the tilda that you probably seldomly use, followed by the name of the programming language you wish to write in. In our case, we'll always use Python. On a new line, you can begin writing your block of code. Once you finish writing your code, make sure to end the block with three more backticks/backquotes on the line below your final line of code. You should end up with something that looks like this:

    ```python
    myGreeting = 'Welcome to AguaClara!'
    print(myGreeting)
    ```
In your `.md` file, the resulting output will look something like this:

```python
myGreeting = 'Welcome to AguaClara!'
print(myGreeting)
```
# Running the code with Hydrogen
## `Hydrogen: Run`
`Hydrogen: Run` is the most basic command for running your code, and will execute exactly what you tell it to. The quick keystroke to perform this action is `Cmnd + Enter` or `Cntrl + Enter`. There are several ways to use `Hydrogen: Run`.

* **Selected Code:** If you've highlighted a block of code and performe `Hydrogen: Run`, the entire block of code will be executed.
* **Current Block:** If you haven't highlighted any code, Hydrogen will attempt to run code on or before the line your cursor is on.
  * If you're on a line with a complete code expression, `Hydrogen: Run` will evaluate that line only.
  * If you're on a line that begins a loop, `Hydrogen: Run` will evaluate the entire loop.
  * If you're on a blank line, `Hydrogen: Run` will run the first block of code above your current position.



# What are some resources for Hydrogen in case I get stuck?
One of the best resources to learn about Hydrogen is the Internet! Since it's open-source, the available resources and community members are vast. A good resource to learn about Hydrogen is from the developers themselves, which can be accessed [here](https://www.gitbook.com/book/nteract/hydrogen/details). Another great resource is [StackOverflow](https://stackoverflow.com), which is a community forum that provides solutions to all sorts of computing and programming issues. Once you've exhausted those resources, feel free to reach out to subteam leads and RAs.
