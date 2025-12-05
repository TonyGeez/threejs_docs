# StorageArrayElementNode

EventDispatcher → Node → ArrayElementNode →

This class enables element access on instances of StorageBufferNode.
In most cases, it is indirectly used when accessing elements with the
StorageBufferNode#element method.

Constructs storage buffer element node.

The storage buffer node.

The index node that defines the element access.

This flag can be used for type testing.

Default is true.

The storage buffer node.

src/nodes/utils/StorageArrayElementNode.js

```javascript
const position = positionStorage.element( instanceIndex );
```

