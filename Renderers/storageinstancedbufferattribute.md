# StorageInstancedBufferAttribute

BufferAttribute → InstancedBufferAttribute →

This special type of instanced buffer attribute is intended for compute shaders.
In earlier three.js versions it was only possible to update attribute data
on the CPU via JavaScript and then upload the data to the GPU. With the
new material system and renderer it is now possible to use compute shaders
to compute the data for an attribute more efficiently on the GPU.

The idea is to create an instance of this class and provide it as an input
to StorageBufferNode.

Note: This type of buffer attribute can only be used with WebGPURenderer.

Constructs a new storage instanced buffer attribute.

The item count. It is also valid to pass a typed array as an argument.
The subsequent parameters are then obsolete.

The item size.

A typed array constructor.

Default is Float32Array.

This flag can be used for type testing.

Default is true.

src/renderers/common/StorageInstancedBufferAttribute.js

