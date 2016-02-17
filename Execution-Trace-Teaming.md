###Team Management
## Workflow
issue 11 find loops (AST)--> issue 16 stack trace (Instrumentation)--> issue 20 type trace --> issue  17 location trace --> issue 18 trace search
We must acknowledge every Slack message.

##Commiting Policy
 Nightly on personal repo
 Weekly (Monday) team repo
 delegation:
 #Sprint 2: Integration (David in charge of Execution Trace branch),  Team Scheduling(Slack meetups Dana, commits Han), Code Reviews (David and Dana, Han and Venkat).  
		
### Repository WorfFlow
Create your branch
      git branch branch_name
Get the team repository
      git pull origin ExecutionTrace
Commit your work
      git add --all
      git commit --all (git commit -m "my commit message")
      git push --all origin branch_name	
Commit to team branch

traverse tree
		find types
		instrument code
		add data to stack trace
		
collect stack trace
		search by type, identifier, line
