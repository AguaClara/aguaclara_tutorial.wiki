<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [AguaClara Development Installer (Automatic Installation)](#aguaclara-development-installer-automatic-installation)
  - [Installation Instructions](#installation-instructions)
  - [What's being installed?](#whats-being-installed)
- [Manual Installation](#manual-installation)
  - [Using Anaconda Packages in Atom](#using-anaconda-packages-in-atom)
    - [PC Users](#pc-users)
    - [Mac Users](#mac-users)
  - [Installing the `aide_design` Package for AguaClara](#installing-the-aide_design-package-for-aguaclara)
  - [Atom Installation Instructions](#atom-installation-instructions)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

***TODO***: Consider splitting this up into multiple pages. -Oliver
***TODO***: Explain why we need to use these tools, even for teams that usually don't write code.

# AguaClara Development Installer (Automatic Installation)

To simplify the process of installing software tools used in AguaClara, we've created the [AguaClara Development Installers](https://drive.google.com/drive/u/0/folders/1PfAFEBBUGNvUCRtJJgCMDGXJF83TwAzF) for Windows, MacOS, and Linux computers. Follow these instructions to install the software tools:

## Installation Instructions

1. [Download the correct installer](https://drive.google.com/open?id=1PfAFEBBUGNvUCRtJJgCMDGXJF83TwAzF) for your operating system.
    - ***NOTE***: At the time of writing (July 11th, 2018), only the Windows installer has been made. Please check back soon for the MacOS and Linux installers.
2. Extract the folder.
3. Double-click the "DOUBLE-CLICK ME TO INSTALL" file.
4. Follow the instructions in the Command Prompt/Terminal window that appears.
    - ***NOTE***: If you accidentally close out of the window, don't worry - just double-click the "DOUBLE-CLICK ME TO INSTALL" file again. It'll only install what's not yet on your computer.

## What's being installed?

- [Atom](https://github.com/AguaClara/aguaclara_tutorial/wiki/Atom): for writing code.
  - [Sync Settings](https://github.com/AguaClara/aguaclara_tutorial/wiki/Installation#setting-up-atom-for-aguaclara-development): for making your Atom settings and plug-ins ready for AguaClara development.
- [Git](https://github.com/AguaClara/aguaclara_tutorial/wiki/Git-and-Github): for maintaining and uploading your code to github.com.
  - (optional) Disable saving Github username/password on public computers.
- Anaconda: for installing/maintaining your Python and its packages.
  - [Python](https://github.com/AguaClara/aguaclara_tutorial/wiki/Python): for running your code.
  - `pip`: for installing Python packages (collections of code with useful functions)
    - `aguaclara_research` package
    - `aide_design` package

# Manual Installation

If you'd like to install these software tools separately, follow the instructions below:

## Using Anaconda Packages in Atom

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

## Installing the `aide_design` Package for AguaClara
AguaClara has a python package called `aide_design`, which comes with many useful modules including `unit_registry`, `physchem`, `utility`, and `pipedatabase`. The `unit_registry` module allows us to apply units to our calculations, which is talked about later. The `physchem` module comes with many pre-defined functions related to hydraulics, flocculation, and sedimentation to name a few. You can explore all the different functions and inputs along with what they calculate [here](https://github.com/AguaClara/aide_design/blob/master/physchem.py).The `utility` module comes with many functions that do useful things unrelated to the physical/chemical process of water treatment. To explore the different functions available, go [here](https://github.com/AguaClara/aide_design/blob/master/utility.py). Lastly, the `pipedatabase` module contains many functions related to pipe sizing. You can check out the different functions available [here](https://github.com/AguaClara/aide_design/blob/master/pipedatabase.py).

To install the package, simply run `pip install aide_design` in your Command Shell (PC) or Terminal (Mac). To update the package, use `pip install -U no-deps aide_design` or `sudo pip install aide_design --upgrade` if the other did not work.

## Atom Installation Instructions

1. Download the [Atom installer](https://atom.io/).
2. Double-click the downloaded `Atom.exe` file to begin installation. Atom should open up once it's installed.
3. Open Atom settings by going to File > Settings (or Control + Comma).
4. Go to Install and search for `sync-settings`. Click on the blue Install button in the `sync-settings` box.
5. Once it's done installing, click on the Settings button in the `sync-settings` box.
6. Create a new [Github personal access token](https://github.com/settings/tokens/new). You may set the name to anything you'd like, but we recommend that you call it something descriptive, like "AguaClara Atom configuration".
7. Check the "**gist**: Create gists" setting, then click Generate Token. Copy the generated token.
8. In the Atom `sync-settings` settings, paste your generated token in Personal Access Token.
9. Set the Gist Id to `8cb1fed2721e41873e9bcb315c804579`.
    - This synchronizes your Atom settings and plug-ins with the required [AguaClara Atom configuration](https://gist.github.com/ethan92429/8cb1fed2721e41873e9bcb315c804579).
10. Restart Atom. `sync-settings` will do its job in the background. You can check on its progress in File > Settings > Packages.