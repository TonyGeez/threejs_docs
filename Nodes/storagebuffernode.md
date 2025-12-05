# StorageBufferNode

EventDispatcher → Node → InputNode → UniformNode → BufferNode →

This node is used in context of compute shaders and allows to define a
storage buffer for data. A typical workflow is to create instances of
this node with the convenience functions attributeArray() or instancedArray(),
setup up a compute shader that writes into the buffers and then convert
the storage buffers to attribute nodes for rendering.

Constructs a new storage buffer node.

The buffer data.

The buffer type (e.g. 'vec3').

Default is null.

The buffer count.

Default is 0.

A reference to the internal buffer attribute node.

Default is null.

A reference to the internal varying node.

Default is null.

The access type of the texture node.

Default is 'readWrite'.

StorageBufferNode sets this property to true by default.

Default is true.

Whether the node is atomic or not.

Default is false.

Whether the node represents a PBO or not.
Only relevant for WebGL.

Default is false.

This flag can be used for type testing.

Default is true.

The buffer struct type.

Default is null.

Enables element access with the given index node.

The index node.

Generates the code snippet of the storage buffer node.

The current node builder.

Returns attribute data for this storage buffer node.

This method is overwritten since the buffer data might be shared
and thus the hash should be shared as well.

The current node builder.

Overwrites the default implementation to return a fixed value 'indirectStorageBuffer' or 'storageBuffer'.

The current node builder.

Returns the type of a member of the struct.

The current node builder.

The name of the member.

This method is overwritten since the node type from the availability of storage buffers
and the attribute data.

The current node builder.

Returns the isPBO value.

Defines the node access.

The node access.

Defines whether the node is atomic or not.

The atomic flag.

Defines whether this node is a PBO or not. Only relevant for WebGL.

The value so set.

Convenience method for making this node atomic.

Convenience method for configuring a read-only node access.

src/nodes/accessors/StorageBufferNode.js

```javascript
const positionBuffer = instancedArray( particleCount, 'vec3' ); // the storage buffer node
const computeInit = Fn( () => { // the compute shader
	const position = positionBuffer.element( instanceIndex );
	// compute position data
	position.x = 1;
	position.y = 1;
	position.z = 1;
} )().compute( particleCount );
const particleMaterial = new THREE.SpriteNodeMaterial();
particleMaterial.positionNode = positionBuffer.toAttribute();
renderer.computeAsync( computeInit );
```

