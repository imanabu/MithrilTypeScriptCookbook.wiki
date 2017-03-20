## Problem

In situations interfacing with the other **straight JavaScript** codebase, you often see something like you need to return the function that returns a class. 

It is rather confusing, you have a class on one hand and some function that returns a class on the other hand. Especially,
if you are used to C# or Java, we'd almost never return a function that return a class... well, we actually do in terms of *factory pattern*. 

## Solution

If we understand this as an applciaiton of the *factory pattern*, then it makes a lot more sense to us.

### The Short and Quick Answer

It is quite simple, just define a class as you would do normally, then, create a function to return a new instance of your class look like this;

    function() { return new FooClass(); }

Or shorthand it like

    let f = () => { return new FooClass(); }

The latter is more convenient to plug a "factory" into another function as a parameter, which is often the case when calling some API function.

    someApi.init( () => { return new FooClass(); }

### The Long Answer

#### Typescript Source

Please also note that I have included two different ways of creating member functions, one with a direct function definition and another with an "instance" function technique (with a => operator).

lass FooClass {
    
        oneValue = "oneValue";
    
        bar(): string {
            return this.oneValue;
        }
    
        barInst = () => {
            return this.oneValue;
        }
    
        static barStat() {
            return "static";
        }
    }
    
    console.log(FooClass.barStat()); // "static"
    console.log(FooClass.bar()); // Error, FooClass.bar is not a function
    var fc = new FooClass();
    console.log(fc.barInst()); // "oneValue"

#### Javascript Output

This is the under-pinning of how it gets converted to JS.

    var FooClass = (function () {
        function FooClass() {
            var _this = this;
            this.oneValue = "oneValue";
            this.barInst = function () {
                return _this.oneValue;
            };
        }
        FooClass.prototype.bar = function () {
            return this.oneValue;
        };
        FooClass.barStat = function () {
            return "static";
        };
        return FooClass;
    }());
    console.log(FooClass.barStat()); // "static"
    console.log(FooClass.bar()); // Error, FooClass.bar is not a function
    var fc = function () { return new FooClass(); };
    fc().barInst(); 
    console.log(fc().barInst()); // "oneValue"

