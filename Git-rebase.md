# Creating a "clean" branch

Suppose we have a branch `develop` and we want to get the commits on our main branch `main` and clean them up in the process. We will do this in two steps, first we will add all the `develop` commits to `main`. Then we will rewrite those commits to make them more useful. Both of these will be achieved using a git rebase command.

### Merging develop onto main

1. First we will checkout the branch we want to update
```bash
git checkout main
```

2.  Now we will rebase onto this branch to "copy" over the commits
```bash
git rebase develop
```
or
```bash
git merge --ff-only develop
```

3. If you look at the log `git log` you should see all these new commits are on main.

### Cleaning up commits

1. Identify what commit we want to start rewriting from. This can be done using the hash, or the syntax `HEAD~2` which means "go two commits back from HEAD. Suppose our commit of intrest we can uniquely identify with the start of the hash `4f598b`

2. Run an interactive rebase.
```bash
git rebase -i 4f598b
```

A text window will pop up that will look something like 
