## For each task that you pick up:

STEP 1: `git checkout V1.0_Master`

This will take you to the master branch.

***

STEP 2: `git checkout -b {{your-first-name}}-{{branch #}} `

This will create a new branch from the master branch. The new branch only exists in your computer. Its local.

Example, if this is my 4th branch on this repository, it will be named `james-4`

***

STEP 3: `git push -u origin {{the new branch you just created}}`

You just pushed the new branch to github. You can see it on the github website.

***

STEP 4: DO YOUR TASK. CODE. MAKE CHANGES. ETC ETC

***

After you're done making changes,

STEP 5: `git add . `

This will add all your changes and makes it ready to commit.
**Please make sure to check which files are being added. Don't add system files like .DS_Store, etc.**
***

STEP 6: `git commit -m "{{a sentence describing what you did in this task}}"`

This will create a commit (aka a software patch} with the description that you add.
Example, `git commit -m "Added a login webpage and new css file for it"`

***

STEP 7: `git push`

This will push the commit to github remote.

***

STEP 8: After you're done pushing all the changes, create a pull request and add 2 reviewers.

***

If your code review passes, go ahead and merge. 
If your code review fails, go back to **step 4**. DONT CREATE A NEW BRANCH. Just make code changes, and commit+push again. In the same branch/pull request.

***

Other github commands to keep in mind:

`git status` - gives you current status of your repository

`git checkout branchname` - switches you to another branch

`git pull` - pulls latest changes in the current branch you're in

`git update-index --assume-unchanged <file>` - to ignore all the changes you make to a file. Apply this to application.properties
