# Fog

This class can be used to define a linear fog that grows linearly denser
with the distance.

Constructs a new fog.

The fog's color.

The minimum distance to start applying fog.

Default is 1.

The maximum distance at which fog stops being calculated and applied.

Default is 1000.

The fog's color.

The maximum distance at which fog stops being calculated and applied.
Objects that are more than far units away from the active camera won't
be affected by fog.

Default is 1000.

This flag can be used for type testing.

Default is true.

The name of the fog.

The minimum distance to start applying fog. Objects that are less than
near units from the active camera won't be affected by fog.

Default is 1.

Returns a new fog with copied values from this instance.

Serializes the fog into JSON.

An optional value holding meta information about the serialization.

src/scenes/Fog.js

```javascript
const scene = new THREE.Scene();
scene.fog = new THREE.Fog( 0xcccccc, 10, 15 );
```

