The `submission` branch should be a branch off of main and mirror it. This branch will be used to submit your assignment and run the full test suite, including hidden tests, on GitHub. Below are step-by-step instructions for creating this branch using both the terminal and the VSCode UI. You should never commit directly onto `submission`. Instead, commit to `main` and then "copy" those commits over to `submission` using a fast-forward merge detailed in the page [[here |]].

## Create a Submission Branch (Using the Terminal)

1. **Open the Repository in VSCode**  
   Ensure your repository is opened in VSCode and contains the `main` branch.

2. **Open a Terminal in VSCode**  
   - Go to the top menu bar and select **View** > **Terminal**, or use the shortcut `Ctrl + ` (Windows/Linux) or `Cmd + ` (Mac).  
   - VSCode will open the terminal panel at the bottom of the screen.
   - **If using Windows**, you will need to switch to **Git Bash**:  
     - Click the dropdown menu in the terminal panel (top-right corner of the terminal window) and select **Git Bash**. If Git Bash is not listed, install [[Git for Windows](https://git-scm.com/downloads)](https://git-scm.com/downloads).  
   - For **macOS and Linux**, the default terminal (`zsh` or `bash`) is typically fine.

3. **Ensure the `main` Branch is Up-to-Date**  
   - Switch to the `main` branch:  
     ```bash
     git checkout main
     ```
   - Pull the latest changes from the remote repository:  
     ```bash
     git pull origin main
     ```

4. **Create the `submission` Branch**  
   - Create a new branch named `submission` that mirrors `main`:  
     ```bash
     git checkout -b submission
     ```

5. **Push the `submission` Branch to the Remote Repository**  
   - Push the new `submission` branch to the remote repository:  
     ```bash
     git push -u origin submission
     ```

## Create a Submission Branch (Using the VSCode UI)

If you prefer not to use the terminal, you can create the `submission` branch using the VSCode UI. Note that this method provides less visibility into what’s happening during the process.

1. **Open the Repository in VSCode**  
   Ensure your repository is opened in VSCode and contains the `main` branch.

2. **Switch to the `main` Branch**  
   - In the bottom-left corner of VSCode, click on the current branch name (e.g., `submission`) to open the branch selection menu.  
   - Select **`main`** to switch to the `main` branch.  
   - If prompted, confirm that you want to switch branches.

3. **Ensure the `main` Branch is Up-to-Date**  
   - In the Source Control view (icon with three connected dots on the left sidebar), click the **"..." menu** at the top.  
   - Select **Pull** to fetch the latest changes from the remote repository.  

4. **Create a New Branch**  
   - Click the **"..." menu** in the Source Control view again.  
   - Select **Branch** > **Create Branch...**.  
   - Enter `submission` as the branch name and confirm.

5. **Push the `submission` Branch to the Remote Repository**  
   - Click the **"..." menu** in the Source Control view.  
   - Select **Push** to upload the new `submission` branch to the remote repository.

## Notes

- The `submission` branch should only be updated using fast-forward merges from `main`. Never commit directly to `submission` to ensure its commit history remains clean.
- To verify that your `submission` branch mirrors `main`, use:  
  ```bash
  git log
  ```
  The commit history should match exactly.