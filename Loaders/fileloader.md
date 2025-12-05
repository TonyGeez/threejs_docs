# FileLoader

A low level class for loading resources with the Fetch API, used internally by
most loaders. It can also be used directly to load any file type that does
not have a loader.

This loader supports caching. If you want to use it, add THREE.Cache.enabled = true;
once to your application.

Constructs a new file loader.

The loading manager.

The expected mime type. Valid values can be found
here

The expected response type.

Default is ''.

Aborts ongoing fetch requests.

Starts loading from the given URL and pass the loaded response to the onLoad() callback.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

Sets the expected mime type of the loaded file.

The mime type.

Sets the expected response type.

The response type.

src/loaders/FileLoader.js

```javascript
const loader = new THREE.FileLoader();
const data = await loader.loadAsync( 'example.txt' );
```

