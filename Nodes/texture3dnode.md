# Texture3DNode

EventDispatcher → Node → InputNode → UniformNode → TextureNode →

This type of uniform node represents a 3D texture.

Constructs a new 3D texture node.

The 3D texture.

The uv node.

Default is null.

The level node.

Default is null.

This flag can be used for type testing.

Default is true.

Generates the offset code snippet.

The current node builder.

The offset node to generate code for.

Generates the uv code snippet.

The current node builder.

The uv node to generate code for.

Returns a default uv node which is in context of 3D textures a three-dimensional
uv node.

Overwrites the default implementation to return a fixed value 'texture3D'.

The current node builder.

The uv node .

Overwritten with an empty implementation since the updateMatrix flag is ignored
for 3D textures. The uv transformation matrix is not applied to 3D textures.

The update toggle.

Overwrites the default implementation to return the unmodified uv node.

The current node builder.

The uv node to setup.

src/nodes/accessors/Texture3DNode.js

