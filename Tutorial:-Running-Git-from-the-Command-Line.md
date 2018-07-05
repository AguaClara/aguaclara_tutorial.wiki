# What is Git?

Git is a free and open source control system used for managing projects through Github.  Every time you push or pull your work through Atom, Atom is running Git commands to facilitate this.

**Note:** This tutorial assumes some knowledge of the basic commands of Github.  To refresh on those, refer to the [Github Basics Tutorial](https://github.com/AguaClara/aguaclara_tutorial/wiki/Tutorial:-GitHub-Basics)

# Why use Git at all?  Why not just use Atom?

Running Git offers a new level of flexibility for managing your repositories in Github.  Where in Atom, you can only push and pull, using Git from the command line offers up many new possible commands to help you manage your project.  Atom also can have many internal errors, so knowing Git allows you to work on your projects even when Atom is not cooperating.

# Installing Git

To install Git, follow the instructions on [this page](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).  For Windows, when installing Git through the installer, it is recommended you select the "Use Git from the Windows Command Prompt" option.  This will allow you to use all git commands through your terminal (CMD, Powershell, Anaconda) rather than having to use Git's personal terminal, Git Bash.



# Using the Command Line

If you are already familiar with using the command prompt, feel free to skip this section.  

The command prompt/terminal is another way of interfacing with your computer, rather than the way you typically would use a computer by clicking different buttons.  While the terminal can be confusing at first, and requires some memorization of some commands, it provides a lot of power for using your computer in different ways.  Knowing how to use the terminal opens a lot of new doors and can ultimately make using your computer much easier and more accessible. 

Note that there are a few terminal options for Windows, such as CMD, Windows Powershell, and the Anaconda Prompt.  This tutorial will use Powershell, as it is most similar to the Mac terminal, and has all the necessary functionality.  However, all the other terminal options should accomplish everything you want, just with slightly different commands.

To open your terminal in Windows, search for "Powershell" in your programs.  On Mac, just search for "Terminal" in your programs.  A prompt like the one below should open up.

Within this prompt, you will run commands by typing them directly into this prompt and hitting "Enter".  The path listed before the where you type is the directory you are currently working in on your computer.  In order to run commands on a specific folder (such as your subteams repository) you will need to navigate to that folder.  The two commands to do this are:
* `ls` (list): Lists all files in the current directory you are in
* `cd` (change directory): changes your directory to the directory listed after cd

For example, say I want to move to the "aguaclara_tutorial" repository to make some git changes.  First I use ls to see what files I can change to: 



I see the github folder, so I use `cd github` to move to that folder.  From there I continue to use these commands until I find the folder I am looking for.



If you ever need to move up one folder, you can use `cd ..` to accomplish this.  If you know the file path of the folder you want, you can also add that directly to move to your desired folder.  For example, I could move directly to the aguaclara_tutorial folder as shown below:

# Using Git in the command line



Assuming you added Git to your command line during installation, you can run any Git command from the command line just by typing `git` adding a space, and writing the command.  For example, to use the simple command `git status`, which compares your local progress to the digital collection of Github, just type "git status" while in the folder you want to check.

Most of what you will be doing with Git is pulling and pushing changes from Github.  To pull, just use the command `git pull`

The process to push your changes is a little more complicated.  



**Note:** This tutorial only covers the basics of using Git.  For the full list of commands, [look here](https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html)







