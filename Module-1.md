# Git and Github

## Configuration - Git config
It is a configuration file that holds basic settings such as username, email, defaults etc.
There are 3 type of config files:
1. System: usr/local/git/etc/gitconfig
2. Global: $home/.gitconfig
3. Local: .git/config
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


