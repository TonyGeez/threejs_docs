# ObjectLoader

A loader for loading a JSON resource in the JSON Object/Scene format.
The files are internally loaded via FileLoader.

Constructs a new object loader.

The loading manager.

Starts loading from the given URL and pass the loaded 3D object to the onLoad() callback.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

Async version of ObjectLoader#load.

The path/URL of the file to be loaded. This can also be a data URI.

Executed while the loading is in progress.

Parses the given JSON. This is used internally by ObjectLoader#load
but can also be used directly to parse a previously loaded JSON structure.

The serialized 3D object.

Executed when all resources (e.g. textures) have been fully loaded.

Async version of ObjectLoader#parse.

The serialized 3D object.

src/loaders/ObjectLoader.js

```javascript
const loader = new THREE.ObjectLoader();
const obj = await loader.loadAsync( 'models/json/example.json' );
scene.add( obj );
// Alternatively, to parse a previously loaded JSON structure
const object = await loader.parseAsync( a_json_object );
scene.add( object );
```

