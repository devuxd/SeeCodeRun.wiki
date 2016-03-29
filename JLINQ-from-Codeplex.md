#JLINQ from Codeplex

## Source Link
Link: https://jslinq.codeplex.com/

## Create a new JLinq Instance
var example JSLINQ(executionTrace);

## Query Options

var exampleArray = JSLINQ(myList)

  .Where(function(item){ return item.ID == "1"; })

  .OrderBy(function(item) { return item.SyntaxType; })

  .Select(function(item){ return item.VariableDeclaration; }).toArray();