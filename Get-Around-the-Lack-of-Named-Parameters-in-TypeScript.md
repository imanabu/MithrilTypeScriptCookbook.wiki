## Problem

If I have a method in C#, 

    foo(string first = "", string last = "") {...

I can name the parameter to skip some parameters like

    foo(first = "Manabu")

Can I do the same with TypeScript?

## Solution

TypeScript does not do this. The main reason for this is that TypeScript is designed as a superset of JavaScript and so the designers are avoiding to add completely new language features that do not exist in JavaScript.

The best way to get around this is to pass an Interface in a function;

    interface IName {
        first?: string;
        last?: string;
    }

    If you do this then if you define a function or a consturctor argument that takes IName then you can;

    foo({ last
