# LoadingManager

Handles and keeps track of loaded and pending data. A default global
instance of this class is created and used by loaders if not supplied
manually.

In general that should be sufficient, however there are times when it can
be useful to have separate loaders - for example if you want to show
separate loading bars for objects and textures.

Constructs a new loading manager.

Executes when all items have been loaded.

Executes when single items have been loaded.

Executes when an error occurs.

Used for aborting ongoing requests in loaders using this manager.

Executes when an error occurs.

Default is undefined.

Executes when all items have been loaded.

Default is undefined.

Executes when single items have been loaded.

Default is undefined.

Executes when an item starts loading.

Default is undefined.

Can be used to abort ongoing loading requests in loaders using this manager.
The abort only works if the loaders implement Loader#abort and AbortSignal.any()
is supported in the browser.

Registers a loader with the given regular expression. Can be used to
define what loader should be used in order to load specific files. A
typical use case is to overwrite the default loader for textures.

A regular expression.

A loader that should handle matched cases.

Can be used to retrieve the registered loader for the given file path.

The file path.

This should be called by any loader using the manager when the loader
ended loading an item.

The URL of the loaded item.

This should be called by any loader using the manager when the loader
encounters an error when loading an item.

The URL of the item that produces an error.

This should be called by any loader using the manager when the loader
starts loading an item.

The URL to load.

Removes the loader for the given regular expression.

A regular expression.

Given a URL, uses the URL modifier callback (if any) and returns a
resolved URL. If no URL modifier is set, returns the original URL.

The URL to load.

If provided, the callback will be passed each resource URL before a
request is sent. The callback may return the original URL, or a new URL to
override loading behavior. This behavior can be used to load assets from
.ZIP files, drag-and-drop APIs, and Data URIs.

URL modifier callback. Called with an URL and must return a resolved URL.

src/loaders/LoadingManager.js

```javascript
const manager = new THREE.LoadingManager();
manager.onLoad = () => console.log( 'Loading complete!' );
const loader1 = new OBJLoader( manager );
const loader2 = new ColladaLoader( manager );
```

```javascript
// add handler for TGA textures
manager.addHandler( /\.tga$/i, new TGALoader() );
```

```javascript
const blobs = {'fish.gltf': blob1, 'diffuse.png': blob2, 'normal.png': blob3};
const manager = new THREE.LoadingManager();
// Initialize loading manager with URL callback.
const objectURLs = [];
manager.setURLModifier( ( url ) => {
	url = URL.createObjectURL( blobs[ url ] );
	objectURLs.push( url );
	return url;
} );
// Load as usual, then revoke the blob URLs.
const loader = new GLTFLoader( manager );
loader.load( 'fish.gltf', (gltf) => {
	scene.add( gltf.scene );
	objectURLs.forEach( ( url ) => URL.revokeObjectURL( url ) );
} );
```

