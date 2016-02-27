## Trace APIs
Public APIs that are provided by ExecutionTrace feature team.

***

### getLineValues(lineNumber)  

This function takes a line number from the gutter as a parameter and returns all the values in that line. 

    Sample Function Call: 

    getLineValues(2) = ["5", "10"];

    Scenario:

    If user hovers over line# 2, 

     line 2: var x = 5;var y = 10;

       calling getLineValues(2) will return the following values: 
 
       ["5", "10"]

    Reference:



 
