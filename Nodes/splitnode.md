# SplitNode

EventDispatcher → Node →

This module is part of the TSL core and usually not used in app level code.
SplitNode represents a property access operation which means it is
used to implement any .xyzw, .rgba and stpq usage on node objects.
For example:

Constructs a new split node.

The node that should be accessed.

The components that should be accessed.

Default is 'x'.

The components that should be accessed.

This flag can be used for type testing.

Default is true.

The node that should be accessed.

Returns the component type of the node's type.

The current node builder.

This method is overwritten since the node type is inferred from requested components.

The current node builder.

Returns the scope of the node.

Returns the vector length which is computed based on the requested components.

src/nodes/utils/SplitNode.js

```javascript
const redValue = color.r;
```

