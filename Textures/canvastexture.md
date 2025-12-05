# CanvasTexture

EventDispatcher → Texture →

Creates a texture from a canvas element.

This is almost the same as the base texture class, except that it sets Texture#needsUpdate
to true immediately since a canvas can directly be used for rendering.

Constructs a new texture.

The HTML canvas element.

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

The texture format.

Default is RGBAFormat.

The texture type.

Default is UnsignedByteType.

The anisotropy value.

Default is Texture.DEFAULT_ANISOTROPY.

This flag can be used for type testing.

Default is true.

src/textures/CanvasTexture.js

