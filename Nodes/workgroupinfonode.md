# WorkgroupInfoNode

EventDispatcher → Node →

A node allowing the user to create a 'workgroup' scoped buffer within the
context of a compute shader. Typically, workgroup scoped buffers are
created to hold data that is transferred from a global storage scope into
a local workgroup scope. For invocations within a workgroup, data
access speeds on 'workgroup' scoped buffers can be significantly faster
than similar access operations on globally accessible storage buffers.

This node can only be used with a WebGPU backend.

Constructs a new buffer scoped to type scope.

The data type of a 'workgroup' scoped buffer element.

The number of elements in the buffer.

Default is 0.

The buffer count.

Default is 0.

The buffer type.

The data type of the array buffer.

This flag can be used for type testing.

Default is true.

The name of the workgroup scoped buffer.

Default is ''.

This method can be used to access elements via an index node.

The data type of the array buffer.

Overwrites the default implementation since the input type
is inferred from the scope.

The current node builder.

Sets the name/label of this node.

The name to set.

Sets the name of this node.

The name to set.

Sets the scope of this node.

The scope to set.

src/nodes/gpgpu/WorkgroupInfoNode.js

