# ComputeNode

EventDispatcher → Node →

Constructs a new compute node.

This flag can be used for type testing.

Default is true.

The name or label of the uniform.

Default is ''.

The updateBeforeType is set to NodeUpdateType.OBJECT since ComputeNode#updateBefore
is executed once per object by default.

Default is 'object'.

Default is [ 64 ].

Executes the dispose event for this node.

Sets the ComputeNode#name property.

The name of the uniform.

Array with [ x, y, z ] values for dispatch or a single number for the count

Sets the ComputeNode#name property.

The name of the uniform.

The method execute the compute for this node.

A reference to the current node frame.

src/nodes/gpgpu/ComputeNode.js

