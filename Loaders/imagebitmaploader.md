# ImageBitmapLoader

A loader for loading images as an ImageBitmap.
An ImageBitmap provides an asynchronous and resource efficient pathway to prepare
textures for rendering.

Note that Texture#flipY and Texture#premultiplyAlpha are ignored with image bitmaps.
They needs these configuration on bitmap creation unlike regular images need them on uploading to GPU.

You need to set the equivalent options via ImageBitmapLoader#setOptions instead.

Also note that unlike FileLoader, this loader avoids multiple concurrent requests to the same URL only if Cache is enabled.

Constructs a new image bitmap loader.

The loading manager.

This flag can be used for type testing.

Default is true.

Represents the loader options.

Default is {premultiplyAlpha:'none'}.

Aborts ongoing fetch requests.

Starts loading from the given URL and pass the loaded image bitmap to the onLoad() callback.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Unsupported in this loader.

Executed when errors occur.

Sets the given loader options. The structure of the object must match the options parameter of
createImageBitmap.

The loader options to set.

src/loaders/ImageBitmapLoader.js

```javascript
const loader = new THREE.ImageBitmapLoader();
loader.setOptions( { imageOrientation: 'flipY' } ); // set options if needed
const imageBitmap = await loader.loadAsync( 'image.png' );
const texture = new THREE.Texture( imageBitmap );
texture.needsUpdate = true;
```

