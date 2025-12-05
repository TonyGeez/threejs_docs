# Data3DTexture

EventDispatcher → Texture →

Creates a three-dimensional texture from raw data, with parameters to
divide it into width, height, and depth.

Constructs a new data array texture.

The buffer data.

Default is null.

The width of the texture.

Default is 1.

The height of the texture.

Default is 1.

The depth of the texture.

Default is 1.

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

How the texture is sampled when a texel covers more than one pixel.

Overwritten and set to NearestFilter by default.

Default is NearestFilter.

How the texture is sampled when a texel covers less than one pixel.

Overwritten and set to NearestFilter by default.

Default is NearestFilter.

Specifies the alignment requirements for the start of each pixel row in memory.

Overwritten and set to 1 by default.

Default is 1.

This defines how the texture is wrapped in the depth and corresponds to
W in UVW mapping.

Default is ClampToEdgeWrapping.

src/textures/Data3DTexture.js

