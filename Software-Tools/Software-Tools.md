<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About the Software](#about-the-software)
  - [Why install these software tools?](#why-install-these-software-tools)
  - [What's being installed?](#whats-being-installed)
- [Installation Instructions](#installation-instructions)
  - [Atom & Sync Settings](#atom--sync-settings)
  - [Git](#git)
  - [Anaconda & Python](#anaconda--python)
    - [PC Users](#pc-users)
    - [Mac Users](#mac-users)
  - [`pip` Packages](#pip-packages)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About the Software

## Why install these software tools?

**These software tools make it easier for you to conduct research and convey your findings to the rest of the team.**

Computer programming has played a crucial role in the work that AguaClara does, and not just in the Apps & Algorithms teams! Research and fabrication teams benefit greatly from writing simple code to run hydraulic calculations. Furthermore, code is a great way to make your research reports interactive and intuitive. Don't worry if you've never written a line of code before - this tutorial with teach you everything you need to know.

## What's being installed?

- [Atom](https://github.com/AguaClara/aguaclara_tutorial/wiki/Atom): for writing code.
  - [Sync Settings](https://github.com/AguaClara/aguaclara_tutorial/wiki/Installation#setting-up-atom-for-aguaclara-development): for making your Atom settings and plug-ins ready for AguaClara development.
- [Git](https://github.com/AguaClara/aguaclara_tutorial/wiki/Git-and-Github): for maintaining and uploading your code to github.com.
- [Anaconda](https://www.anaconda.com/download/#linux): for installing/maintaining Python and its packages.
  - [Python](https://github.com/AguaClara/aguaclara_tutorial/wiki/Python): for running your code.
  - `pip`: for installing Python packages (collections of code with useful functions)
    - The [`aguaclara_research`](https://github.com/AguaClara/aguaclara_research) Python package
    - The [`aide_design`](https://github.com/AguaClara/aide_design.git) Python package

# Installation Instructions

## Anaconda & Python

***TODO***: This entire section is misleading - AguaClara's Python packages are installed with the `pip` command, which is set up automatically when Python is installed. Anaconda provides the `conda` command, which is used to set up Python environments - a useful feature, but not what AguaClara team members will need. Hence, it makes no difference whether Anaconda is added to PATH. I'll change this section to reflect `pip` installation. -Oliver

### Mac Users
For Mac users, the process is slightly different. Once you've installed Atom and Anaconda, go to Atom and press `Cmnd + Shift + P`. Type into the search bar "`init`". The result you should click on is `Application: Open Your Init Script`. At this point, an `init.coffee` file will open. You'll want to copy this piece of code into the file:
```
process.env.PATH = ['/Users/kjuan25/anaconda3/bin/', process.env.PATH].join(':')
```

In your file, be sure to replace `/Users/kjuan25/anaconda3/bin/` with the location of your bin file within the Anaconda folder. You can find this by opening Terminal and typing `which python`. You should be sure to omit the `python` after `.../bin/`. Once the code has been pasted into the `init.coffee` file, save the file, close it, and restart Atom.