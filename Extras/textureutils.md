# TextureUtils

A class containing utility functions for textures.

Scales the texture as large as possible within its surface without cropping
or stretching the texture. The method preserves the original aspect ratio of
the texture. Akin to CSS object-fit: contain

The texture.

The texture's aspect ratio.

Scales the texture to the smallest possible size to fill the surface, leaving
no empty space. The method preserves the original aspect ratio of the texture.
Akin to CSS object-fit: cover.

The texture.

The texture's aspect ratio.

Configures the texture to the default transformation. Akin to CSS object-fit: fill.

The texture.

Determines how many bytes must be used to represent the texture.

The width of the texture.

The height of the texture.

The texture's format.

The texture's type.

src/extras/TextureUtils.js

