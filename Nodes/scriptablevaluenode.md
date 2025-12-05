# ScriptableValueNode

EventDispatcher → Node →

ScriptableNode uses this class to manage script inputs and outputs.

Constructs a new scriptable node.

Default is null.

An event dispatcher for managing events.

If this node represents an input, this property represents the input type.

Default is null.

Whether this node represents an output or not.

Default is true.

This flag can be used for type testing.

Default is true.

If this node represents an output, this property represents the output type.

Default is null.

The node's value.

Overwritten since the node type is inferred from the value.

The current node builder.

The value property usually represents a node or even binary data in form of array buffers.
In this case, this method tries to return the actual value behind the complex type.

Dispatches the refresh event.

src/nodes/code/ScriptableValueNode.js

