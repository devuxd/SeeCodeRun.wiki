#JS cases
## Function Declarations VS Function Calls
###Scenario
####[Source](http://stackoverflow.com/questions/35003629/this-code-doesnt-print-anything)

Can you explain to me why this code shows error and doesn't print anything?
```js 
var myObject ={
  test:"bar",
  myfunc:function(){varself=this;
    console.log("outer myfunc: this.test = "+this.test);
    console.log("outer myfunc: self.test = "+self.test);(function(){ 
      console.log("inner myfunc: this.test = "+this.test);
      console.log("outer myfunc: self.test = "+self.test);}());}};
```

It compiles successfully with no errors, but after running it print only undefined string

Want to show which statements execute at a statement granularity. What would this show for structs? That it was defined? But would show that the inner functions never executed….
###Answers
Defining the function "myfunc" does not imply run it. For that, use:
```js
myObject.myfunc();
```
###[Pastebin](https://seecode.run/#-KMZ_8OXmLqRoh0S7FFD)