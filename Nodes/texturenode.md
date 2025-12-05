# TextureNode

EventDispatcher → Node → InputNode → UniformNode →

This type of uniform node represents a 2D texture.

Constructs a new texture node.

The texture.

Default is EmptyTexture.

The uv node.

Default is null.

The level node.

Default is null.

The bias node.

Default is null.

Represents the bias to be applied during level-of-detail computation.

Default is null.

Represents a reference value a texture sample is compared to.

Default is null.

When using texture arrays, the depth node defines the layer to select.

Default is null.

When defined, a texture is sampled using explicit gradients.

Default is null.

This flag can be used for type testing.

Default is true.

Represents the mip level that should be selected.

Default is null.

Represents the optional texel offset applied to the unnormalized texture
coordinate before sampling the texture.

Default is null.

The reference node.

Default is null.

Whether texture values should be sampled or fetched.

Default is true.

Whether the uv transformation matrix should be
automatically updated or not. Use setUpdateMatrix()
if you want to change the value of the property.

Default is false.

By default the update() method is not executed. Depending on
whether a uv transformation matrix and/or flipY is applied, update()
is executed per object.

Default is 'none'.

Represents the texture coordinates.

Default is null.

The texture value.

Samples the texture with the given bias.

The bias node.

Samples a blurred version of the texture by defining an internal bias.

How blurred the texture should be.

Clones the texture node.

Samples the texture by executing a compare operation.

The node that defines the compare value.

Samples the texture by defining a depth node.

The depth node.

Generates the code snippet of the texture node.

The current node builder.

The current output.

Generates the offset code snippet.

The current node builder.

The offset node to generate code for.

Generates the snippet for the texture sampling.

The current node builder.

The texture property.

The uv snippet.

The level snippet.

The bias snippet.

The depth snippet.

The compare snippet.

The grad snippet.

The offset snippet.

Generates the uv code snippet.

The current node builder.

The uv node to generate code for.

Returns the base texture of this node.

Returns a default uvs based on the current texture's channel.

Overwrites the default implementation to return a fixed value 'texture'.

The current node builder.

Overwritten since the node type is inferred from the texture type.

The current node builder.

Returns the sampler value.

Transforms the given uv node with the texture transformation matrix.

The uv node to transform.

Overwritten since the uniform hash is defined by the texture's UUID.

The current node builder.

Samples the texture using an explicit gradient.

The gradX node.

The gradY node.

Samples a specific mip of the texture.

The mip level to sample.

TSL function for creating a texture node that fetches/loads texels without interpolation.

The uv node.

Samples the texture by defining an offset node.

The offset node.

Samples the texture with the given uv node.

The uv node.

Sets the sampler value.

The sampler value to set.

Defines whether the uv transformation matrix should automatically be updated or not.

The update toggle.

Setups texture node by preparing the internal nodes for code generation.

The current node builder.

Setups the uv node. Depending on the backend as well as texture's image and type, it might be necessary
to modify the uv node for correct sampling.

The current node builder.

The uv node to setup.

Returns the texture size of the requested level.

The level to compute the size for.

The update is used to implement the update of the uv transformation matrix.

Overwritten to always return the texture reference of the node.

This method can be invocated in different contexts so state can refer to any object type.

The uv node.

src/nodes/accessors/TextureNode.js

