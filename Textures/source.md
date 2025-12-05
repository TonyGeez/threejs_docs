# Source

Represents the data source of a texture.

The main purpose of this class is to decouple the data definition from the texture
definition so the same data can be used with multiple texture instances.

Constructs a new video texture.

The data definition of a texture.

Default is null.

The data definition of a texture.

This property is only relevant when Source#needsUpdate is set to true and
provides more control on how texture data should be processed. When dataReady is set
to false, the engine performs the memory allocation (if necessary) but does not transfer
the data into the GPU memory.

Default is true.

The ID of the source.

This flag can be used for type testing.

Default is true.

When the property is set to true, the engine allocates the memory
for the texture (if necessary) and triggers the actual texture upload
to the GPU next time the source is used.

Default is false.

The UUID of the source.

This starts at 0 and counts how many times Source#needsUpdate is set to true.

Default is 0.

Returns the dimensions of the source into the given target vector.

The target object the result is written into.

Serializes the source into JSON.

An optional value holding meta information about the serialization.

src/textures/Source.js

- ObjectLoader#parse

