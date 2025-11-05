links: [[Computing, databases]]


# Resolve merges

## How to Resolve Merge Conflicts in Git?

There are a few steps that could reduce the steps needed to resolve merge conflicts in Git.

1.  The easiest way to resolve a conflicted file is to open it and make any necessary changes
2.  After editing the file, we can use the **git add a** command to stage the new merged content
3.  The final step is to create a new commit with the help of the **git commit** command
4.  Git will create a new merge commit to finalize the merge

Let us now look into the Git commands that may play a significant role in resolving conflicts.

## **Git Commands to Resolve Conflicts**

### 1. git log --merge 

The git log --merge command helps to produce the list of commits that are causing the conflict

### 2. git diff 

The git diff command helps to identify the differences between the states repositories or files

### 3. git checkout 

The git checkout command is used to undo the changes made to the file, or for changing branches

### 4. git reset --mixed 

The git reset --mixed command is used to undo changes to the working directory and staging area

### 5. git merge --abort

The git merge --abort command helps in exiting the merge process and returning back to the state before the merging began

### 6. git reset

The git reset command is used at the time of merge conflict to reset the conflicted files to their original state