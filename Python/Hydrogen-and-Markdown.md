<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Interactive Tutorial](#interactive-tutorial)
- [Hydrogen for Atom](#hydrogen-for-atom)
  - [What is Hydrogen and why is it important to us?](#what-is-hydrogen-and-why-is-it-important-to-us)
- [Using Hydrogen and Markdown in the context of AguaClara](#using-hydrogen-and-markdown-in-the-context-of-aguaclara)
- [How do I write Python code in a `.md` file?](#how-do-i-write-python-code-in-a-md-file)
- [Running the code with Hydrogen](#running-the-code-with-hydrogen)
  - [`Hydrogen: Run`](#hydrogen-run)
  - [`Hydrogen: Run All` and `Hydrogen: Run All Above`](#hydrogen-run-all-and-hydrogen-run-all-above)
- [How do I know if my code has been executed by Hydrogen?](#how-do-i-know-if-my-code-has-been-executed-by-hydrogen)
- [LaTeX formatting in Markdown](#latex-formatting-in-markdown)
- [What are some resources for Hydrogen in case I get stuck?](#what-are-some-resources-for-hydrogen-in-case-i-get-stuck)
- [What are some resources to learn about writing in Markdown?](#what-are-some-resources-to-learn-about-writing-in-markdown)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Interactive Tutorial

Now is a good time to get the [AguaClara Interactive Tutorial](https://github.com/AguaClara/aguaclara_tutorial/blob/master/AguaClara_Interactive_Tutorial.md), which covers the basics of the software tools used in AguaClara. To work on it:

1. Ensure that [Git](https://git-scm.com/downloads) is installed.
2. Navigate to Terminal (MacOS and Linux) or PowerShell (Windows).
3. Type `git clone https://github.com/AguaClara/aguaclara_tutorial.git` and press Enter.

# Hydrogen for Atom
## What is Hydrogen and why is it important to us?
Hydrogen is an Atom package that provides an interactive coding environment that supports Python and other Jupyter kernels. It allows you to run code interactively, check data, perform calculation, and make plots similar to Python in Jupyter Notebooks, but through the Atom IDE. One of the main objectives for the switch to Hydrogen and Python is that it makes the work of our research teams more accessible and open-source -- an underlying philosophy of AguaClara. This means that calculations and data manipulation will shift from Mathcad to Python! Hydrogen also allows you to run Python code within any Markdown file.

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

Now lets say I want to insert a block of plain text like this sentence after a block of code, but decide that I want to continue developing my code after the plain text. Instead of starting a new code block and adding everything I previously coded in the old block into my new code block, I can simply continue writing my code where I left off. For example, say I want to append something to `myGreeting` in a code block after this paragraph. All I have to do to implement this is as follows:

```python
myNewGreeting = myGreeting + ' I hope you have a fun time!'
print(myNewGreeting)
```

My variable assignments from my first code block are recognized in my second code block, meaning my assignments for `myGreeting` carries between the two blocks.

# Running the code with Hydrogen
## `Hydrogen: Run`
`Hydrogen: Run` is the most basic command for running your code, and will execute exactly what you tell it to. The quick keystroke to perform this action is `Cmnd + Enter` or `Cntrl + Enter`. There are several ways to use `Hydrogen: Run`.

* **Selected Code:** If you've highlighted a block of code and perform `Hydrogen: Run`, the entire block of code will be executed.
* **Current Block:** If you haven't highlighted any code, Hydrogen will attempt to run code on or before the line your cursor is on.
  * If you're on a line with a complete code expression, `Hydrogen: Run` will evaluate that line only.
  * If you're on a line that begins a loop, `Hydrogen: Run` will evaluate the entire loop.
  * If you're on a blank line, `Hydrogen: Run` will run the first block of code above your current position.

## `Hydrogen: Run All` and `Hydrogen: Run All Above`
`Hydrogen: Run All` and `Hydrogen: Run All Above` are two useful functions that enable you to run an entire script without selecting all the code. Unfortunately, both commands are not supported within a `.md` file, and will only be helpful if you work out of a `.py` file.

* To use `Hydrogen: Run All`, simply press `Cmnd + Cntrl + Enter` anywhere in your code.
* To use `Hydrogen: Run All Above`, you'll have to use `Cmnd + Shift + P` to open the Atom palette and search for the command itself since it doesn't come with a keybinding by default.

# How do I know if my code has been executed by Hydrogen?
The great thing about Hydrogen is that it's incredibly easy to know if the Python code you wrote is syntactically correct and executable. If we look at the code I wrote above, and use `Hydrogen: Run` on the block, we'll get two things to show up. The first thing we'll see is a little check mark next to the line `myGreeting = 'Welcome to AguaClara!'`. This check indicates that Hydrogen has evaluated that code, but since that line is purely a variable assignment with no output, Hydrogen won't produce any output. In the line containing `print(myGreeting)`, Hydrogen outputs the string "Welcome to AguaClara!" because the `print()` function in Python produces an output.

![GoodHydrogenRun](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/GoodHydrogenRun.png)

Hydrogen will also tell you when your code is bad and won't execute by giving you the error message that any other Python interpreter would give if you attempted to run the same bad code. In the case of our sample code, I left out a single quote at the end of my message, so Python couldn't interpret it as a `string`, and Hydrogen told me what the syntax error was in the message.

![BadHydrogenRun](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/BadHydrogenRun.png)

# LaTeX formatting in Markdown
Atom has a plug-in called `Markdown Preview Plus` that you should have installed already. This plug-in enables you to get a rendering of your Markdown file in Atom, and render LaTeX equations. To get a rendering of your Markdown file, press `Cntrl + Shift + M`

To indicate where a LaTeX equation is within the file, you'll have to enclose your equation with `$$...$$`. To toggle LaTeX rendering, press `Cntrl + Shift + X`.  


# What are some resources for Hydrogen in case I get stuck?
One of the best resources to learn about Hydrogen is the Internet! Since it's open-source, the available resources and community members are vast. A good resource to learn about Hydrogen is from the developers themselves, which can be accessed [here](https://www.gitbook.com/book/nteract/hydrogen/details). Another great resource is [StackOverflow](https://stackoverflow.com), which is a community forum that provides solutions to all sorts of computing and programming issues. Once you've exhausted those resources, feel free to reach out to subteam leads and RAs.

# What are some resources to learn about writing in Markdown?
Markdown is a really easy word processing language compared to LaTeX. In this repository, there's an `AguaClara_Interactive_Tutorial.md` file that contains interactive Markdown, Python, and Atom tutorials. Alternatively, here's a great [cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) to learn about writing in Markdown.
