# DataTextureLoader

Abstract base class for loading binary texture formats RGBE, EXR or TGA.
Textures are internally loaded via FileLoader.

Derived classes have to implement the parse() method which holds the parsing
for the respective format.

Constructs a new data texture loader.

The loading manager.

Starts loading from the given URL and passes the loaded data texture
to the onLoad() callback. The method also returns a new texture object which can
directly be used for material creation. If you do it this way, the texture
may pop up in your scene once the respective loading process is finished.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

Represents the result object type of the parse() method.

An object holding width, height and the texture data.

The width of the base mip.

The width of the base mip.

The texture data.

The texture format.

The texture type.

If set to true, the texture is flipped along the vertical axis when uploaded to the GPU.

The wrapS value.

Default is ClampToEdgeWrapping.

The wrapT value.

Default is ClampToEdgeWrapping.

The anisotropy value.

Default is 1.

Whether to generate mipmaps or not.

The color space.

The mag filter.

The min filter.

The mipmaps.

src/loaders/DataTextureLoader.js

