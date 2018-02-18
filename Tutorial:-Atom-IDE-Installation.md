<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Using Anaconda Packages in Atom](#using-anaconda-packages-in-atom)
  - [PC Users](#pc-users)
  - [Mac Users](#mac-users)
- [Installing the `aide_design` Package for AguaClara](#installing-the-aide_design-package-for-aguaclara)
- [Setting Up Atom for AguaClara Development](#setting-up-atom-for-aguaclara-development)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![Atom Logo](http://www.prototypingwithframer.com/wp-content/uploads/2015/07/atom-logo.jpg)

# Using Anaconda Packages in Atom
In order to take advantage to some amazing Python packages that Anaconda provides, we'll have to do some manipulation for Atom to detect and use these great packages.

## PC Users
For Windows users, the best results come from a clean installation of Anaconda. You can find directions to uninstall [here](https://stackoverflow.com/questions/29337928/how-to-remove-anaconda-from-windows-completely). Once you've uninstalled your old Anaconda, make sure to download the latest version of Anaconda3 [here](https://www.anaconda.com/download/). When you run the installation this time around you'll need to check off the box that says "`Add Anaconda to my PATH environment variable`".

![AnacondaWindowsInstall](https://user-images.githubusercontent.com/8585379/34488291-e6dc3a74-efa5-11e7-9559-3b046d3afd2a.png)

***(Note: The image is for Anaconda2, but we'll always use Anaconda3. You should still get this option for Anaconda3)***

## Mac Users
For Mac users, the process is slightly different. Once you've installed Atom and Anaconda, go to Atom and press `Cmnd + Shift + P`. Type into the search bar "`init`". The result you should click on is `Application: Open Your Init Script`. At this point, an `init.coffee` file will open. You'll want to copy this piece of code into the file:
```
process.env.PATH = ['/Users/kjuan25/anaconda3/bin/', process.env.PATH].join(':')
```

In your file, be sure to replace `/Users/kjuan25/anaconda3/bin/` with the location of your bin file within the Anaconda folder. You can find this by opening Terminal and typing `which python`. You should be sure to omit the `python` after `.../bin/`. Once the code has been pasted into the `init.coffee` file, save the file, close it, and restart Atom.

# Installing the `aide_design` Package for AguaClara
AguaClara has a python package called `aide_design`, which comes with many useful modules including `unit_registry`, `physchem`, `utility`, and `pipedatabase`. The `unit_registry` module allows us to apply units to our calculations, which is talked about later. The `physchem` module comes with many pre-defined functions related to hydraulics, flocculation, and sedimentation to name a few. You can explore all the different functions and inputs along with what they calculate [here](https://github.com/AguaClara/aide_design/blob/master/physchem.py).The `utility` module comes with many functions that do useful things unrelated to the physical/chemical process of water treatment. To explore the different functions available, go [here](https://github.com/AguaClara/aide_design/blob/master/utility.py). Lastly, the `pipedatabase` module contains many functions related to pipe sizing. You can check out the different functions available [here](https://github.com/AguaClara/aide_design/blob/master/pipedatabase.py).

To install the package, simply run `pip install aide_design` in your Command Shell (PC) or Terminal (Mac). To update the package, use `pip install -U no-deps aide_design` or `sudo pip install aide_design --upgrade` if the other did not work.

# Setting Up Atom for AguaClara Development
Below are the steps for installing atom and syncing your settings/ package list
with the most recent AguaClara Atom configuration.
1. Download [Atom here](https://atom.io/) and follow the installer instructions
2. Install the sync-settings plugin by following the installation and the first
three steps of the setup section of the [sync-settings
readme](https://atom.io/packages/sync-settings). (Note you can install either
through the command line OR through Atom directly.)
3. We will use the `Sync Settings: Fork` command in Atom to sync your Atom
settings to the official settings for AguaClara. To run a command in Atom, open
the command palette by pressing `Cmnd + Shift + P` on mac, or `Cntrl + Shift + P`
on Windows, and search for the `Sync Settings: Fork` command. Atom should prompt
for a Gist ID. This ID will point to the [AguaClara Atom Settings
Gist](https://gist.github.com/ethan92429/8cb1fed2721e41873e9bcb315c804579).
Enter `8cb1fed2721e41873e9bcb315c804579` for the Gist ID.
4. Now sync-settings should pop up a few messages about the progress of
installing the new settings and the required packages. The packages commonly
don't install until you restart Atom, so go ahead and do that until you see
messages about the various packages install.
