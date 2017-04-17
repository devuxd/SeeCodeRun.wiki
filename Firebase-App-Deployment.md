# TL;DR
```shell
npm uninstall -g firebase --save
npm install -g firebase --save
npm install -g firebase-tools
firebase login --no-localhost
firebase list
firebase use --add
firebase deploy
```
# Removing previous version
```shell
npm uninstall -g firebase --save
```
# Installing
```shell
npm install -g firebase --save
npm install -g firebase-tools
```
# Logging in and listing authorized projects 

```shell
firebase login
firebase list
```
## Using remote servers (e.g. Cloud9 IDE)
```shell
firebase login --no-localhost
firebase list
```
# Selecting project to work with (default can be set in .firebaserc)
Use project-id from previous list
```shell
firebase use <project-id>
```
## If project need to be added to account
```shell
firebase use --add
```
# Deploying
```shell
firebase deploy
```
# You are done.