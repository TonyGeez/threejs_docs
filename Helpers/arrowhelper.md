# ArrowHelper

EventDispatcher → Object3D →

An 3D arrow object for visualizing directions.

Constructs a new arrow helper.

The (normalized) direction vector.

Default is (0, 0, 1).

Point at which the arrow starts.

Default is (0, 0, 0).

Length of the arrow in world units.

Default is 1.

Color of the arrow.

Default is 0xffff00.

The length of the head of the arrow.

Default is length*0.2.

The width of the head of the arrow.

Default is headLength*0.2.

The cone part of the arrow helper.

The line part of the arrow helper.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

Sets the color of the helper.

The color to set.

Sets the direction of the helper.

The normalized direction vector.

Sets the length of the helper.

Length of the arrow in world units.

The length of the head of the arrow.

Default is length*0.2.

The width of the head of the arrow.

Default is headLength*0.2.

src/helpers/ArrowHelper.js

```javascript
const dir = new THREE.Vector3( 1, 2, 0 );
//normalize the direction vector (convert to vector of length 1)
dir.normalize();
const origin = new THREE.Vector3( 0, 0, 0 );
const length = 1;
const hex = 0xffff00;
const arrowHelper = new THREE.ArrowHelper( dir, origin, length, hex );
scene.add( arrowHelper );
```

