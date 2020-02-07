## Git

### Step 1 - Git Init

To store a directory under version control you need to create a repository. With Git you initialise a repository in the top-level directory for a project.
Task

As this is a new project, a new repository needs to be created. 

>Use the **_git init_** command to create a repository.

#### ProTip

After initialising a repository, a new hidden subdirectory called _.git_ is created. This subdirectory contains the metadata that Git uses to store it's information. If you're interested in the details then use the command line to explore the contents.

### Step 2

When a directory is part of a repository it is called a _Working Directory._. 
A working directory contains the latest downloaded version from the repository together with any changes that have yet to be committed. As you're working on a project, all changes are made in this working directory.

You can view which files have changed between your working directory and what's been previously committed to the repository using the command 
**git status.**

The output of this command is called the _"working tree status"._

#### Protip

All files are "untracked" by Git until it's been told otherwise. The details of how is covered in the next step.

### Step 3

Git has three areas, 
* a working directory, 
* a staging area and 
* the repository itself. 

_Users move, otherwise referred to as promote, changes from the working directory, to a staging area before committing them into the repository_

One of the key approaches with Git is that commits are **focused**, **small** and **frequent**.

**The staging area** helps to maintain this workflow by allowing you to only promote certain files at a time instead of all the changes in your working directory.

#### Task

>Use the command git add **<file|directory>(name of the file)**
to add hello-world.js to the staging area.

If you make an additional change after adding a file to the staging area then the change will **not** be reflected until you add the file again.

#### Protip

As described, the git status command allows you to view the state of both the working directory and staging area at any point in time.


### Step 4

Once a file has been added to the staging area it needs to be committed to the repository. 

>The command **_git commit -m_** "commit message" moves files from staging to the repository and records the time/date, author and a commit message that can be used to add additional context and reasoning to the changes such as a bug report number.

Only changes added to the staging area will be committed, any files in the working directory that have not been staged will not be included.
Task

>Use **_git commit -m_** "<commit message>" to commit the staged file.

#### Protip

Each commit is assigned a SHA-1 hash which enables you to refer back to the commit in other commands.


### Step 5 - Git Ignore

Sometimes there are particular files or directories you never want to commit, such as local development configuration. To ignore these files you create a .gitignore file in the root of the repository.

>The **_.gitignore_** file allows you to define wildcards for the files you wish to ignore, for example **_*.tmp_** will ignore all files with the extension .tmp.

Any files matching a defined wildcard will not be displayed in a git status output and be ignored when attempting the git add command.

#### Protip

The _.gitignore_ should be committed to the repository to ensure the rules apply across different machines.

#### _Example Gitignore_ 

 > echo '*.tmp' > .gitignore

  >

  > git add .gitignore

  > git commit -m "gitignore file"

[master d7dd87e] gitignore file
 
 1 file changed, 1 insertion(+)
 
 create mode 100644 .gitignore 

