### List, edit (local or global) configuration, for example, configure to ignore the NTFS naming issue in Windows
```
git config --list
git config --edit [--local/--global]
git config --global core.protectNTFS=false
```

### List all branches and rename the current local branch
```
git branch
git branch -m newBranchName
```

### Clone a project from GitHub
```
git clone git@github.com:orgName/repoName.git
```

### Create a new branch from the default current (or another) branch and switch to it.
```
git checkout -b newBranchName [anotherBranchName]
```

### Check out one file (or more)
```
git checkout path/to/the/file1 [path/to/the/file2]
```

### Check out one file (or more) from the main branch instead of using the current branch
```
git checkout origin/main -- path/to/the/file1 [path/to/the/file2]
```

### Check out to a specific commit, and go back (or save it to a new branch)
```
git checkout theCommitHash
git checkout thePreviousBranch
[git switch -c newBranch]
```

### Display entire history of the file change
```
git log --follow -p -- path/to/file
```

### Show the particular commit by id
```
git show theCommitId [--no-patch]
```

### Commit all changes or just some files
```
git add . 
git add path/to/the/file1 path/to/the/file2 
git commit -m "commit message"
```
Use the following one for all
```
git commit -a -m "commit message"
```

### Show the difference between current un-committed (from the staged or check for whitespace)
```
git diff [--staged] [--check]
```
### Show the difference between two branches (for a particular path)
```
git diff branch1 branch2 [path]
```
### Show the difference between current and different commits
```
git diff HEAD[~1/2...]
git diff HEAD[^/^^...]
```

### Keep the change without commit and go back to the clean branch. List/show all stashed changes, or apply/drop a particular stash entry
```
git stash [push] [-m message]
git stash list/show [entry#]
git stash apply/drop [entry#]
```

### Restore the previous state by undoing the commit of a file or all commits under the path
```
git restore --staged filename
git restore --staged path
```

### Discard uncommitted changes (or restore to the particular revision)
```
git restore [--source commit#] filename
```

### Fetch, merge branches
```
git fetch branchName
git merge

# for conflict in a file in the current (eg. dev) with another branch (eg. main)
git fetch origin
git merge origin/main

git checkout --theirs -- theFileName
git add theFileName
git commit
```

### Merge code from the branch under a specific folder
```
git checkout --patch origin/[branchName] folderName
```

### Reset the current local branch to be same to the remote branch
```
git fetch origin [branchName]
git reset --hard [origin/branchName]
```

### Check who last modified (lines of) code in a file (with email)
```
git blame [-e] [-L startLine,endLine] path/to/filename
git blame [-e] [-L startLine,+/-numberOfLine] path/to/filename
```


### Test SSH connection
```
ssh -T git@github.com
```