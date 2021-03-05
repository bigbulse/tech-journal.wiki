# What is Git?
Git is software for tracking changes in any set of files, usually used for coordinating work among programmers collaboratively developing source code during software development.

## Using git on Ubutunu
### Installing
`sudo apt get install git`

### using git
Begin by cloning an existing repository (essentially downloading it to your machine)
`git clone https://github/username/repository`

Now add your github  account to the git configuration file

`git config --global user.email YOUR_EMAIL`

`git config --global user.name YOUR_USERNAME`

Now `cd` into the repository 

> You an use `ls` or `tree` (if installed) to view the file and sub-directories

Now you're free to add files or make new directories at will. When you're ready to push the updated version of the repository to github, do the following:

`git add .`

`git commit -m "YOUR MESSAGE HERE"`

`git push`

## Using git on Windows
Start [git for windows](https://gitforwindows.org/)

Now launch the git terminal you just installed

Begin by cloning an existing repository (essentially downloading it to your machine)
`git clone https://github/username/repository`

Now add your github  account to the git configuration file

`git config --global user.email YOUR_EMAIL`

`git config --global user.name YOUR_USERNAME`

Now `cd` into the repository 

> You an use `ls` or `tree` (if installed) to view the file and sub-directories

Now you're free to add files or make new directories at will. When you're ready to push the updated version of the repository to github, do the following:

`git add .`

`git commit -m "YOUR MESSAGE HERE"`

`git push`





