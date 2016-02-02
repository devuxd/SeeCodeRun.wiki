**1) What is ES6, and where's the best place to learn about it?**  
ES6 the name is short for ESMAScript 6. ES6 is a scripting language in it's 6th release, which has been standardized by ESMA International. Javascript is the implementation name for ES6.  

To learn more about the new features that ES6 has introduced you can look at the following website: [ES6 Features](http://es6-features.org/#Constants)  
  
If you are new to Javascript I would suggest starting here: [JS Introduction](http://www.w3schools.com/js/default.asp)  
  
For a more in depth learning experience I would suggest taking the following Code Academy course: [Code Academy: JS](https://www.codecademy.com/learn/javascript)

**2) How do I work with classes? Can I make a member variable private or public? What about accessors? How do constructors work?**  
  
Classes are new to ES6 and are in fact functions. In ES5 this is how you would have had to deal with them:  

    var Shape = function (id, x, y) {
        this.id = id;
        this.move(x, y);

    };
    Shape.prototype.move = function (x, y) {
        this.x = x;
        this.y = y;
    };

And now with ES6 it is much more intuitive:  
  
    class Shape { 
        constructor (id, x, y) {   
            this.id = id   
            this.move(x, y)   
        }   
        move (x, y) {   
            this.x = x   
            this.y = y   
        }   
    }  
  
Learn more about working with classes here: [Class Information](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)  
  

**3) Are there any current browsers that don't support ES6? Are there any features that are less well supported that I should be aware of?**  

There is not a specific browser that has zero support for ES6 and alternatively there isn't a browser that fully supports it 100%. Internet Explorer, specifically IE 11, is a common browser where only 16% of ES6 features are supported, therefore don't use it.  If I had to suggest a browser to use it would be Chrome.
  
Take a look at the following website's Desktop Browser portion to see the matrix of ES6 features compared with several browser: [ES6 Browser Compatibility](http://kangax.github.io/compat-table/es6/)

**4) When I've stored data in data structures, I've always just used an object as an associative array. Are there advantages to using ES6 collection classes instead?**

**5) What are modules, and why would I want to use them?**

**6) Should the code I'm writing be exported as a module?**

**7) Can existing libraries (Aurelia, Bootstrap, etc.) be imported as modules? Do they have to be written in ES6?** 