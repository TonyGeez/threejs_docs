# BufferNode

EventDispatcher → Node → InputNode → UniformNode →

A special type of uniform node which represents array-like data
as uniform buffers. The access usually happens via element()
which returns an instance of ArrayElementNode. For example:

In general, it is recommended to use the more managed UniformArrayNode
since it handles more input types and automatically cares about buffer paddings.

Constructs a new buffer node.

Array-like buffer data.

The data type of the buffer.

The count of buffer elements.

Default is 0.

The uniform node that holds the value of the reference node.

Default is 0.

The data type of the buffer.

This flag can be used for type testing.

Default is true.

The data type of the buffer elements.

The current node builder.

Overwrites the default implementation to return a fixed value 'buffer'.

The current node builder.

src/nodes/accessors/BufferNode.js

```javascript
const bufferNode = buffer( array, 'mat4', count );
const matrixNode = bufferNode.element( index ); // access a matrix from the buffer
```

