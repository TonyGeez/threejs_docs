# AssignNode

EventDispatcher → Node → TempNode →

These node represents an assign operation. Meaning a node is assigned
to another node.

Constructs a new assign node.

The target node.

The source type.

This flag can be used for type testing.

Default is true.

The source node.

The target node.

Whether this node is used more than once in context of other nodes. This method
is overwritten since it always returns false (assigns are unique).

Whether a split is required when assigning source to target. This can happen when the component length of
target and source data type does not match.

The current node builder.

src/nodes/core/AssignNode.js

