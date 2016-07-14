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
Defining the function "myfunc" does not imply running it. For that, use:
```js
myObject.myfunc();
```
###[Pastebin](https://seecode.run/#-KMZ_8OXmLqRoh0S7FFD)

##template

http://see-code-run-luminaxster.c9users.io:8082/#-KMST7hdu9QdsKkJMEhj

##normal case
https://seecode.run/#-KMXAsDNiFcL8t91Y29L
duplication of event action

##button dependency
https://seecode.run/#-KMZQTRJhj897VdDW4K3

##button adder
https://seecode.run/#-KMXFIHXlsiy_p33Z3Z1


##bouncing
https://seecode.run/#-KMaLIWYik5kgc8S-tGD

##one button click
https://seecode.run/#-KMaGE25UYqi0asqj9U4

##overlappping handlers
https://seecode.run/#-KMaZMvCFfwMNo0A2zZ2