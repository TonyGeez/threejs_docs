# ConstNode

EventDispatcher → Node → InputNode →

Class for representing a constant value in the shader.

Constructs a new input node.

The value of this node. Usually a JS primitive or three.js object (vector, matrix, color).

The node type. If no explicit type is defined, the node tries to derive the type from its value.

Default is null.

This flag can be used for type testing.

Default is true.

Generates the shader string of the value with the current node builder.

The current node builder.

src/nodes/core/ConstNode.js

