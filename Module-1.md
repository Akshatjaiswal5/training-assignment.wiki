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

Each file is in one of 4 states: 1.**Untracked**: This file git ignores and does not consider part of repository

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

## The .gitignore file

This file contains list of files to be untracked permanently even if git add . is run.

## Diffing

Git has some commands to display changes between different files across branches and commits

```
git diff //displays all unstaged changes
git diff <filename> //displays all unstaged names in a particular file

git diff <branch1> origin/<branch2>	#show diff referenced from second branch
git diff <branch1> <branch2> <filename> #show diff only between specific file
```

## Branching

Git works by having different branches, which can be local or remote, can be worked on by different people on different machines and can be merged and diverged, and interacted with.
![download (1)](https://user-images.githubusercontent.com/68910240/213365236-3c700014-a69a-4e3a-bc45-64594767b3eb.png)

```
git branch <branchname> //creates a new branch
git checkout <branchname> //switches the head to that branch
git checkout -b <branchname> //creates the branch and switches to it
```

**Head** is a reference that points to the current branch and commit that it points to.

### git merge

It merges or consumes the branch into your current branch, combining all the changes and showing if there is conflicts.

```
git merge <otherbranch> //merge 'otherbranch' into your current branch, other branch continues
```



### git rebase

It takes the current branch and appends it to other branch. In my words , it let your branch overtake other branch.

```
git rebase <otherbranch> //takes current branch and append it to  'otherbranch', now your current branch and the otherbranch is on same linear path, but current branch is ahead some commits
```



### git checkout

We can check into a specific commit and see the snapshot of the project at that time, the HEAD get detached at the time and you cannot do any operations in this state.

```
git checkout  <commithash> // switches to that commit
then
git checkout  <branchname> //switches back to branch

```

Instead of using hashes, we can use relative refs:

- Moving upwards one commit at a time with `^` (after detaching HEAD)
- Moving upward a number of times with `~<num>`
- We can travel backwards in time with `HEAD^`

```
Commands:
git branch -f <branchname> <ref> //moves the branch to that ref forcefully
```

## Reversing changes

### git reset

It reverses changes by moving a branch reference backwards in time to an older commit, as if the commit didn't happened.



While resetting works great for local branches on your own machine, its method of "rewriting history" doesn't work for remote branches that others are using.

### git revert

In order to reverse changes and _share_ those reversed changes with others, we need to use **git revert** which creates a new commit.

![download](https://user-images.githubusercontent.com/68910240/213365364-c30c8ec6-ba62-433b-9c58-6faf34aa6dc5.png)

```
Commands:
git reset <ref> //moves the current branch to that ref (similar to branch -f)

git revert <branchname> <ref> //reverse changes to snapshot at the time of ref
```

## Cherrypick

It's a very straightforward way of saying that you would like to copy a series of commits below your current location (`HEAD`).

```
git cherry-pick <commit1> <commit2> <...> //copies those commits and append it to current branch
```

## Logging

git log lists the commits made in that repository in reverse chronological order

```
git log //show commits
git log -p // show diff files
git log -p <path>  // show diff specified files
```

## Merge conflicts

Merge conflicts usually occur when multiple developers work on the same code of a project or when they work with several development branches. Git merge warns the user about these conflicts. Although most merge conflicts resolve automatically, there are cases when git merge cannot resolve an issue.

```

git checkout --ours <file name>  // Accept the local version.
git merge --strategy-option ours //Alternatively, to accept the local version for all conflicting files,
git checkout --theirs <file name> // Accept the remote version
git merge --strategy-option theirs // Accept the remote version for all conflicting files
```

Individual merge conflicts can be solved via a merge tool such VScode:

```
git config merge.tool vscode
git config merge.conflictstyle diff3
git config mergetool.prompt false
```

## Remote

You can clone a remote repository or add a remote origin, after which you will have access to what is called remote branches

```
git clone <url>
git remote add origin <url>
```

Remote branches reflect the state of remote repositories (since you last talked to those remote repositories). They help you understand the difference between your local work and what work is public
Remote branches have the special property that when you check them out, you are put into detached `HEAD` mode. Git does this on purpose because you can't work on these branches directly; you have to work elsewhere and then share your work with the remote



## Interacting with remote branches

### git fetch

It allows us to update these remote repositories to their remote version
git fetch performs two main steps It:

- downloads the commits that the remote has but are missing from our local repository, and...
- updates where our remote branches point (for instance, origin/main)

After fetching those branches you can simply play with it with git merge, git rebase, git cherry-pick etc.

### git pull

It allows us to maintain compatiability with the remote branches. It does two tasks:

- git fetch (downloading and updating our remote branches)
- git merge (merging all the respective remote branches)

### git push

It allows us to do the reverse of git pull, it publishes your changes onto remote branches and remote repository
git push is denied if there is a conflict in file history.
thus firstly we need to pull changes, make them compatible and then push is allowed

## Stashing
The git stash command takes your uncommitted changes (both staged and unstaged), saves them away for later use, and then reverts them from your working copy.
```
git stash //add changes to stash stack
git stash save "message" // Stash a copy of your current changes with message
git stash list //show list of stashed changes
git stash apply stash@{0} //Retrieve Stash
git stash clear //Clear stash list
git stash show -p STASH-NAME //Preview changes that would occur when applying stash
git stash pop STASH-NAME // Apply changes and removes from stash
git stash drop STASH-NAME // Delete a particular saved item
```
## Github & GitLab
GitHub and GitLab are Internet hosting services for software development and version control using Git. There are few small changes between them:
- GitLab is open source while Github is not, It is owned and maintained by Microsoft.
- GitHub allows users to have free private repository but with a maximum of three collaborators, while GitLab also provides free unlimited private repository.
- Github is used for sharing the work in front of the public, while GitLab is a cloud-native application and is highly secure.

## Forking
Fork is a process to copy someone's or others repositories into our's or any account we have access to.
This allows you to make changes to the code without affecting the original repository. Once you have made your changes, you can submit a pull request to the original repository, asking the maintainers to review and merge your changes. This is a common workflow used in open-source development.


## Pull/Merge Requests
Pull requests in Github or Merge requests in GitLab are essentially the same thing, It is a way for this cloud repositories to facilitate collaborative development.
The main branch or any other branch in these cloud repositories are protected from changes via direct pushes, instead the standard way of development is to create a new branch, make changes to it and then request it to be merged onto main branch.
Here is the step by step procedure: 


1. Fork the repository: git clone <url>
2. Create a new branch: git checkout -b my-new-feature
3. Make changes to the codebase
1. Commit the changes: git commit -am 'Add my new feature'
1. Push the changes to your fork: git push origin my-new-feature
1. Submit a pull request to the original repository by navigating to your fork on GitHub and clicking the "Compare & pull request" button.

A merge request will be similar but the commands to be used might be different based on the Git management tool used.