# SphereGeometry

EventDispatcher → BufferGeometry →

A class for generating a sphere geometry.

Constructs a new sphere geometry.

The sphere radius.

Default is 1.

The number of horizontal segments. Minimum value is 3.

Default is 32.

The number of vertical segments. Minimum value is 2.

Default is 16.

The horizontal starting angle in radians.

Default is 0.

The horizontal sweep angle size.

Default is Math.PI*2.

The vertical starting angle in radians.

Default is 0.

The vertical sweep angle size.

Default is Math.PI.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/SphereGeometry.js

```javascript
const geometry = new THREE.SphereGeometry( 15, 32, 16 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const sphere = new THREE.Mesh( geometry, material );
scene.add( sphere );
```

