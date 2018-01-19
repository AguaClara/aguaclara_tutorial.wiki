<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Setting Up Atom for AguaClara Development](#setting-up-atom-for-aguaclara-development)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

![Atom Logo](http://www.prototypingwithframer.com/wp-content/uploads/2015/07/atom-logo.jpg)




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
