## For each task that you pick up:

`git checkout V1.0_Master`

This will take you to the master branch.

***

`git checkout -b {{your-first-name}}-{{branch #}} `

This will create a new branch from the master branch. The new branch only exists in your computer. Its local.

Example, if this is my 4th branch on this repository, it will be named `james-4`

***

`git push -u origin {{the new branch you just created}}`

You just pushed the new branch to github. You can see it on the github website.

***

DO YOUR TASK. CODE. MAKE CHANGES. ETC ETC

***

After you're done making changes,

`git add . `

This will add all your changes and makes it ready to commit.
**Please make sure to check which files are being added. Don't add system files like .DS_Store, etc.**
***

`git commit -m "{{a sentence describing what you did in this task}}"`

This will create a commit (aka a software patch} with the description that you add.
Example, `git commit -m "Added a login webpage and new css file for it"`

***

`git push`

This will push the commit to github remote.

***

After you're done pushing all the changes, create a pull request and add 2 reviewers.

***

Other github commands to keep in mind:

`git status` - gives you current status of your repository

`git checkout branchname` - switches you to another branch

`git pull` - pulls latest changes in the current branch you're in

`git update-index --assume-unchanged <file>` - to ignore all the changes you make to a file. Apply this to application.properties
