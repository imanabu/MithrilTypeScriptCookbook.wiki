## Problem

If I have a method in C#, 

    foo(string first = "", string last = "") {...

I can name the parameter to skip some parameters like

    foo(last = "Tokunaga");

Can I do the same with TypeScript?

## Solution

Typescript does not allow this. The main reason for this is that TypeScript is designed as a super-set of JavaScript and so the designers are avoiding to add completely new language features that do not exist in JavaScript.

The best way to get around this is to pass an Interface in a function;

    interface IName {
        first?: string;
        last?: string;
    }

If you do this then if you define a function or a constructor argument that takes a name then you can;

    foo({ last: "Tokunaga" }) 

Should do it.

The major drawback of this is that you would need to process missing values in your code logic. 

I would personally lay out the parameters so that the required parameters to be the first part of a function and use the default parameter values, which is available in TypeScript.

    foo(last: string, first="", middle="");

And then the last name is required, first name is often specified but the middle can be very optional. 



