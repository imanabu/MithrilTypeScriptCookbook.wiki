## Problem

I need to conditionally or explicitly set the input focus to a specific element.

## Solution

### Solution 1: Work Directly with LifeCycle Hooks

Except for oninit, the LifeCycle hooks has a reference to the actual dom element via vnode.dom. This is described in the [[Lifecycle Mothods Section of Mithril 1.x Documentation|http://mithril.js.org/lifecycle-methods.html]].

The focus DOM API is tutorialized [[here|https://www.w3schools.com/jsref/met_html_focus.asp]].

### Soltuon 2: Work with the autofocus Attribute (HTML5)

autofocus is a JavaScript element property (not Mithril's own). It is tutorialized [[here|https://www.w3schools.com/jsref/prop_text_autofocus.asp]] and described [[here|https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input]]

    m('input[type=text]', {
        autofocus: someConditionIsTrue()
    })


