# FunctionOverloadingNode

EventDispatcher → Node →

This class allows to define multiple overloaded versions
of the same function. Depending on the parameters of the function
call, the node picks the best-fit overloaded version.

Constructs a new function overloading node.

Array of Fn function definitions.

A list of parameter nodes.

Array of Fn function definitions.

This node is marked as global.

Default is true.

A list of parameter nodes.

Returns the candidate function for the current parameters.

The current node builder.

This method is overwritten since the node type is inferred from
the function's return type.

The current node builder.

Sets up the node for the current parameters.

The current node builder.

src/nodes/utils/FunctionOverloadingNode.js

