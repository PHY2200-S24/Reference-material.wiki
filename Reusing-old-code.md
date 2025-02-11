## Reusing old code

Below are the instructions for how to copy a file from a previous repository to your current repository copied from the 00-02 notebook.

We will be re-using the code we implemented in the `calculator.py` file we wrote last class. This gives us an opportunity to practice using multiple git remotes in our repository. The plan is as follows:

1. Add our repository from last week as a remote to this repository. This will allow us so access everything in that repository.
1. `checkout` the final version of the `calculator.py` file we wrote last week. This will add it to our current repository.

**Important**: If you are using windows, you have to run all of your commands in a `Git bash` terminal. See [here](https://github.com/PHY2200-S24/Reference-material/wiki/Creating-a-submission-branch) for example instructions on opening a terminal.


### Add a new remote

A **remote** is a URL that points to another copy of your repository (or a completely different repository), typically hosted on a remote server like GitHub. By adding a remote, you can fetch and pull changes from that repository. To add a new remote, use the following command:

```bash
git remote add <name> <url/file path to local repository>
```

For now, we will give the remote the name `00-01-python`. You will need to go to GitHub and find your repository from last week to get the URL, but it should look something like `https://github.com/PHY2200-S24/00-01-python-username.git`. For me, the complete command would look be:

```bash
git remote add 00-01-python https://github.com/PHY2200-S24/00-01-python-anthoak13.git
```

After adding the remote, you can fetch the old repository to download it:

```bash
git fetch 00-01-python
```

This will download the remote repository without merging them into your current branch.

### Checkout the `calculator.py` file

Once you have fetched the repository, you can checkout the `calculator.py` file from the remote repository (technically, you are checking out the file from your local copy of the remote repository) and add it to your current repository:

```bash
git checkout 00-01-python/main -- calculator.py
```

This command checks out the `calculator.py` file from the `main` branch of the `00-01-python` remote and adds it to your current branch. Now you can use the code from the previous class in this notebook. Notice it adds the file to the `Staged Changes`. We will want to commit this version of the file before continuing.

**Add a commit with this file and push it to GitHub**. Make sure the `test_calculator_loaded` test is passing before committing and pushing. 