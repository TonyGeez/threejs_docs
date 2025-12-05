# MathNode

EventDispatcher → Node → TempNode →

This node represents a variety of mathematical methods available in shaders.
They are divided into three categories:

Constructs a new math node.

The method name.

The first input.

The second input.

Default is null.

The third input.

Default is null.

The first input.

The second input.

Default is null.

The third input.

Default is null.

This flag can be used for type testing.

Default is true.

The method name.

The input type is inferred from the node types of the input nodes.

The current node builder.

The selected method as well as the input type determine the node type of this node.

The current node builder.

src/nodes/math/MathNode.js

- Methods with one input like sin, cos or normalize.
- Methods with two inputs like dot, cross or pow.
- Methods with three inputs like mix, clamp or smoothstep.

