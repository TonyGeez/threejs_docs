# CubeTextureNode

EventDispatcher → Node → InputNode → UniformNode → TextureNode →

This type of uniform node represents a cube texture.

Constructs a new cube texture node.

The cube texture.

The uv node.

Default is null.

The level node.

Default is null.

The bias node.

Default is null.

This flag can be used for type testing.

Default is true.

Generates the uv code snippet.

The current node builder.

The uv node to generate code for.

Returns a default uvs based on the mapping type of the cube texture.

Overwrites the default implementation to return a fixed value 'cubeTexture'.

The current node builder.

Overwritten with an empty implementation since the updateMatrix flag is ignored
for cube textures. The uv transformation matrix is not applied to cube textures.

The update toggle.

Setups the uv node. Depending on the backend as well as the texture type, it might be necessary
to modify the uv node for correct sampling.

The current node builder.

The uv node to setup.

src/nodes/accessors/CubeTextureNode.js

