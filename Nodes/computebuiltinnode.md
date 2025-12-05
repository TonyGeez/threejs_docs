# ComputeBuiltinNode

EventDispatcher → Node →

ComputeBuiltinNode represents a compute-scope builtin value that expose information
about the currently running dispatch and/or the device it is running on.

This node can only be used with a WebGPU backend.

Constructs a new compute builtin node.

The built-in name.

The node type.

Returns the builtin name.

The current node builder.

This method is overwritten since hash is derived from the built-in name.

The current node builder.

This method is overwritten since the node type is simply derived from nodeType..

The current node builder.

Whether the current node builder has the builtin or not.

The current node builder.

Sets the builtin name.

The built-in name.

src/nodes/gpgpu/ComputeBuiltinNode.js

