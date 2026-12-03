# Git common operations
Set your default mail and name for git
```
git config --global user.email namehidden002@XXX.de
git config --global user.name "namehidden003"
```

You can also use a credential store to avoid being prompted for authentication every time
```
git config --global credential.helper store
# At the following login (e.g. via git pull --ff-only) credentials will be stored
# Credentials will be stored here: ~/.git-credentials
```
[Where to store my Git personal access token? - Stack Overflow](https://stackoverflow.com/questions/46645843/where-to-store-my-git-personal-access-token)

Clone a remote repository (make sure you added the proxies and, if you’re connecting from the outside, that you’ve got your cookie and token, as explained above. When you are requested for the password, use the token, not your toolchain password!)
```
git clone https://github.developer.XXX.io/XXXVulnerabilityManagement/namehidden004-namehidden001.git
```

Edit files and check which of them have been changed
```
git status
```

Assuming you only changed “namehidden001_score_data.csv”, add it to the files to be committed
```
git add namehidden001_score_data.csv
```

Other “add” options:
```
# stages all changes
git add -A

# stages new files and modifications, without deletions
# (on the current directory and its subdirectories).
git add . 

# stages modifications and deletions, without new files
git add -u

# Remove from the “add” a file
git reset <filename>

```

Locally commit the changes providing a comment:
```
git commit -m 'Updated namehidden001 score data with 2021-01'
```

Push the commit to the remote repository, assuming you are using branch “master”:
```
git push origin master # ‘origin master’ is actually optional
```

If you get an error that the remote repository contains other changes, do the following first. If the changes are not conflicting, it should solve the issue and you can push again:
```
git pull
```

Update (sync) the local repository from remote
```
git pull --ff-only # or also “git pull origin master” if you are using that branch
```

Discard your local and uncommitted changes if any (untracked files are kept):
```
# Checkout retains previously untracked files added to the index
git checkout -- <edited_filename>
git checkout -- . # For all files (to test).
# Or also (to double-check. Don’t use stash, as in that case the status is stored in a stash stack even if you don’t need it).
# Reset throws away the index as well, including previously untracked files added to it
git reset --hard
```

Cancel all untracked files:
```
git clean -n # To check which files would be deleted
git clean -f # To actually delete them
```

Check the differences of changed files
```
# This sets "less -R" as pager with proper formatting. Do only once!
git config --global core.pager "less -R" 
git diff
```

See a list of commits
```
git log
```

Restore a file to a specific commit version (e.g. for namehidden001_score_data.csv)
```
git checkout <COMMIT_ID> -- ~/namehidden004-namehidden001/lookups/namehidden001_score_data.csv
```

Checkout a specific commit (go to “detach” state, to test) and switch back (bring HEAD back to latest commit, also to test)
```
git checkout <commit_hash>
git switch -
```

Compare the changes of a file between two commits:
```
# git diff <commit1> <commit2> <file>

# E.g., compare between a commit and the current version (HEAD)
git diff 0f691906e523482dc49af06995c6198AAAAAAAAA HEAD asset_attribution_domain_external.csv
```

## Using branches
Do not change code in the master branch. Use a dedicated branch and commit+push your changes on there.
```
git pull origin master # Before creating a new branch
git checkout -b new-branch-name # Create a new branch (-b)
git checkout master # Go back to master
git branch # Check current branch
git checkout new-branch-name # Go to the branch
# Change your files, then add them and commit as usual
git push origin branch-name # Push branch to upstream.
# You can see the "Create pull request" message when you log in to the Web UI.
# You can click on it and create the pull request.
# Pull requests will be reviewed and merged with the master branch if everything is fine

# Some more
git branch -d localBranchName # Delete local branch (to test)
git push origin --delete remoteBranchName # Delete remote branch (to test)

```