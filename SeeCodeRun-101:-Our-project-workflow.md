#Define issues
In Github, we create an issue with suggested changes.
#Create a branch for the issue
Make sure your local repository is up to date
```shell
git pull
git pull master
```
In this case, your reference branch (the branch you are pushing to).
Now, we create the branch:
```shell
git checkout -b issueXXX
```
Then, we check what have modified:
```shell
git status
```
Now, we add the files we care about(in this case, all of them):
```shell
git add --all
```
Then, we log and create a checkpoint with those changes:
```shell
git commit -m "explanation of the changes"
```

Finally, we send those changes to the server:
```shell
git push origin issueXXX
```
#Open a pull request
In GitHub, got to the pull requests tab and add a new pull request.
The reference branch is the base and you compare with yours.
#Code reviews and Merge
Once peers have reviewed your code and suggested changes have been performed, then your code will be merged into the reference branch.

