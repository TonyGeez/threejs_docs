# PlaneGeometry

EventDispatcher → BufferGeometry →

A geometry class for representing a plane.

Constructs a new plane geometry.

The width along the X axis.

Default is 1.

The height along the Y axis

Default is 1.

The number of segments along the X axis.

Default is 1.

The number of segments along the Y axis.

Default is 1.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/PlaneGeometry.js

```javascript
const geometry = new THREE.PlaneGeometry( 1, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00, side: THREE.DoubleSide } );
const plane = new THREE.Mesh( geometry, material );
scene.add( plane );
```

