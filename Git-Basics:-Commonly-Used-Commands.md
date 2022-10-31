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