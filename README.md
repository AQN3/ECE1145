# ece1145-team2

| Contributors | Role              |
|--------------|-------------------|
| Anh Nguyen   | Recorder          |
| Beryl Sin    | Checker / Monitor |
| Tanvi Verma  | Coordinator       | 

## Pushing to Specific Branches
Use `git push origin source:destination`

## Using Tags
Use `git tag -a <tag-name> <commit reference> -m '<message>'` to tag a commit </br>
Use `git checkout <tag-name>` to see source code from a specific tag

## Git log
Use `git log --no-walk --tags --pretty="%h %d %s" --decorate=full` for a pretty log file of tag history</br>
Append ` > log.log` to the command to updated the `log.log` file</br>

## Creating and Deleting Branches
Use `git checkout -b <branch name>` to create a branch </br>
To view all branches, use `git branch` </br>
To switch to a different branch, use `git checkout <branch name>` </br>
Use `git branch -d <branch name>` to delete a branch </br>
Ensure that you are on a different branch before deleting that branch

## Opening Pull Requests
To initiate a pull request:
</br> 1. Create a branch
</br> 2. Do `git add .` to add all changes under that branch
</br> 3. Do `git commit -m '<description>'`
</br> 4. Do `git push origin <branch name>` </br>
After pushing from a different branch, create a pull request by clicking the link (if PR is not automatically made)
![img.png](md_imgs/img.png)

You can then add a description and assign reviewers
![img2.png](md_imgs/img2.png)

Once approved, you can complete the merge request

> [!NOTE]  
> Would recommend not pushing from the main branch
> 
