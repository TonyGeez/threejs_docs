# TetrahedronGeometry

EventDispatcher → BufferGeometry → PolyhedronGeometry →

A geometry class for representing an tetrahedron.

Constructs a new tetrahedron geometry.

Radius of the tetrahedron.

Default is 1.

Setting this to a value greater than 0 adds vertices making it no longer a tetrahedron.

Default is 0.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/TetrahedronGeometry.js

```javascript
const geometry = new THREE.TetrahedronGeometry();
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const tetrahedron = new THREE.Mesh( geometry, material );
scene.add( tetrahedron );
```

