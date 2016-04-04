# Setup a Cloud9 workspace
## Login with your Github account

# Configure the workspace's machine
## Give jspm access
go to your GitHub account
Got to Settings >> Personal Access Tokens >> Generate new Token
Then only check public_repo and give a description
Copy the token, we will need it when executing "jspm registry config github"

## Setting the Aurelia Framework
```shell
npm update npm -g
npm install -g gulp
npm install -g jspm
npm update -g jspm
jspm install -y
```

## Run SeeCodeRun
```shell
gulp watch
```
####Note: run jspm install -y when changes to the package.json or someone mentioned they added new libraries