# Setup a Cloud9 workspace
1. Log in with your Github account
2. Create a workspace from [our repository](https://github.com/tlatoza/SeeCodeRun.git)

#### If you created from a branch and not the master, you will get an RSA passphrase prompt when running git pull.
Fix it with:

```shell
 git remote set-url origin https://github.com/tlatoza/SeeCodeRun.git
```
This will set the master properly.

# Configure the workspace's machine
## Give jspm access
go to your GitHub account
Got to Settings >> Personal Access Tokens >> Generate new Token
Then only check public_repo and give a description
Copy the token, we will need it when executing "jspm registry config github"

## Setting the Aurelia Framework
```shell
npm update npm 
npm install
npm install gulp
npm install jspm
npm update jspm
jspm install -y
```

## Run SeeCodeRun
```shell
gulp watch
```
####Note: run "jspm install -y" when changes to the package.json or config or someone mentioned they added new libraries