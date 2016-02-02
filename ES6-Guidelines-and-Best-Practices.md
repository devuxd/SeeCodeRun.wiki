Guidelines and Best Practices will go here, I promise.
  
# ES6 FAQ

**1) What is ES6, and where's the best place to learn about it?**  
ES6 the name is short for ESMAScript 6. ES6 is a scripting language in it's 6th release, which has been standardized by ESMA International. Javascript is the implementation name for ES6. I will use the words Javascript and ES6 interchangeably.  

To learn more about the new features that ES6 has introduced you can look at the following website: [ES6 Features](http://es6-features.org/#Constants)  
  
If you are new to Javascript I would suggest starting here: [JS Introduction](http://www.w3schools.com/js/default.asp)  and here [JS Tutorial](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction)
  
For a more in depth learning experience I would suggest taking the following Code Academy course: [Code Academy: JS](https://www.codecademy.com/learn/javascript)

**2) How do I work with classes? Can I make a member variable private or public? What about accessors? How do constructors work?**  
  
Classes are new to ES6 and as you will see look very similar to code written in an OOP language. In ES5 this is how you would have had to deal with them:  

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
 
Here is an example of using a Constructor in Javascript:

    class Point {
            constructor(x, y) {
                this.x = x;
                this.y = y;
            }
            toString() {
                return '(' + this.x + ', ' + this.y + ')';
            }
       }

What about using it?:  
  
    > var p = new Point(25, 8);
    > p.toString()
    Result: '(25, 8)'
  
How about Getters(Accessors) and Setters?:

    class Person {
        constructor(name) {
            this._name = name; //Not that this is not Private in Javascript
        }
  
        get name() {
            return this._name.toUpperCase();
        }
  
        set name(newName) {
            this._name = newName;
        }
  
        makeawesome() {
            console.log(this._name + ' is awesome!');
        }
    }
         
    let myname = new Person('Alex');
    console.log(myname.name);  // Outputs 'ALEX'
    myname.makeawesome(); // Outputs 'ALEX is awesome!'  

Classes written in Javascript can ONLY contain methods, they cannot have private variables. In order to make something truely private you will need to place a Class inside a Module and use a Weakmap, more on this later! To read about making variables private within Functions I suggest you start here: [Private Variables](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/Contributor_s_Guide/Private_Properties) and then I suggest you go here: [Classes and Privacy](http://davidvujic.blogspot.com/2015/03/what-wait-really-oh-no-a-post-about-es6-classes-and-privacy.html)
 
Learn more about working with classes, accessors, here: [Class Information](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)  or here: [Class Tutorial](http://www.2ality.com/2015/02/es6-classes-final.html)
  
**3) Are there any current browsers that don't support ES6? Are there any features that are less well supported that I should be aware of?**  

There is not a specific browser that has zero support for ES6 and alternatively there isn't a browser that fully supports it 100%. Internet Explorer, specifically IE 11, is a common browser where only 16% of ES6 features are supported, therefore don't use it.  If I had to suggest a browser to use it would be the very latest versions of Chrome and Firefox.
  
Take a look at the following website's Desktop Browser portion to see the matrix of ES6 features compared with several browser: [ES6 Browser Compatibility](http://kangax.github.io/compat-table/es6/)

**4) When I've stored data in data structures, I've always just used an object as an associative array. Are there advantages to using ES6 collection classes instead?**

**5) What are modules, and why would I want to use them?**

**6) Should the code I'm writing be exported as a module?**

**7) Can existing libraries (Aurelia, Bootstrap, etc.) be imported as modules? Do they have to be written in ES6?** 