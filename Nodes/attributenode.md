# AttributeNode

EventDispatcher → Node →

Base class for representing shader attributes as nodes.

Constructs a new attribute node.

The name of the attribute.

The node type.

Default is null.

AttributeNode sets this property to true by default.

Default is true.

Returns the attribute name of this node. The method can be
overwritten in derived classes if the final name must be computed
analytically.

The current node builder.

Sets the attribute name to the given value. The method can be
overwritten in derived classes if the final name must be computed
analytically.

The name of the attribute.

src/nodes/core/AttributeNode.js

