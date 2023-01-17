# Git and Github

## Configuration - Git config
It is a configuration file that holds basic settings such as username, email, defaults etc.
There are 3 type of config files:
1. **System**: usr/local/git/etc/gitconfig
2. **Global**: $home/.gitconfig
3. **Local**: .git/config
Priority is given to the most local file.
Commands:
```
git config --list //lists all git variables
git config --list --system/--global/--local  //list all variables in specific file
git config <key> <value> //set 'key' variable to 'value' in local file, if no local file is there, throws error.
git config --system/--global/--local <key> <value> //set variable in specific file if present
```
Note:
- some common variables are user.name, user.email, init.defaultbranch
- There can be custom variables present in git configs too
- There are some specific variables in specific level of configs and some common ones too.

## Repository
A Git repository is simply a database containing all the information needed to retain and manage the revisions and history of a project.
All of this repository data is stored at the root of your working directory in a hidden subdirectory named .git.
Commands:
```
git clone <url> //copies a remote repository into your machine
git init // creates a new empty repository
```
## Commit
A commit is a snapshot of a project. Each commit must have a commit message.

## Stages of a file
Each file is in one of 4 states:
1.**Untracked**: This file git ignores and does not consider part of repository
- Every newly created file/ renamed file is untracked by default
```
git add <filename>
``
this command adds this file to 'tracked' status.

2.**Tracked**: This file is now tracked for changes
- Now you can edit/add files

3.**Modified**: Any edited file is in modified stage
```
git add <filename>
``
This command adds the file to the staging area.

4.**Staged**
The Staging area is a buffer zone. Files must be added to the staging area for the next step of commit.
Now you can commit the file and it will be placed in Tracked state again.
This is the loop that it works within.

- Some other commands:
```
git restore --staged <filename>  //removes files from staging area

git rm --cached <filename>
git commit -m "<Message>"  //removes the file from tracking, does not delete it from your machine, but will be deleted from other machines when they pull.

```
![18333fig0201-tn](https://user-images.githubusercontent.com/68910240/212826672-9fbcd6bd-38ca-4253-b75e-346b09c54955.png)

## .gitignore
This file contains list of files to be untracked permanently even if git add . is run.

## diffing
Git has some commands to display changes between different files across branches and commits
```
git diff //displays all unstaged changes
git diff <filename> //displays all unstaged names in a particular file

git diff <branch1> origin/<branch2>	#show diff referenced from second branch
git diff <branch1> <branch2> <filename> #show diff only between specific file
```
## branching
Git works by having different branches, which can be local or remote, can be worked on by different people on different machines and can be merged and diverged, and interacted with.

### How to create a branch
  All repos start with initial branch which is usually master or main
  Branches can be of two types: Local and Remote
  You can create a branch using:
```
git branch <branchname>
```
