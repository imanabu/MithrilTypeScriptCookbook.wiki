## Problem

I do not know how to use the template parameters in Mithril Component.

## Solution

The Mithril Virtual Node (Vnode) has two important properties among other things. One is *state* and another is *attrs*. They are there for us to store the element state and also to pass data structures. Read a bit more about the LifeCycle description in Mithril 1.x document.

### Suggested Use of State

* Define your own controller or a service class that you want to use along with the element
* Use oninit Life Cycle call to assign the instance of your controller/service to state.
* Supply the class or interface name of your controller/service in the State part of Component<Attr, State>

If you do this, in your view your vnode.state can now Intellisense your own controller/service classe's property and mehods. 

### Attrs

Likewise, if you are passing some set of values in m(component, attributes) you are type the attribute class so that vnode.attrs can properly Intellisense the sturcture of the attributes in your view.

## How About If I Do Not Have Any Attribute or State?

You can supply {} or any in these parameters;

    class MyCompo implements Mithril.Component<{}, {}> {...

or

    class MyCompo implements Mithril.Component<any, any> {...





