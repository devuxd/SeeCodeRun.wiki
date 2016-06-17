#Working with Git
 VCS philosophy
The reason is that changes are broad and staying behind master makes your code more prone to errors
###Get the latest updates to the repository structure

```console
git pull
```
### Know what you have changed
```fish
git status
```
### get up to speed with another branch
```fish
git pull origin branch_you_want_merge
```
###Resolve conflicts

###Check for current modifications done by you
```sh
git status
```
that one is to see what have you changed in your current workspace

### saving your changes into a new branch
if you decide not to mess with a current branch but want to keep the changes you have done so far
```fish
git checkout -b your_new_branch
```
###saving your credentials locally

```fish
git config credential.helper store
git push your_repository_url
```
for ours "your_repository_url" is https://github.com/tlatoza/SeeCodeRun.git
#References
[1. GitHub Workflow](https://gist.github.com/blackfalcon/8428401)