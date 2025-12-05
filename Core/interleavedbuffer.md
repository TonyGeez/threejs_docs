# InterleavedBuffer

"Interleaved" means that multiple attributes, possibly of different types,
(e.g., position, normal, uv, color) are packed into a single array buffer.

An introduction into interleaved arrays can be found here: Interleaved array basics

Constructs a new interleaved buffer.

A typed array with a shared buffer storing attribute data.

The number of typed-array elements per vertex.

A typed array with a shared buffer storing attribute data.

The total number of elements in the array

This flag can be used for type testing.

Default is true.

Flag to indicate that this attribute has changed and should be re-sent to
the GPU. Set this to true when you modify the value of the array.

Default is false.

The number of typed-array elements per vertex.

This can be used to only update some components of stored vectors (for example, just the
component related to color). Use the addUpdateRange() function to add ranges to this array.

Defines the intended usage pattern of the data store for optimization purposes.

Note: After the initial use of a buffer, its usage cannot be changed. Instead,
instantiate a new one and set the desired usage before the next render.

Default is StaticDrawUsage.

The UUID of the interleaved buffer.

A version number, incremented every time the needsUpdate is set to true.

Adds a range of data in the data array to be updated on the GPU.

Position at which to start update.

The number of components to update.

Clears the update ranges.

Returns a new interleaved buffer with copied values from this instance.

An object with shared array buffers that allows to retain shared structures.

Copies the values of the given interleaved buffer to this instance.

The interleaved buffer to copy.

Copies a vector from the given interleaved buffer to this one. The start
and destination position in the attribute buffers are represented by the
given indices.

The destination index into this interleaved buffer.

The interleaved buffer to copy from.

The source index into the given interleaved buffer.

Sets the given callback function that is executed after the Renderer has transferred
the array data to the GPU. Can be used to perform clean-up operations after
the upload when data are not needed anymore on the CPU side.

The onUpload() callback.

A callback function that is executed after the renderer has transferred the attribute array
data to the GPU.

Sets the given array data in the interleaved buffer.

The array data to set.

The offset in this interleaved buffer's array.

Default is 0.

Sets the usage of this interleaved buffer.

The usage to set.

Serializes the interleaved buffer into JSON.

An optional value holding meta information about the serialization.

src/core/InterleavedBuffer.js

