# ImageLoader

A loader for loading images. The class loads images with the HTML Image API.

Please note that ImageLoader has dropped support for progress
events in r84. For an ImageLoader that supports progress events, see
this thread.

Constructs a new image loader.

The loading manager.

Starts loading from the given URL and passes the loaded image
to the onLoad() callback. The method also returns a new Image object which can
directly be used for texture creation. If you do it this way, the texture
may pop up in your scene once the respective loading process is finished.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Unsupported in this loader.

Executed when errors occur.

src/loaders/ImageLoader.js

```javascript
const loader = new THREE.ImageLoader();
const image = await loader.loadAsync( 'image.png' );
```

