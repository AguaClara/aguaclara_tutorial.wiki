<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Learning Objectives](#learning-objectives)
- [Atom: Text Editor or IDE?](#atom-text-editor-or-ide)
- [Hydrogen for Atom](#hydrogen-for-atom)
  - [What is Hydrogen and why is it important to us?](#what-is-hydrogen-and-why-is-it-important-to-us)
- [Teletype for Atom](#teletype-for-atom)
  - [What is Teletype?](#what-is-teletype)
  - [A Helpful Note About Teletype](#a-helpful-note-about-teletype)
- [GitHub for Atom](#github-for-atom)
- [How do I install these great packages?](#how-do-i-install-these-great-packages)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![Atom Logo](http://www.prototypingwithframer.com/wp-content/uploads/2015/07/atom-logo.jpg)

# Learning Objectives
* Understand the difference between an IDE and a text editor
* Understand how Atom plugins work and be able to search, install, and use the
plugins as necessary
* Learn Atom basics such as: linting files, opening projects, refactoring variable
and function names, find and replace text, opening the terminal, running code
with Hydrogen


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
Hydrogen is an Atom package that provides an interactive coding environment that supports Python and other Jupyter kernels. It allows you to run code interactively, check data, perform calculation, and make plots similar to Python in Jupyter Notebooks, but through the Atom IDE. One of the main objectives for the switch to Hydrogen and Python is that it makes the work of our research teams more accessible and open-source -- an underlying philosophy of AguaClara. This means that calculations and data manipulation will shift from Mathcad to Python! Hydrogen also allows you to run Python code within any Markdown file.

# Teletype for Atom
## What is Teletype?
In Mathcad, one of the limiting factors to group progress was the fact that only one person could work on the file at a time. With Teletype, multiple people can work on a file in real time, just like Google Docs, but for code!

## A Helpful Note About Teletype
Since Teletype is in beta development, changes are constantly being made. These changes may be major or insignificant, and may not be backwards compatible between versions. To make sure Teletype is always working, your team should consistently check for and install updates to be on the same version and be connected.


# GitHub for Atom
Perhaps the best part of Atom is GitHub integration, which comes installed with Atom. This means there's no extra steps to install Git or GitHub packages! The beauty of GitHub integration is that all of your GitHub actions can be done through a GUI in the Atom IDE, which circumvents the need to install GitHub desktop or learn the tedious Command Shell or Terminal Git commands. To learn more about how to use the GitHub integration, check out the [GitHub Basics Wiki](https://github.com/AguaClara/aguaclara_tutorial/wiki/Tutorial:-GitHub-Basics) within aguaclara_tutorial. This page also has useful information about the different GitHub terminology and how to use GitHub in Atom.

# How do I install these great packages?
The great part about your struggle with `sync-settings` is that it automatically installed all the packages that AguaClara will use when you set it up according to the [Atom IDE Installation Wiki](https://github.com/AguaClara/aguaclara_tutorial/wiki/Tutorial:-Atom-IDE-Installation). If there are other great packages that you enjoy using, but aren't found in `sync-settings`, you can simply download them through the installation tab in Atom's settings. To navigate to the settings, you can use the menu bar, or use `Cmnd + ,` or `Cntrl + ,`. You should be brought to a page that looks like this:

![InstallPackages](/Users/kjuan25/Documents/GitHub/aguaclara_tutorial.wiki/Images/InstallPackages.png)

On this page, you can search for any package you like by simply typing in its name. If at any point you find a package that the whole team might benefit from, let us know and we'll consider adding it in!
