# MaterialLoader

Class for loading geometries. The files are internally
loaded via FileLoader.

This loader does not support node materials. Use NodeMaterialLoader instead.

Constructs a new material loader.

The loading manager.

A dictionary holding textures used by the material.

Creates a material for the given type.

The material type.

Starts loading from the given URL and pass the loaded material to the onLoad() callback.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

Parses the given JSON object and returns a material.

The serialized material.

Textures are not embedded in the material JSON so they have
to be injected before the loading process starts.

A dictionary holding textures for material properties.

Creates a material for the given type.

The material type.

src/loaders/MaterialLoader.js

```javascript
const loader = new THREE.MaterialLoader();
const material = await loader.loadAsync( 'material.json' );
```

