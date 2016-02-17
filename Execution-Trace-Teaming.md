###Team Management
## Workflow

     issue 11 Find loops (AST) -->
          issue 16 Stack trace (Instrumentation)--> End Sprint 1.
             issue 20 Type trace --> 
                issue 17 Location trace -->
                     issue 18 Trace search. End Sprint 2.
## Communication Policy

We must acknowledge every Slack message.


##Development Policies
 Nightly commits for personal branches.
 Weekly commits (Mondays 9PM) for team branch.
 
#Delegation
Sprint 2: 
Integration (David in charge of Execution Trace branch).
Team Scheduling(Slack meetups Dana, commits Han).
Code Reviews (David and Dana, Han and Venkat).  
		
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
