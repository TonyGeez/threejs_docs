# UniformNode

EventDispatcher → Node → InputNode →

Class for representing a uniform.

Constructs a new uniform node.

The value of this node. Usually a JS primitive or three.js object (vector, matrix, color, texture).

The node type. If no explicit type is defined, the node tries to derive the type from its value.

Default is null.

The uniform group of this uniform. By default, uniforms are
managed per object but they might belong to a shared group
which is updated per frame or render call.

This flag can be used for type testing.

Default is true.

The name or label of the uniform.

Default is ''.

Returns the UniformNode#groupNode.

By default, this method returns the result of Node#getHash but derived
classes might overwrite this method with a different implementation.

The current node builder.

Sets the UniformNode#name property.

The name of the uniform.

Sets the UniformNode#groupNode property.

The uniform group.

Sets the UniformNode#name property.

The name of the uniform.

src/nodes/core/UniformNode.js

