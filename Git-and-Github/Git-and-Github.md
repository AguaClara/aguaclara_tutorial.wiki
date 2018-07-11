<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Git Terminology](#git-terminology)
  - [Repository](#repository)
  - [Branches and Forks](#branches-and-forks)
  - [Clone](#clone)
  - [Pull](#pull)
  - [Commit](#commit)
  - [Push](#push)
  - [Merge Conflicts](#merge-conflicts)
- [Updating Your Profile](#updating-your-profile)
- [Repositories](#repositories)
  - [Creating a Repository](#creating-a-repository)
  - [Cloning a Repository](#cloning-a-repository)
  - [Watching a Repository](#watching-a-repository)
- [Editing a Wiki](#editing-a-wiki)
- [Creating an Issue](#creating-an-issue)
- [Creating a Project](#creating-a-project)
- [GitHub for Atom](#github-for-atom)
- [How to use GitHub in Atom](#how-to-use-github-in-atom)
  - [Adding a project folder](#adding-a-project-folder)
  - [Navigating branches](#navigating-branches)
  - [Pushing and pulling](#pushing-and-pulling)
  - [Committing](#committing)
- [Using Toggl](#using-toggl)
- [Resolving Merge Conflicts](#resolving-merge-conflicts)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Git Terminology
The purpose of GitHub is to allow multiple people to work on a coding project and maintain consistency. In order to accomplish this Git employs a number of tools such as pull, push, commit, and merge conflicts which are explained below. To aid(e) in this explanation let's imagine that AguaClara is a company which owns a chain of sandwich restaurants.

## Repository
A repository is like a folder in Git. If AguaClara were a restaurant chain, then each individual restaurant would be a repository. You can save many associated files in a repository and give specific users permission to edit the files in the repository. There are a number of repositories on the AguaClara GitHub including this one, aguaclara_tutorial.

## Branches and Forks
A repository can have a number of different branches and forks. These branches allow different people to make edits to the code without disrupting each other. This is sort of like how one chef could be working on a BLT while another scooped ice cream (for the record, an ice cream cone is a sandwich). Then at the end the branches can be merged together. If some of the ice cream melted onto the BLT then there might be a merge conflict which needs to be resolved (this is explained in more detail below). Most research teams will use only a single branch, the master.

## Clone
When you first want to access a repository locally you'll have to clone it. By cloning the repository you make a local copy to which you'll be able to pull updates from online and push your changes to the repository. If pulling and pushing don't make sense yet don't worry, just read the sections below.

P.S. I'm not sure how exactly cloning works in the sandwich analogy, ideas are welcome

## Pull
A pull request takes the most recent version of whatever branch you're in and downloads it onto your computer. Basically the chef double checks the recipe for his sandwich and updates it accordingly. Then from there he can modify the sandwich from the most recent recipe in order to minimize conflicts.

## Commit
Once the chef creates a new sandwich and taste tests it, she'll want to save the recipe so that she can recreate the sandwich. In computer terms, a commit is saving the changes you've made locally, and it's important to commit before pushing any changes to a repository. How could you publish a recipe for others to use if you never write it down, right?

## Push
Now that the chef has written down the recipe, she will want to update the restaurant's recipe. Updating the branch on GitHub is accomplished through a push. Once a push occurs, other chefs will be able to pull request the most updated recipe so they can try the delicious sandwich and modify it themselves.

## Merge Conflicts
Now let's say two chefs were working on changing the recipe for the same sandwich simultaneously. One decides to add cheese to the BLT, while the other doesn't like tomato so he takes that out and puts in avocado instead. When they go to publish the recipe (push), the restaurant manager won't know which recipe to use. This is called a merge conflict. How a merge conflict is resolved is explained in more detail below.

# Updating Your Profile
When you log in to GitHub, click on the icon in the top right. There should be a dropdown which has "Your profile" as one of the first options. Click there and then you'll be able to modify your profile settings. Please fill in your real name so that we will be able to quickly recognize who we're assigning issues to. After that feel free to change your settings however you'd like. Make sure to click the green update profile button at the bottom so the changes are saved.

# Repositories
## Creating a Repository
Creating a repository is simple. We'll do this through the [GitHub Website](https://www.github.com). First go to the [AguaClara Team Page](https://github.com/AguaClara).

![AguaClaraHomePage](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/AguaClaraHome.png)

Now click on the green `New` button, and this will direct you to a repository creation page. Each subteam lead should create a repository with the name of their subteam. Put in a description of what your subteam does and check the create a README box. Now go ahead and click the green `Create repository` button.

![CreateRepository](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/CreateRepo.png)

## Cloning a Repository
Once you've created a repository, you'll want to show your subteam members how to create a copy of it on their computers so that they'll be able to push and pull.
This is done by cloning the repository. Let's all clone the aguaclara_tutorial repository so that you get the hang of it. First go to the [repository](https://github.com/AguaClara/aguaclara_tutorial) and click on the green `Clone or Download` button. Copy the URL shown. Then open Atom and press `Cmnd + Shift + P` on mac, or `Cntrl + Shift + P` and search for `GitHub: Clone`. Paste the URL into the `Clone From` box and put the path to your GitHub folder, e.g. for me it's `Users/Fletch/Documents/GitHub/aguaclara_tutorial`, in the `To directory` box.
[Here](https://knowledge.autodesk.com/community/screencast/cd8c1cb7-511e-45aa-a7b6-7af02b868bd0) is a video demonstrating this.

## Watching a Repository
When you create or join a repository, you'll want to watch it. This means that every time someone posts an issue, you'll be notified of what they said. To make sure you get these notifications, you'll want to make sure you receive email notifications in your profile settings. To watch a repository, simply click the eyeball button at the top of your repository as shown below.

[[/Images/WatchRepo.png|WatchRepository]]

# Editing a Wiki
Once you've created and cloned your repository the wiki will be created automatically. Simply open your repository and click on the `Wiki` button in the top bar and you'll open your wiki. From there you have a few options. You can click `Edit` to modify the current page in the browser or `Clone this wiki locally` so that you'll be able to edit the wiki in a Markdown file in Atom. To create multiple pages just use the `New Page` button.

![TopBarTest](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/GitHubTopBar.png)

# Creating an Issue
Creating an issue is as simple as editing the wiki. Just go to the `Issues` section on the top bar and then click `New issue`. Let's call the first issue for each subteam "Update the wiki". You should put a good enough description of the issue so that anyone could read it and begin working on the problem. Attaching images can help explain the issue better. You can also assign people to the issue and add it to a project (more on that later) on the right side.

![NewIssue](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/NewIssue.png)

# Creating a Project
First go to the `Projects` section of the top bar, then click `Create a project`. Now name your project and add a description. You can change the project template through the dropdown, but for the task map we'll use the blank template.

![TaskMap](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/TaskMap.png)

You can edit the columns to have whatever organization you'd like, but if you're not sure what would work best we'd suggest trying the example above. Once the columns are created, just click `+ Add cards` to search through the issues associated with your subteam's repository and add them to the project board.

# GitHub for Atom
Perhaps the best part of Atom is GitHub integration, which comes installed with Atom. This means there's no extra steps to install Git or GitHub packages! The beauty of GitHub integration is that all of your GitHub actions can be done through a GUI in the Atom IDE, which circumvents the need to install GitHub desktop or learn the tedious Command Shell or Terminal Git commands. To learn more about how to use the GitHub integration, check out the [GitHub Basics Wiki](https://github.com/AguaClara/aguaclara_tutorial/wiki/Tutorial:-GitHub-Basics) within aguaclara_tutorial. This page also has useful information about the different GitHub terminology and how to use GitHub in Atom.

# How to use GitHub in Atom
The wonderful part about Atom is that GitHub is integrated directly into it. The GitHub GUI in Atom makes all of the Git commands easy to use.

## Adding a project folder
Before you can start working on a project, you'll have to add the project folder to Atom. Project folders are the same things as repositories, so every time you add a project folder, you're adding the entire repository to Atom. To add a project forlder, use `Cmnd + Shift + O` or `Cntrl + Shift + O`, and navigate to the repository you wish to work out of. Your project will then appear in a side bar within the Atom interface. Clicking on it enables you to open any file within the repository.

<img src="https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/GitProject.png" height=600>

## Navigating branches
On the bottom right hand corner of Atom, there's a toolbar with many different icons. One of them shows what branch your file is in within a given repository. It should look something like this:

![Branch](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/Branch.png)

Clicking on that icon will being up a window that allows you to switch branches and create a new branch.
![SwitchNewBranch](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/SwitchNewBranch.png)

## Pushing and pulling
On the same toolbar as the branch icon, there's an icon that enables you to push, pull, or fetch. It looks like this:

![PushPullIcon](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/PushPullIcon.png)

Clicking on it will give you a window to push or pull.

![PushPullWindow](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/PushPullWindow.png)

## Committing
To open the GitHub commit GUI, use `Cntrl + Shift + 9`, or find it in `Toggle Git Tab` within `GitHub` under the `Packages` tab in the menu bar. The GUI looks like this:

<img src="https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/GitGUI.png" height=700>

When you save a file that's in one of the repositories your working on using `Save As`, `Cmnd + S`, or `Cntrl + S`, the file name will appear uder the `Unstaged Changes` tab. In order to commit your files, you first have to stage them either using the `Stage All` button or selecting the files you want to stage and staging them using a right click on the file name. Once you've done that, the files will appear under `Staged Changes`.

You won't be able to commit your file until you write your `Commit message`, so make sure you fill it out with detailed info about the changes made to the files. Once you've filled out your message, you can click `Commit`. After committing, you're ready to push!

If you ever want to modify a commit, click `Ammend`, and you can change anything you want about the last commit you made.


# Using Toggl
To use Toggl, first install the plugin for your preferred browser. During installation be sure to enable permissions for github.com. Once Toggl is installed create an account.

![StartTimer](https://github.com/AguaClara/aguaclara_tutorial/wiki/Images/StartTimer.png)

Now if you open a GitHub issue there will be a red `Start timer` button that appears on the right side. You can specify what project the work falls under and add tags. When you're done working simply return to the issue and press stop timer. Now on toggl.com you can look at your dashboard to look at different graphs of how much time you've spent working on each issue.

# Resolving Merge Conflicts
Most of you probably won't have merge conflicts, but if you do they're easy to resolve in Atom. When a merge conflict occurs during a push, Atom will pop up `Use me` buttons like in the picture below, and simply click on the button for the code block you'd like to keep.

![MergeConflict](https://user-images.githubusercontent.com/401128/27737141-6f7ae2f6-5d7d-11e7-9312-87c8611e7328.png)
