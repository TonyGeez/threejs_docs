# AnimationLoader

Class for loading animation clips in the JSON format. The files are internally
loaded via FileLoader.

Constructs a new animation loader.

The loading manager.

Starts loading from the given URL and pass the loaded animations as an array
holding instances of AnimationClip to the onLoad() callback.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

Parses the given JSON object and returns an array of animation clips.

The serialized animation clips.

src/loaders/AnimationLoader.js

```javascript
const loader = new THREE.AnimationLoader();
const animations = await loader.loadAsync( 'animations/animation.js' );
```

