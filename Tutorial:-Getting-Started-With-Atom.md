![Atom Logo](http://www.prototypingwithframer.com/wp-content/uploads/2015/07/atom-logo.jpg)

# Learning Objectives
* Understand the difference between an IDE and a text editor
* Understand how Atom plugins work and be able to search, install, and use the
plugins as necessary
* Learn Atom basics such as: linting files, opening projects, refactoring variable
and function names, find and replace text, opening the terminal, running code
with Hydrogen
* Learn about the wonderful packages that Atom provides that will benefit your work

# Atom: Text Editor or IDE?
Which program a coder decides to write their code in defines the tools at their
disposal. This program could be a simple text editor, such as Notepad, Textedit
or Sublime, that is light on tools but blazingly fast. But on the other hand,
text editors often don't have the tools that would make your life simpler.
Alternatively, a coder could use a fully featured Integrated Development
Environment (IDE) that comes equipped with tools for running code directly
within the IDE itself, intelligently refactoring code, and complex file linting.
If the IDE has too many tools, it's apt to be computationally slow, confusing
and buggy. Atom attempts to strike the text editor/IDE balance by letting users
define exactly how many tools they need by installing open-source packages that
extend the Atom platform. Vanilla Atom starts as a blazingly fast text editor,
but begins to lean towards the usefulness of an IDE as you add plugins to suit
your needs. You could even write your own plugin! Atom's catch phrase says it
all:

**"A hackable text editor for the 21st Century."**

We use Atom at AguaClara for several reasons:
* Atom is supported by Github and therefore a stable platform that natively works
with our Version Control System (VCS)
* Atom is open source, and thus is inline with AguaClara's commitment to open
source technology
* AguaClara can customize Atom to its unique coding environment and share that customization with all students to enable easy collaboration
* Atom is blazingly fast
* Atom supports Markdown, a new way for report writing

[**To read more about why we chose atom and how to do most anything in Atom,
check out the Atom Flight
Manual!**](http://flight-manual.atom.io/getting-started/sections/why-atom/)

# Hydrogen for Atom
## What is Hydrogen and why is it important to us?
Hydrogen is an Atom package that provides an interactive coding environment that supports Python and other Jupyter kernels. It allows you to run code interactively, check data, perform calculation, and make plots similar to Python in Jupyter Notebooks, but through the Atom IDE. For people who haven't had experience with Jupyter Notebooks, Hydrogen is analogous to a Wolfram Mathematica Notebook. One of the main objectives for the switch to Hydrogen and Python is that it makes the work of our research teams more accessible and open-source -- an underlying philosophy of AguaClara. This means that calculations and data manipulation will shift from Mathcad to Python! Additionally, Hydrogen and Atom can be used to write research reports in Markdown.

## How do I install Hydrogen?
There are two ways to install Hydrogen:
* The first way involves installation through Atom's settings pane, which you can access through the menu bar or "Cmnd" + ",". Once you're in the installation tab, simply search for Hydrogen and click install.
* The other way requires Shell Commands to be installed for Atom, which can be done from the menu bar. Once you've successfully done that, simply run `apm install hydrogen` in your Command Shell or Terminal.

## What are some resources for Hydrogen in case I get stuck?
One of the best resources to learn about Hydrogen is the Internet! Since it's open-source, the available resources and community members are vast. A good resource to learn about Hydrogen is from the developers themselves, which can be accessed [here](https://www.gitbook.com/book/nteract/hydrogen/details). Another great resource is [StackOverflow](https://stackoverflow.com), which is a community forum that provides solutions to all sorts of computing and programming issues. Within aguaclara_tutorial, there's a Hydrogen wiki page with all the basics consolidated into an easy-to-ready format that should help you get started with your work. Once you've exhausted those resources, feel free to reach out to subteam leads and RAs.