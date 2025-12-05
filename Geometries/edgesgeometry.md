# EdgesGeometry

EventDispatcher → BufferGeometry →

Can be used as a helper object to view the edges of a geometry.

Note: It is not yet possible to serialize/deserialize instances of this class.

Constructs a new edges geometry.

The geometry.

Default is null.

An edge is only rendered if the angle (in degrees)
between the face normals of the adjoining faces exceeds this value.

Default is 1.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

src/geometries/EdgesGeometry.js

```javascript
const geometry = new THREE.BoxGeometry();
const edges = new THREE.EdgesGeometry( geometry );
const line = new THREE.LineSegments( edges );
scene.add( line );
```

