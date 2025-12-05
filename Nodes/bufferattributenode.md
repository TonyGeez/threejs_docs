# BufferAttributeNode

EventDispatcher → Node → InputNode →

In earlier three.js versions it was only possible to define attribute data
on geometry level. With BufferAttributeNode, it is also possible to do this
on the node level.

This new approach is especially interesting when geometry data are generated via
compute shaders. The below line converts a storage buffer into an attribute node.

Constructs a new buffer attribute node.

The attribute data.

The buffer type (e.g. 'vec3').

Default is null.

The buffer stride.

Default is 0.

The buffer offset.

Default is 0.

A reference to the buffer attribute.

Default is null.

The buffer offset.

Default is 0.

The buffer stride.

Default is 0.

The buffer type (e.g. 'vec3').

Default is null.

BufferAttributeNode sets this property to true by default.

Default is true.

Whether the attribute is instanced or not.

Default is false.

This flag can be used for type testing.

Default is true.

The usage property. Set this to THREE.DynamicDrawUsage via .setUsage(),
if you are planning to update the attribute data per frame.

Default is StaticDrawUsage.

Generates the code snippet of the buffer attribute node.

The current node builder.

This method is overwritten since the attribute data might be shared
and thus the hash should be shared as well.

The current node builder.

Overwrites the default implementation to return a fixed value 'bufferAttribute'.

The current node builder.

This method is overwritten since the node type is inferred from
the buffer attribute.

The current node builder.

Sets the instanced property to the given value.

The value to set.

Sets the usage property to the given value.

The usage to set.

Depending on which value was passed to the node, setup() behaves
differently. If no instance of BufferAttribute was passed, the method
creates an internal attribute and configures it respectively.

The current node builder.

src/nodes/accessors/BufferAttributeNode.js

```javascript
material.positionNode = positionBuffer.toAttribute();
```

```javascript
const geometry = new THREE.PlaneGeometry();
const positionAttribute = geometry.getAttribute( 'position' );
const colors = [];
for ( let i = 0; i < position.count; i ++ ) {
	colors.push( 1, 0, 0 );
}
material.colorNode = bufferAttribute( new THREE.Float32BufferAttribute( colors, 3 ) );
```

