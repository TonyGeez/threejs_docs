# CompressedTextureLoader

Abstract base class for loading compressed texture formats S3TC, ASTC or ETC.
Textures are internally loaded via FileLoader.

Derived classes have to implement the parse() method which holds the parsing
for the respective format.

Constructs a new compressed texture loader.

The loading manager.

Starts loading from the given URL and passes the loaded compressed texture
to the onLoad() callback. The method also returns a new texture object which can
directly be used for material creation. If you do it this way, the texture
may pop up in your scene once the respective loading process is finished.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

Represents the result object type of the parse() method.

The width of the base mip.

The width of the base mip.

Whether the data represent a cubemap or not.

The mipmap count.

An array holding the mipmaps.
Each entry holds the data and the dimensions for each level.

The texture format.

src/loaders/CompressedTextureLoader.js

