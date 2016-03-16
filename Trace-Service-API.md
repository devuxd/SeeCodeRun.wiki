## Trace JavaScript API
######ExecutionTrace feature team trace javascript classes and functions
****
### traceService.js class
#### ===== Constructor(s) =======================================
##### 1. Constructor (eventAggregator, appState): none
#### ===== Public Method(s) =====================================
##### 2. getTimeLimit(): Integer (default timeout 3000ms)
- Usage: get the maximum time limit on code execution to prevent infinite loop.
- Function Dependencies: none
- Class Dependencies: estracer.js

##### 3. setTimeLimit(Integer timelimit): null
- Usage: set the maximum time limit on code execution.
- Function Dependencies: none
- Class Dependencies: estracer.js

##### 4. cancelTrace(): null
- Usage: stops trace object from collecting trace any longer.
- Function Dependencies: none
- Class Dependencies: estracer.js

##### 5. getTrace(String code, String publisher): 
- Usage: calls by the client to get the next trace.
- Parameter Information: publisher is an optional parameter.
- Function Dependencies: estracer.traceExecution(code, timelimit, publisher) - publisher is optional parameter.
- Class Dependencies: estracer.js

##### 6. showTraceAnnotations(Ace aceEditor): null
##### 7. visualize(Map stackTrace): String
##### 8. visualizeExecutionTrace(executionTrace): String
****
### traceHelper.js class
#### ===== Constructor(s) =======================================
##### 1. Constructor (source): null
#### ===== Public Method(s) =====================================
##### 2. getLineValues(Integer lineNumber, Map valueTable): Array
##### 3. getValues(Map esprimaRange, Map valueTable): Array
##### 4. getValuesWithType(Map esprimaRange, Map valueTable): Array 