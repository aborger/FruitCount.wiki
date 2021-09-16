# Instructions on how to use github:
* ```$``` represents entering a command in command prompt (don't include $)
* While entering any command dealing with the repository it needs to be your working directory
* View directories and files with: ```$ dir``` on windows or ```$ cd``` on linux
* Change directory with: ```$ cd <directory to change to>```

## Download and install git
### Windows:
[Click here to install git](https://github.com/git-for-windows/git/releases/download/v2.28.0.windows.1/Git-2.28.0-64-bit.exe)
### Linux:
```
$ sudo apt-get update
$ sudo apt-get install git
```
### After installation:
Check if it worked: ```$ git --version```

## Basic Git Commands
### Fork repository to your own account
Forking allows you to use and change someone else's repository. After you fork it you can edit any file without affecting the original owner. If you make a change you believe the owner should make to the main version then you can make a pull request so they can review your changes.
Press the fork button in the upper right hand corner to fork someone else's repository. 
  
### Clone a repository (this could also be a forked repository)
This will place the repository onto your machine so you can edit it from there.
  1. Press green clone button and copy the url address
  2. ```$ git clone <paste url here>```
  3. You now have a cloned version on your machine
 
### Make a branch
  Whenever you start working on something new make a branch. This way if you mess it up and make it stop working you can just delete the branch and go back.
  
```$ git branch <branch name>```
  
You are now working in the new branch

### Change branches
In order to work on different versions of the program repository you have to switch branches.
```$ git checkout <branch name>```
  
### Commit changes
You will want to commit changes every time you successfully add a new feature or change something important. This way you have a backup saved an you can go back if you happen to mess up.
1. Commit: ```$ git commit -a```
2. It will open up a txt file, enter comments on what you changed
3. Exit the txt editor
    * Windows:
        * Press ':' and then 'wq' and enter
    * Linux:
        * Press 'ctrl + x' then 'y' to save changes
4. If there are new files (untracked files): ```$ git add . ```

Another method can be used to make this process quicker:

1. Make an alias containing commit and add commands: ```$ git config --global alias.ac "commit -am"```
2. Now you can add files and commit with this command ```$ git ac "Commit Message"```
    
### Merge branches
Pretty self explanatory this merges the branches
1. Use checkout to switch to main branch ```$ git checkout master```
2. Merge: ```$ git merge <branch to be merged with master>```
    
### Push to git
Pushing saves your cloned version to your repository on github's cloud and allows you to access your changes from anywhere.
```$ git push```