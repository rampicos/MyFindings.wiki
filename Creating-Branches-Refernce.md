### For a new Person on Project
(if you don't have code base git clone it)
* Pull down the latest version of master from origin
  ```
  git checkout master
  git pull origin master
  ```
* Create a new branch (a copy of your local master)
  ```
  git checkout -b rm-name-of-task (rm states ramkumar murugadoss this to identify who created branch easily, use your own convention if you guys (project) have)
  ```
* Make changes in code base. Save. Commit changes with git
  ```
  git commit -am "description for the commit in detail"
  ```
* Push branch to origin for code review
  ```
  git push origin rm-name-of-task
  ```
* Now get into github and get into project then make the pull request for your branch (this makes your TL to review it easily).
* Once code was approved merge the code into local copy of master.


  ```
  git checkout master
  git pull --rebase
  git checkout rm-name-of-task
  git merge master
  git checkout master
  ```
  ** IF you have more than one commit:
    ```
    git merge rm-name-of-task --squash
    git commit
    ```
  ** ELSE (only one commit) [remember no --squash]
    ```
    git merge rm-name-of-task
    ```
* If you want to add any comments/description to this merge use 
  ```
  git commit --amend
  ```
  And add as many lines into the commit message (you may have the Project management link for the issues you resolved)
  ```
  [PM link of issue1]
  [PM link of issue2]
  .
  .
  .
  ```
  now press esc then :wq and hit enter (same like vi editor)

* Push local master to origin. Be certain it's ready to go!
  ```
  git push origin master
  ```
* Delete your branch from local repository
  ```
  git branch -D rm-name-of-task
  ```
* Delete your branch from github/remote repository
  ```
  git push origin :rm-name-of-task
  ```

