# DataTexture

EventDispatcher → Texture →

Creates a texture directly from raw buffer data.

The interpretation of the data depends on type and format: If the type is
UnsignedByteType, a Uint8Array will be useful for addressing the
texel data. If the format is RGBAFormat, data needs four values for
one texel; Red, Green, Blue and Alpha (typically the opacity).

Constructs a new data texture.

The buffer data.

Default is null.

The width of the texture.

Default is 1.

The height of the texture.

Default is 1.

The texture format.

Default is RGBAFormat.

The texture type.

Default is UnsignedByteType.

The texture mapping.

Default is Texture.DEFAULT_MAPPING.

The wrapS value.

Default is ClampToEdgeWrapping.

The wrapT value.

Default is ClampToEdgeWrapping.

The mag filter value.

Default is NearestFilter.

The min filter value.

Default is NearestFilter.

The anisotropy value.

Default is Texture.DEFAULT_ANISOTROPY.

The color space.

Default is NoColorSpace.

If set to true, the texture is flipped along the vertical axis when
uploaded to the GPU.

Overwritten and set to false by default.

Default is false.

Whether to generate mipmaps (if possible) for a texture.

Overwritten and set to false by default.

Default is false.

The image definition of a data texture.

This flag can be used for type testing.

Default is true.

Specifies the alignment requirements for the start of each pixel row in memory.

Overwritten and set to 1 by default.

Default is 1.

src/textures/DataTexture.js

