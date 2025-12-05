# Box3Helper

EventDispatcher → Object3D → Line → LineSegments →

A helper object to visualize an instance of Box3.

Constructs a new box3 helper.

The box to visualize.

The box's color.

Default is 0xffff00.

The box being visualized.

Frees the GPU-related resources allocated by this instance. Call this
method whenever this instance is no longer used in your app.

src/helpers/Box3Helper.js

```javascript
const box = new THREE.Box3();
box.setFromCenterAndSize( new THREE.Vector3( 1, 1, 1 ), new THREE.Vector3( 2, 1, 3 ) );
const helper = new THREE.Box3Helper( box, 0xffff00 );
scene.add( helper )
```

