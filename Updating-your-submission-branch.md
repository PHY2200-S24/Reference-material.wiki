As a general rule, you should avoid committing directly on your submission branch. Instead, this branch should reflect the current state of your `main` branch, and be updated to reflect `main` only when want to run the full test suite (including hidden tests) on GitHub. Or when you want to submit your assignment!

As a result, to update the `submission` branch we will be doing what is called a [fast-forward](https://git-scm.com/docs/git-merge#_fast_forward_merge) merge. A fast-forward merge will "copy" the commits from your main branch and apply them to the submission branch, but will only work if there aren't any extra commits on `submission`.

This process is analogous to updating a feature branch from `main` before submitting a PR if you have ever worked with the [feature branch git workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) before. 

## Merge with VSCode (using the terminal)
This is my recommended way, you have tighter control over how exactly the `submission` branch is updated.

1. **Open the Repository in VSCode**  
   Ensure your repository is opened in VSCode and that both the `main` and `submission` branches are present.

1. **Open a Terminal in VSCode**
   - Go to the top menu bar and select **View** > **Terminal**, or use the shortcut `Ctrl + ` (Windows/Linux) or `Cmd + ` (Mac).  
   - VSCode will open the terminal panel at the bottom of the screen.
   - **If using Windows** you will have to change the terminal to **Git Bash**. Click the dropdown menu in the terminal panel (top-right corner of the terminal window) and select **Git Bash** (see image below).

![image](https://github.com/user-attachments/assets/f7eea562-3805-4ff2-8cad-165bb82ce699)

3. **Switch to the `main` Branch**  
   - In the terminal run `git checkout main`

3. **Update the `main` Branch**  
   - In the terminal run `git pull origin main` to fetch the latest changes from the remote repository.

4. **Switch to the `submission` Branch**  
   - In the terminal run `git checkout submission` to switch to the `submission` branch.

5. **Start the Merge**  
   - In the terminal run `git merge --ff-only main` to start the merge
   - If successful, you will see a message confirming the branch was updated.
   - If the merge fails, it means the submission branch has additional commits that prevent a fast-forward. In this case, let me know and we can sort it out fairly quickly together but I'll have to look at your local git log.

6. **Push the Updated `submission` Branch**
   - In the terminal run `git push origin submission` to push the updated submission branch to the remote repository. 


## Merge with VSCode (using UI)

In VSCode using the UI there is not, to my knowledge, a way to ensure a fast-forward merge is always done. That makes this option a little more dangerous.


1. **Open the Repository in VSCode**  
   Ensure your repository is opened in VSCode and that both the `main` and `submission` branches are present.

2. **Switch to the `main` Branch**  
   - In the bottom-left corner of VSCode, click on the current branch name (e.g., `submission`) to open the branch selection menu.  
   - Select **`main`** to switch to the `main` branch.  
   - If prompted, confirm that you want to switch branches.

3. **Update the `main` Branch**  
   - In the Source Control view (icon with three connected dots on the left sidebar), click the **"..." menu** at the top.  
   - Select **Pull** to fetch the latest changes from the remote repository.  
   - Wait for the operation to complete. If there are updates, you will see them applied to your local `main` branch.

4. **Switch to the `submission` Branch**  
   - Once the `main` branch is updated, repeat Step 2, but this time select **`submission`** to switch to the `submission` branch.  

5. **Start the Merge**  
   - In the Source Control view, click the **"..." menu** again.  
   - Select **Merge Branch...**  
   - A list of available branches will appear. Select **`main`** as the branch to merge into `submission`.  
   - VSCode will attempt to merge `main` into `submission`. 

6. **Verification**: To confirm the `submission` branch has been successfully updated, check the commit history:
  - In the Source Control view, click the little clock icon (Git: View history)
  - Ensure that the latest commits in `submission` match those in `main`. If a successful fast-forward merge was completed, then there should be a linear commit log (in other words, you will not see a merge commit).

Your log should look like this: 

![image](https://github.com/user-attachments/assets/3e873166-e942-4404-8d6c-fe40880f3f69)

**not** like this:

![image](https://github.com/user-attachments/assets/1d0d2bd9-7e1a-4402-904a-c776f2f6140a)


6. **Push the Updated `submission` Branch**  
   - After the merge, go back to the **"..." menu** in the Source Control view.  
   - Select **Push** to upload the updated `submission` branch to the remote repository.




