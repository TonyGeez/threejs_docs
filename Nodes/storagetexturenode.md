# StorageTextureNode

EventDispatcher → Node → InputNode → UniformNode → TextureNode →

This special version of a texture node can be used to
write data into a storage texture with a compute shader.

This node can only be used with a WebGPU backend.

Constructs a new storage texture node.

The storage texture.

The uv node.

The value node that should be stored in the texture.

Default is null.

The access type of the texture node.

Default is 'writeOnly'.

This flag can be used for type testing.

Default is true.

The mip level to write to for storage textures.

Default is 0.

The value node that should be stored in the texture.

Default is null.

Generates the code snippet of the storage node. If no storeNode
is defined, the texture node is generated as normal texture.

The current node builder.

The current output.

Generates the code snippet of the storage texture node.

The current node builder.

Overwrites the default implementation to return a fixed value 'storageTexture'.

The current node builder.

Defines the node access.

The node access.

Sets the mip level to write to.

The mip level.

Convenience method for configuring a read-only node access.

Convenience method for configuring a read/write node access.

Convenience method for configuring a write-only node access.

src/nodes/accessors/StorageTextureNode.js

```javascript
const storageTexture = new THREE.StorageTexture( width, height );
const computeTexture = Fn( ( { storageTexture } ) => {
	const posX = instanceIndex.mod( width );
	const posY = instanceIndex.div( width );
	const indexUV = uvec2( posX, posY );
	// generate RGB values
	const r = 1;
	const g = 1;
	const b = 1;
	textureStore( storageTexture, indexUV, vec4( r, g, b, 1 ) ).toWriteOnly();
} );
const computeNode = computeTexture( { storageTexture } ).compute( width * height );
renderer.computeAsync( computeNode );
```

