# StorageArrayTexture

EventDispatcher → Texture →

This special type of texture is intended for compute shaders.
It can be used to compute the data of a texture with a compute shader.

Note: This type of texture can only be used with WebGPURenderer
and a WebGPU backend.

Constructs a new storage texture.

The storage texture's width.

Default is 1.

The storage texture's height.

Default is 1.

The storage texture's depth.

Default is 1.

The image object which just represents the texture's dimension.

This flag can be used for type testing.

Default is true.

The default magFilter for storage textures is THREE.LinearFilter.

The default minFilter for storage textures is THREE.LinearFilter.

Sets the size of the storage array texture.

The new width of the storage texture.

The new height of the storage texture.

The new depth of the storage texture.

src/renderers/common/StorageArrayTexture.js

