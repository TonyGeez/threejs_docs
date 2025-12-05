# BufferGeometryLoader

Class for loading geometries. The files are internally
loaded via FileLoader.

Constructs a new geometry loader.

The loading manager.

Starts loading from the given URL and pass the loaded geometry to the onLoad() callback.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

Parses the given JSON object and returns a geometry.

The serialized geometry.

src/loaders/BufferGeometryLoader.js

```javascript
const loader = new THREE.BufferGeometryLoader();
const geometry = await loader.loadAsync( 'models/json/pressure.json' );
const material = new THREE.MeshBasicMaterial( { color: 0xF5F5F5 } );
const object = new THREE.Mesh( geometry, material );
scene.add( object );
```

