# Getting Started with Git

First Draft. Do not use

## 1. Download [Git](https://git-scm.com/download/win)
**Tip** You can confirm installation in PowerShell by typing command `git --version`

![](https://user-images.githubusercontent.com/11257976/54649807-b33b0a80-4a79-11e9-85c9-3cc20ac27797.png)
## 2. Create a project folder on your machine
For example, I created folder my-project in my D drive
## 3. Navigate to your folder
**Tip** You can copy and paste the file path from the address bar in File Explorer
 * Left click after the file name
![](https://user-images.githubusercontent.com/11257976/54649156-1d05e500-4a77-11e9-974b-7a1ebbf3dfce.jpg)
* You will now see the file path instead of words. Use `ctrl` + `c` to copy the file path
![](https://user-images.githubusercontent.com/11257976/54649424-29d70880-4a78-11e9-8807-4bb4dbaeb1d5.png)
* Open Windows PowerShell, type `cd`, add a space, then use `ctrl` + `v` to paste the file path
* Press `Enter` on keyboard

![](https://user-images.githubusercontent.com/11257976/54650032-8fc48f80-4a7a-11e9-9403-105583eccbc7.png)
## 4. Clone repository
`git clone https://github.com/billiemj/webapp.git`
## 5. Modify file with favorite text editor
One of my favorites is [Visual Studio Code](https://code.visualstudio.com/)
## 6. Confirm the receiving branch
Execute `git status` to ensure that `HEAD` is pointing to the correct merge-receiving branch. If needed, execute `git checkout <receiving>` to switch to the receiving branch. In our case, we will execute `git checkout master`.
## 7. Fetch latest remote commits
Make sure the receiving branch and the merging branch are up-to-date with the latest remote changes. Execute `git fetch` to pull the latest remote commits. Once the fetch is completed ensure the `master` branch has the latest updates by executing `git pull`.
## 8. Merge
Once the previously discussed "preparing to merge" steps have been taken a merge can be initiated by executing `git merge <branch name>` where `<branch name>` is the name of the branch that will be merged into the receiving branch.

