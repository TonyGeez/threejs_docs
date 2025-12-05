# NodeAttribute

NodeBuilder is going to create instances of this class during the build process
of nodes. They represent the final shader attributes that are going to be generated
by the builder. Arrays of node attributes is maintained in NodeBuilder#attributes
and NodeBuilder#bufferAttributes for this purpose.

Constructs a new node attribute.

The name of the attribute.

The type of the attribute.

An optional reference to the node.

Default is null.

This flag can be used for type testing.

Default is true.

The name of the attribute.

An optional reference to the node.

Default is null.

The type of the attribute.

src/nodes/core/NodeAttribute.js

