# RangeNode

EventDispatcher → Node →

RangeNode generates random instanced attribute data in a defined range.
An exemplary use case for this utility node is to generate random per-instance
colors:

Constructs a new range node.

A node defining the lower bound of the range.

Default is float().

A node defining the upper bound of the range.

Default is float().

A node defining the upper bound of the range.

Default is float().

A node defining the lower bound of the range.

Default is float().

Returns a constant node from the given node by traversing it.

The node to traverse.

This method is overwritten since the node type is inferred from range definition.

The current node builder.

Returns the vector length which is computed based on the range definition.

The current node builder.

src/nodes/geometry/RangeNode.js

```javascript
const material = new MeshBasicNodeMaterial();
material.colorNode = range( new Color( 0x000000 ), new Color( 0xFFFFFF ) );
const mesh = new InstancedMesh( geometry, material, count );
```

