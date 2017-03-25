## Problem

You want to use tsify along with browserify, but when you tried to install it you get;

    +-- UNMET PEER DEPENDENCY browserify@>= 10.x
    +-- tsify@3.0.1
    `-- UNMET PEER DEPENDENCY typescript@>= 2.x

## Solution

You need to install tsify as a local dev dependency, not as global.

The instructions are actually clear as they do omit -g, but, we tend to assume we need to install with a -g. 

### Wrong

    npm install -g tsify

### Right

You need typescript, browserify and tsify all as a local (dev) dependency, not global, and you need all three in the following order. These are in addition to global instances. In general, you will want to install globally when you also want to run them command line tools.
    
    npm install --save-dev typescript
    npm install --save-dev browserify
    npm install --save-dev tsify

