# InterleavedBufferAttribute

An alternative version of a buffer attribute with interleaved data. Interleaved
attributes share a common interleaved data storage (InterleavedBuffer) and refer with
different offsets into the buffer.

Constructs a new interleaved buffer attribute.

The buffer holding the interleaved data.

The item size.

The attribute offset into the buffer.

Whether the data are normalized or not.

Default is false.

The array holding the interleaved buffer attribute data.

The item count of this buffer attribute.

The buffer holding the interleaved data.

This flag can be used for type testing.

Default is true.

The item size, see BufferAttribute#itemSize.

The name of the buffer attribute.

Flag to indicate that this attribute has changed and should be re-sent to
the GPU. Set this to true when you modify the value of the array.

Default is false.

Whether the data are normalized or not, see BufferAttribute#normalized

The attribute offset into the buffer.

Applies the given 4x4 matrix to the given attribute. Only works with
item size 3.

The matrix to apply.

Applies the given 3x3 normal matrix to the given attribute. Only works with
item size 3.

The normal matrix to apply.

Returns a new buffer attribute with copied values from this instance.

If no parameter is provided, cloning an interleaved buffer attribute will de-interleave buffer data.

An object with interleaved buffers that allows to retain the interleaved property.

Returns the given component of the vector at the given index.

The index into the buffer attribute.

The component index.

Returns the w component of the vector at the given index.

The index into the buffer attribute.

Returns the x component of the vector at the given index.

The index into the buffer attribute.

Returns the y component of the vector at the given index.

The index into the buffer attribute.

Returns the z component of the vector at the given index.

The index into the buffer attribute.

Sets the given value to the given component of the vector at the given index.

The index into the buffer attribute.

The component index.

The value to set.

Sets the w component of the vector at the given index.

The index into the buffer attribute.

The value to set.

Sets the x component of the vector at the given index.

The index into the buffer attribute.

The value to set.

Sets the x and y component of the vector at the given index.

The index into the buffer attribute.

The value for the x component to set.

The value for the y component to set.

Sets the x, y and z component of the vector at the given index.

The index into the buffer attribute.

The value for the x component to set.

The value for the y component to set.

The value for the z component to set.

Sets the x, y, z and w component of the vector at the given index.

The index into the buffer attribute.

The value for the x component to set.

The value for the y component to set.

The value for the z component to set.

The value for the w component to set.

Sets the y component of the vector at the given index.

The index into the buffer attribute.

The value to set.

Sets the z component of the vector at the given index.

The index into the buffer attribute.

The value to set.

Serializes the buffer attribute into JSON.

If no parameter is provided, cloning an interleaved buffer attribute will de-interleave buffer data.

An optional value holding meta information about the serialization.

Applies the given 4x4 matrix to the given attribute. Only works with
item size 3 and with direction vectors.

The matrix to apply.

src/core/InterleavedBufferAttribute.js

