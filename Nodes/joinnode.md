# JoinNode

EventDispatcher → Node → TempNode →

This module is part of the TSL core and usually not used in app level code.
It represents a join operation during the shader generation process.
For example in can compose/join two single floats into a vec2 type.

Constructs a new join node.

An array of nodes that should be joined.

The node type.

Default is null.

An array of nodes that should be joined.

This method is overwritten since the node type must be inferred from the
joined data length if not explicitly defined.

The current node builder.

src/nodes/utils/JoinNode.js

