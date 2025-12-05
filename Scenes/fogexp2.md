# FogExp2

This class can be used to define an exponential squared fog,
which gives a clear view near the camera and a faster than exponentially
densening fog farther from the camera.

Constructs a new fog.

The fog's color.

Defines how fast the fog will grow dense.

Default is 0.00025.

The fog's color.

Defines how fast the fog will grow dense.

Default is 0.00025.

This flag can be used for type testing.

Default is true.

The name of the fog.

Returns a new fog with copied values from this instance.

Serializes the fog into JSON.

An optional value holding meta information about the serialization.

src/scenes/FogExp2.js

```javascript
const scene = new THREE.Scene();
scene.fog = new THREE.FogExp2( 0xcccccc, 0.002 );
```

