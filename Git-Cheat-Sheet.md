# Pushing changes

```git add -A``` Tracks all files

```git commit -am "Message"``` Commit changes

```git push origin master``` Push changes to the repository

# Pulling 

Grabs online updates and merges them with your local work

```git pull remotename branchname``` Example pull request ```git pull https://github.com/billiemj/webapp.git readme-billie```

# Branches

```git branch``` Lists branches

```git branch [branch-name]``` Creates a new branch at the current commit

```git checkout``` switch branch

## Merge Branches

See [Git Merge | Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials/using-branches/git-merge)

### Confirm the receiving branch

Execute `git status` to ensure that `HEAD` is pointing to the correct merge-receiving branch. If needed, execute `git checkout <receiving>` to switch to the receiving branch. In our case, we will execute `git checkout master`.

### Fetch latest remote commits

Make sure the receiving branch and the merging branch are up-to-date with the latest remote changes. Execute `git fetch` to pull the latest remote commits. Once the fetch is completed ensure the `master` branch has the latest updates by executing `git pull`.

### Merging

Once the previously discussed "preparing to merge" steps have been taken a merge can be initiated by executing `git merge <branch name>` where `<branch name>` is the name of the branch that will be merged into the receiving branch.

# Forking Repo

* See [Forking a GitHub Repository](https://www.youtube.com/watch?v=f5grYMXbAV0)
* See [Copying a GitHub Repository to Your Local Computer](https://www.youtube.com/watch?v=O72FWNeO-xY&list=PL5-da3qGB5IBLMp7LtN8Nc3Efd4hJq0kD&index=8&t=0s)
* See [Committing Changes in Git and Pushing to a GitHub Repository](https://www.youtube.com/watch?v=ruieT3Nkg2M&list=PL5-da3qGB5IBLMp7LtN8Nc3Efd4hJq0kD&index=8)

### Fork Remote Branch

From the desired repository on GitHub, select the `Fork` button. This creates a copy of the repository into your GitHub (online) account. Once you fork a repo, it does not automatically stay in sync with the original, upstream reposiotry (i.e., forked from label)

### Copy Fork Locally

1. From the desired repository on GitHub, select the `Clone or Download` button to access the URL for the repository. Copy the link to the desktop. 
2. Using the terminal or command prompmt navigate (i.e., change direcotires) to the desired location you want your forked repo to be stored locally. You do not need to create a parent direcory as it will be created for you automatically. 
3. Type `git clone` and the URL you copied earlier and press the enter/return key. Your forked repository should now be stored locally on your machine. 

### Sync Local Fork

1. Using `git status` should tell you what changes have been made to the local repository. Type `git add` + the name of the file you want to sync/update and press the enter/submit button. 
2. Type `git commit -m "text goes here"` and add a message about the commit.
3. Type `git push origin master` to push/upload your changes back to the forked repository
