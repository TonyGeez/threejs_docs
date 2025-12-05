# DepthTexture

EventDispatcher → Texture →

This class can be used to automatically save the depth information of a
rendering into a texture.

Constructs a new depth texture.

The width of the texture.

The height of the texture.

The texture type.

Default is UnsignedIntType.

The texture mapping.

Default is Texture.DEFAULT_MAPPING.

The wrapS value.

Default is ClampToEdgeWrapping.

The wrapT value.

Default is ClampToEdgeWrapping.

The mag filter value.

Default is LinearFilter.

The min filter value.

Default is LinearFilter.

The anisotropy value.

Default is Texture.DEFAULT_ANISOTROPY.

The texture format.

Default is DepthFormat.

The depth of the texture.

Default is 1.

Code corresponding to the depth compare function.

Default is null.

If set to true, the texture is flipped along the vertical axis when
uploaded to the GPU.

Overwritten and set to false by default.

Default is false.

Whether to generate mipmaps (if possible) for a texture.

Overwritten and set to false by default.

Default is false.

This flag can be used for type testing.

Default is true.

src/textures/DepthTexture.js

