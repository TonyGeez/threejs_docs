# BypassNode

EventDispatcher → Node →

The class generates the code of a given node but returns another node in the output.
This can be used to call a method or node that does not return a value, i.e.
type void on an input where returning a value is required. Example:

Constructs a new bypass node.

The output node.

The call node.

The call node.

This flag can be used for type testing.

Default is true.

The output node.

src/nodes/core/BypassNode.js

```javascript
material.colorNode = myColor.bypass( runVoidFn() )
```

