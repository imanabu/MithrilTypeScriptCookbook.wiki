## Problem

You do not want to type in Mithril.Component and want a shorthand of m to substitute that as an alias.

## Solution

Typescript has a lot of import modes, which can get confusing at times.

But if you do;

    import m = Mithril;

That just refers to me where-ever you need to type in Mithril. For example

    m.Component<{}, {}>

