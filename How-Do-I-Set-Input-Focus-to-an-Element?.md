## Problem

I need to conditionally or explicitly set the input focus to a specific element.

## Solution

### Solution 1: Work Directly with LifeCycle Hooks

Except for oninit, the LifeCycle hooks has a reference to the actual dom element via vnode.dom.

### Soltuon 2: Work with the autofocus Attribute

    m('input[type=text]', {
        autofocus: someConditionIsTrue()
    })


