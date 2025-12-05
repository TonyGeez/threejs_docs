# CapsuleGeometry

EventDispatcher → BufferGeometry →

A geometry class for representing a capsule.

Constructs a new capsule geometry.

Radius of the capsule.

Default is 1.

Height of the middle section.

Default is 1.

Number of curve segments used to build each cap.

Default is 4.

Number of segmented faces around the circumference of the capsule. Must be an integer >= 3.

Default is 8.

Number of rows of faces along the height of the middle section. Must be an integer >= 1.

Default is 1.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/CapsuleGeometry.js

```javascript
const geometry = new THREE.CapsuleGeometry( 1, 1, 4, 8, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const capsule = new THREE.Mesh( geometry, material );
scene.add( capsule );
```

