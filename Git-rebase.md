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

