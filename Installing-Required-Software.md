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

## Atom & Sync Settings

1. Download the [Atom installer](https://atom.io/).
2. Double-click the downloaded `Atom.exe` file to begin installation. Atom should open up once it's installed.
3. Open Atom settings by going to File > Settings (or Control + Comma).
4. Go to Install and search for `sync-settings`. Click on the blue Install button in the `sync-settings` box.
5. Once it's done installing, click on the Settings button in the `sync-settings` box.
6. Create a new [Github personal access token](https://github.com/settings/tokens/new). You may set the name to anything you'd like, but we recommend that you call it something descriptive, like "aguaclara-atom-configuration".
7. Check the "**gist**: Create gists" permission, then click Generate Token. Copy the generated token.
8. In the Atom `sync-settings` settings, paste your generated token in Personal Access Token.
9. Set the Gist Id to `8cb1fed2721e41873e9bcb315c804579`.
    - This synchronizes your Atom settings and plug-ins with the required [AguaClara Atom configuration](https://gist.github.com/ethan92429/8cb1fed2721e41873e9bcb315c804579).
10. Restart Atom. `sync-settings` will do its job in the background. You can check on its progress in File > Settings > Packages.

## Git

1. [Download Git](https://git-scm.com/downloads) for your operating system and run the installer.
2. When the installer asks which text editor you would like to use with Git(the default is Vim), select Nano instead. While powerful, Vim is difficult to use and not necessary for Git.
    - Aside from this, you can just click Next through the entire installation.
3. After the installation is complete, open your operating system's command line:
    - MacOS/Linux: **Terminal**
    - Windows: **PowerShell** or **Command Prompt**
4. Run the two following commands with your name and Cornell email, carefully observing spaces and punctuation:
    - `git config --global user.name "Firstname Lastname"`
    - `git config --global user.email "NetID@cornell.edu"`
        - The quotation marks are important! For example, the command should say something like `git config --global user.name "Monroe Weber-Shirk"`.

## Anaconda & Python

***TODO***: This entire section is misleading - AguaClara's Python packages are installed with the `pip` command, which is set up automatically when Python is installed. Anaconda provides the `conda` command, which is used to set up Python environments - a useful feature, but not what AguaClara team members will need. Hence, it makes no difference whether Anaconda is added to PATH. I'll change this section to reflect `pip` installation. -Oliver

In order to take advantage to some amazing Python packages that Anaconda provides, we'll have to do some manipulation for Atom to detect and use these great packages.

### PC Users
For Windows users, the best results come from a clean installation of Anaconda. You can find directions to uninstall [here](https://stackoverflow.com/questions/29337928/how-to-remove-anaconda-from-windows-completely). Once you've uninstalled your old Anaconda, make sure to download the latest version of Anaconda3 [here](https://www.anaconda.com/download/). When you run the installation this time around you'll need to check the box that says "`Add Anaconda to my PATH environment variable`".

![AnacondaWindowsInstall](https://user-images.githubusercontent.com/8585379/34488291-e6dc3a74-efa5-11e7-9559-3b046d3afd2a.png)

***(Note: The image is for Anaconda2, but we'll always use Anaconda3. You should still get this option for Anaconda3)***

### Mac Users
For Mac users, the process is slightly different. Once you've installed Atom and Anaconda, go to Atom and press `Cmnd + Shift + P`. Type into the search bar "`init`". The result you should click on is `Application: Open Your Init Script`. At this point, an `init.coffee` file will open. You'll want to copy this piece of code into the file:
```
process.env.PATH = ['/Users/kjuan25/anaconda3/bin/', process.env.PATH].join(':')
```

In your file, be sure to replace `/Users/kjuan25/anaconda3/bin/` with the location of your bin file within the Anaconda folder. You can find this by opening Terminal and typing `which python`. You should be sure to omit the `python` after `.../bin/`. Once the code has been pasted into the `init.coffee` file, save the file, close it, and restart Atom.

## `pip` Packages

1. Open your operating system's command line, as you did when [installing Git](https://github.com/AguaClara/aguaclara_tutorial/wiki/Installing-Required-Software#git).
2. Run the following command, carefully observing spaces and punctuation:
    - `pip install aguaclara_research aide_design --user

***TODO***: Put this elsewhere in the tutorial. -Oliver

AguaClara has a python package called `aide_design`, which comes with many useful modules including `unit_registry`, `physchem`, `utility`, and `pipedatabase`. The `unit_registry` module allows us to apply units to our calculations, which is talked about later. The `physchem` module comes with many pre-defined functions related to hydraulics, flocculation, and sedimentation to name a few. You can explore all the different functions and inputs along with what they calculate [here](https://github.com/AguaClara/aide_design/blob/master/physchem.py).The `utility` module comes with many functions that do useful things unrelated to the physical/chemical process of water treatment. To explore the different functions available, go [here](https://github.com/AguaClara/aide_design/blob/master/utility.py). Lastly, the `pipedatabase` module contains many functions related to pipe sizing. You can check out the different functions available [here](https://github.com/AguaClara/aide_design/blob/master/pipedatabase.py).