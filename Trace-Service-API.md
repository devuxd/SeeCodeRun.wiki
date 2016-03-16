## Trace API
######ExecutionTrace feature team trace classes and functions
****
### TraceService class
#### ===== Constructor(s) =======================================
##### 1. Constructor (eventAggregator, appState): null
#### ===== Public Method(s) =====================================
##### 2. getTimeLimit(): Integer (default timeout 3000ms)
##### 3. setTimeLimit(Integer timelimit): null
##### 4. cancelTrace(): null
##### 5. getTrace(String code, String publisher): publisher parameter
##### 6. showTraceAnnotations(Ace aceEditor): null
##### 7. visualize(Map stackTrace): String
##### 8. visualizeExecutionTrace(executionTrace): String
****
### traceHelper class
#### ===== Constructor(s) =======================================
##### 1. Constructor (source): null
#### ===== Public Method(s) =====================================
##### 2. getLineValues(Integer lineNumber, Map valueTable): Array
##### 3. getValues(Map esprimaRange, Map valueTable): Array
##### 4. getValuesWithType(Map esprimaRange, Map valueTable): Array 