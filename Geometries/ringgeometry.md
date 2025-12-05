# RingGeometry

EventDispatcher → BufferGeometry →

A class for generating a two-dimensional ring geometry.

Constructs a new ring geometry.

The inner radius of the ring.

Default is 0.5.

The outer radius of the ring.

Default is 1.

Number of segments. A higher number means the ring will be more round. Minimum is 3.

Default is 32.

Number of segments per ring segment. Minimum is 1.

Default is 1.

Starting angle in radians.

Default is 0.

Central angle in radians.

Default is Math.PI*2.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/RingGeometry.js

```javascript
const geometry = new THREE.RingGeometry( 1, 5, 32 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00, side: THREE.DoubleSide } );
const mesh = new THREE.Mesh( geometry, material );
scene.add( mesh );
```

