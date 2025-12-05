# PlaneHelper

EventDispatcher → Object3D → Line →

A helper object to visualize an instance of Plane.

Constructs a new plane helper.

The plane to be visualized.

The side length of plane helper.

Default is 1.

The helper's color.

Default is 0xffff00.

The plane being visualized.

The side length of plane helper.

Default is 1.

Updates the helper to match the position and direction of the
light being visualized.

src/helpers/PlaneHelper.js

```javascript
const plane = new THREE.Plane( new THREE.Vector3( 1, 1, 0.2 ), 3 );
const helper = new THREE.PlaneHelper( plane, 1, 0xffff00 );
scene.add( helper );
```

