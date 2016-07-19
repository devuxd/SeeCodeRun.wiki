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

It compiles successfully with no errors, but after running it prints only undefined string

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

# Plotting values
https://seecode.run/#-KMznkbXq8NvVpcbCEnT

#Recursion
https://seecode.run/#-KMypYTyjGYItdmOs9QT

#Event Handling
The developers want to add an onClick handler to all elements of the same class. At a later time, the developer then adds a second onClick handler to all elements of a different class, some of the members of which overlap with the previous class. For example, the developer might add an onClick handler to all buttons in a container and for an image separately in the same container. So, unknown to the developer, some elements now have two separate onClick handlers and they are preventing the app from behaving correctly.

##Event Bubbling Problem

https://seecode.run/#-KMfbpjV77zb2v4Lints
https://jsfiddle.net/luminaxster/2aq7c8x7/1/


##Same Element Event Listeners Problem

https://jsfiddle.net/luminaxster/jjsum7jz/4/

Overlapping queries when adding handlers are hard to catch. In this case, propagation does not work due to it will prevent propagation to the parent but not associated listeners.


##button dependency
https://seecode.run/#-KMZQTRJhj897VdDW4K3

##button adder
https://seecode.run/#-KMXFIHXlsiy_p33Z3Z1


##bouncing
https://seecode.run/#-KMaLIWYik5kgc8S-tGD
http://codepen.io/luminaxster/pen/qNVzLY

##one button click
We can check if a JQuery object handler has been bound to the document if the jQuery<ObjectId> is present in the element. 
https://seecode.run/#-KMaGE25UYqi0asqj9U4

If the handler is not bound to the element. The first call will do that, resulting in no action the first time is triggered. For example, a click handler will not click the first time, requiring a second click. This will confuse the user as it resembles a double click action.
##overlappping handlers
https://seecode.run/#-KMaZMvCFfwMNo0A2zZ2

#Loading and binding between different components lifecycles
We are populating HTML through JQuery by calling ELEM. append(). The element that we are appending is really large, so it takes a time to complete. But there is no event after the append finishes. The element could be, for example, a button. And we’d like to add a handler to this button. But we can’t do that until the append has completed and the button exists as an element in the DOM. More generally, we could be loading 10 elements from an AJAX request from a remote server. When a DOM element is appended, it is not necessarily loaded, particularly for large DOM elements like iFrames. 

We’d like to trigger some behavior after the append is done. But since we can’t get an event that signals when it is done, we instead need to poll for it being done. So we set a timer that will fire after about 500 ms to check if the append has now finished. And we do other actions in the meantime. 

When the timer fires, we’d like to add the listener to the DOM element. So we can assume that the DOM element is loaded and add the listener. But it might not be. In which case, nothing would happen. 

Can check whether the load has completed by looking at the value of various attributes on the element. If they are still old or null, the load has not completed.

Can watch the onLoad event for a container of this element. But it will fire before because we are adding new children to the element.
### Polling for event changes
http://stackoverflow.com/questions/995914/catch-browsers-zoom-event-in-javascript
###Dynamic DOM manipulation preventing listeners or styling from happening
https://jsfiddle.net/luminaxster/rzgjda2L/5/

###Live Event Analysis
https://seecode.run/#-KMaLIWYik5kgc8S-tGD

###Adding Images
https://seecode.run/#-KMfnnNYV49kYyETYeBt
#Active Rationale

[The " spec format" could be a syntax for active documentation specs] 
//Actually, creating a stackoverflow::active would be awesome.
##CSS Conflicts
Styles from new classes with overlapping properties cause nightmares during Front-End development.
Example: 
This #CSS body div{ padding-left: 10px;} //not being scoped #conflicts #CSS div {padding-left: 5px;} 
A #Solution:
If only the main divs were to be affected, then #recommend #CSS body > div... #for #CSS body div...
A Visual Solution:
Analyze trace's DOM elements for #Solution and visualize changes in style. Associate with JS if possible.

Another case is that #style overrides .style and .style overrides style(tag) when assigning styles.
Lifecycle Mismatches
Mentally, connecting html, css and js files, AKA app-flow is hard to maintain as modern web apps span to tens of these representations to be kept in a developer mental model.
###Example1:

https://seecode.run/#-KMXFIHXlsiy_p33Z3Z1
###Example 2:
When #CSS overflow: hidden;  #then #JS DOMReference.[scrollTop()|scroll()] will not be not attached to #HTML DOMElement.scroll  

When the CSS style is enabled, will never get these events. And this is very disconnected from what the user sees because the event handlers will be shown to be attached. But the problem is with the CSS, which is not immediately connected. And this can be even more confusing when these CSS rules are inherited from parent DOM elements.
####A Solution:
Examine files, use trace for counter-examples. Associate with JS if possible.

With an active documentation feature, Lifecycle Analysis consists of information minimization and visualization of code rationale for state-dependent artifacts, where code decision production and consumption are offered within a verify-prove-show approach. In detail, a feature specification provides execution context of what are the required conditions previous to the use of the feature itself and the events that cascaded after it.

##Framework Mismatches

###Aurelia
 #HTML an-object.bind="[thisVM]objectInstance" //name-format for binding in binder view #then is #HTML bindable = "anObject " // is forced to a nameFormat for use in binded view

#### Plunker Pastesbin: http://plnkr.co/edit/9c0oJmifjW5pXXdD06Hg?p=preview
#### Current Pastebin: https://seecode.run/#-KMz8vAc5Qx5LrpwSasg

###Jquery*
Elements flicker the first time they are used. Most common on clicks, collapse, animate.
When dynamically created, DOM elements must be associated with their Jquery objects. This binding normally binds the Jquery Object to the DOM Element with: 
 	$("selector").event(handler).
The previous snippet is the definition of an event handler. Its binding should be performed by invoking the event once. That is:
  $("selector").event()
This binding is performed by the HTML renderer on document load. When using dynamically created elements, they are attached to the element after this loading phase, therefore their binding must be done manually.
The first time a Jquery method is invoked, it is loading, that is why it flickers/ does not respond/ delayed/ looks inconsistent.
Case 1: Bootstrap



##Model Mismatches






