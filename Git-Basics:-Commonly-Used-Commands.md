## To Create a New Repository
Create a new directory, and inside, run below command to create a new git repository.

`$ git init`


## To Checkout a Repository
Create a working copy of a local repository by running the below command.

`$ git clone /path/to/repository`

When using a remote server, the command will be as follows.

`$ git clone username@host:/path/to/repository`

## Workflow
Local repository consists of three "trees" maintained by git. The first one is the **Working Directory** which holds the actual files. The second one is the **Index** which acts as a staging area. Finally, the **HEAD** points to the last commit you've made.

## Add and Commit
Propose changes (add it to the Index) using below command.

`$ git add <filename>`

`$ git add *`

Commit these changes by running the below command.

`$ git commit -m "comment"`

Now the file is committed to the HEAD, but not in the remote repository yet.

## Pushing Changes
The changes are now in the HEAD of the local working copy. To send those changes to the remote repository, execute below command.

`$ git push origin master`

Change _master_ to the desired branch to push the changes to it.

If an existing repository has not been cloned yet and it is desired to connect the repository to a remote server, run below command.

`$ git remote add origin <server>`

Now, it is possible to push the changes to the selected remote server.

## Branching

Branches are used to develop features isolated from each other. The master branch is the "default" branch when a repository is created.

Use other branches for development and merge them back to the master branch upon completion.

Create a new branch named "xyz" and switch to it using below command.

`$ git checkout -b xyz`

Switch back to master using below command.

`$ git checkout master`

And delete the branch again with below command.

`$ git branch -d xyz`

A branch is not available to others unless it is pushed to the remote repository.

`$ git push origin <branch>`

## Update and Merge

To update the local repository to the newest commit, execute below command in the working directory to fetch and merge remote changes.

`$ git pull`

To merge another branch into the active branch (e.g. master), use below command.

`$ git merge <branch>`

In both cases git tries to auto-merge changes. Unfortunately, this is not always possible and results in conflicts. 
To merge those conflicts, edit the files shown by git manually. 

After changing, mark them as merged with below command.

`$ git add <filename>`

Before merging changes, preview them by using below command.

`$ git diff <source_branch> <target_branch>`