# Float16BufferAttribute

BufferAttribute →

Convenient class that can be used when creating a Float16 buffer attribute with
a plain Array instance.

This class automatically converts to and from FP16 via Uint16Array since Float16Array
browser support is still problematic.

Constructs a new buffer attribute.

The array holding the attribute data.

The item size.

Whether the data are normalized or not.

Default is false.

src/core/BufferAttribute.js

