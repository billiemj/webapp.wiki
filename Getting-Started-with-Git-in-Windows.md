# Getting Started with Git
## Disclaimer
* This is just one of many ways to work with Git. 
* This is not a comprehensive resource. For more information see the book [Pro Git](https://git-scm.com/book/en/v2)

## 1. Download [Git](https://git-scm.com/download/win)
**Tip** You can confirm installation in PowerShell by typing command `git --version`

![](https://user-images.githubusercontent.com/11257976/54649807-b33b0a80-4a79-11e9-85c9-3cc20ac27797.png)
## 2. Create a project folder on your machine
For example, I created folder my-project in my D drive
## 3. Navigate to your folder
**Tip** You can copy and paste the file path from the address bar in File Explorer
 * Left click after the file name
![](https://user-images.githubusercontent.com/11257976/54649156-1d05e500-4a77-11e9-974b-7a1ebbf3dfce.jpg)
* You will now see the complete file path instead of words. Use `ctrl` + `c` to copy the file path
![](https://user-images.githubusercontent.com/11257976/54649424-29d70880-4a78-11e9-8807-4bb4dbaeb1d5.png)
* Open Windows PowerShell, type `cd`, add a space, then use `ctrl` + `v` to paste the file path
* Press `Enter` on the keyboard

![](https://user-images.githubusercontent.com/11257976/54650032-8fc48f80-4a7a-11e9-9403-105583eccbc7.png)
## 4. Clone repository
`git clone https://github.com/billiemj/webapp.git`
## 5. Modify file with your favorite text editor
One of my favorites is [Visual Studio Code](https://code.visualstudio.com/)
## 6. Create a new branch
`git branch your-branch`
## 7. Check out the new branch
`git checkout your-branch`
## 9. Track all files
`git add -A`
## 9. Commit changes
`git commit -am "Message"`
## 10. Push changes to repository
`git push origin your-branch`

