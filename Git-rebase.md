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

A text window will pop up that will look something like: 
```bash
pick 3ccb16a Add project

# Rebase 0255a18..3ccb16a onto 0255a18 (1 command)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup [-C | -c] <commit> = like "squash" but keep only the previous
#                    commit's log message, unless -C is used, in which case
#                    keep only this commit's message; -c is same as -C but
#                    opens the editor
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
# .       create a merge commit using the original merge commit's
# .       message (or the oneline, if no original merge commit was
# .       specified); use -c <commit> to reword the commit message
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
```
The top will list all commits from one above the starting commit you passed to the rebase command. The word to the left of the commit `pick` in this case indicates what you want to do with the commit.

The options you should stick to for now are:
1. `squash` which means combine this commit with the previous commit. You can chain many `squash`es together.
2. `reword` which allows you to rewrite the commit message. This is implied by a `squash` as well.

Change the words `pick` to what you want to do. If you are squashing, you need to make sure the "bottom" commit is `pick`. So this *would* work:

```bash
pick 3ccb16a Add project
squash 2838fa Commit to squash
```

but this **would not** work
```bash
squash 3ccb16a Add project
squash 2838fa Commit to squash
```

3. To actually run the rebase, save the file you were editing and then close it. Git will run the rebase and tell you if it has any errors. Any reword or squash will open up a new text editor where you can rewrite the commit message. Save and close that editor to continue. The text editor opened is set by the enviroment variable `GIT_EDITOR`. In a terminal window (or git bash on windows) you can change the editor opened with the commend `export GIT_EDITOR=<command to open editor>`.

