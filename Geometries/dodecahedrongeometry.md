# DodecahedronGeometry

EventDispatcher → BufferGeometry → PolyhedronGeometry →

A geometry class for representing a dodecahedron.

Constructs a new dodecahedron geometry.

Radius of the dodecahedron.

Default is 1.

Setting this to a value greater than 0 adds vertices making it no longer a dodecahedron.

Default is 0.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/DodecahedronGeometry.js

```javascript
const geometry = new THREE.DodecahedronGeometry();
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const dodecahedron = new THREE.Mesh( geometry, material );
scene.add( dodecahedron );
```

