# AudioLoader

Class for loading audio buffers. Audios are internally
loaded via FileLoader.

Constructs a new audio loader.

The loading manager.

Starts loading from the given URL and passes the loaded audio buffer
to the onLoad() callback.

The path/URL of the file to be loaded. This can also be a data URI.

Executed when the loading process has been finished.

Executed while the loading is in progress.

Executed when errors occur.

src/loaders/AudioLoader.js

```javascript
const audioListener = new THREE.AudioListener();
const ambientSound = new THREE.Audio( audioListener );
const loader = new THREE.AudioLoader();
const audioBuffer = await loader.loadAsync( 'audio/ambient_ocean.ogg' );
ambientSound.setBuffer( audioBuffer );
ambientSound.play();
```

