# CompressedTexture

EventDispatcher → Texture →

Creates a texture based on data in compressed form.

These texture are usually loaded with CompressedTextureLoader.

Constructs a new compressed texture.

This array holds for all mipmaps (including the bases mip)
the data and dimensions.

The width of the texture.

The height of the texture.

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

Default is LinearFilter.

The min filter value.

Default is LinearMipmapLinearFilter.

The anisotropy value.

Default is Texture.DEFAULT_ANISOTROPY.

The color space.

Default is NoColorSpace.

If set to true, the texture is flipped along the vertical axis when
uploaded to the GPU.

Overwritten and set to false by default since it is not possible to
flip compressed textures.

Default is false.

Whether to generate mipmaps (if possible) for a texture.

Overwritten and set to false by default since it is not
possible to generate mipmaps for compressed data. Mipmaps
must be embedded in the compressed texture file.

Default is false.

The image property of a compressed texture just defines its dimensions.

This flag can be used for type testing.

Default is true.

This array holds for all mipmaps (including the bases mip) the data and dimensions.

src/textures/CompressedTexture.js

