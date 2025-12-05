# IcosahedronGeometry

EventDispatcher → BufferGeometry → PolyhedronGeometry →

A geometry class for representing an icosahedron.

Constructs a new icosahedron geometry.

Radius of the icosahedron.

Default is 1.

Setting this to a value greater than 0 adds vertices making it no longer a icosahedron.

Default is 0.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/IcosahedronGeometry.js

```javascript
const geometry = new THREE.IcosahedronGeometry();
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const icosahedron = new THREE.Mesh( geometry, material );
scene.add( icosahedron );
```

