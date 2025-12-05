# SetNode

EventDispatcher → Node → TempNode →

This module is part of the TSL core and usually not used in app level code.
SetNode represents a set operation which means it is used to implement any
setXYZW(), setRGBA() and setSTPQ() method invocations on node objects.
For example:

Constructs a new set node.

The node that should be updated.

The components that should be updated.

The value node.

The components that should be updated.

The node that should be updated.

The value node.

This method is overwritten since the node type is inferred from SetNode#sourceNode.

The current node builder.

src/nodes/utils/SetNode.js

```javascript
materialLine.colorNode = color( 0, 0, 0 ).setR( float( 1 ) );
```

