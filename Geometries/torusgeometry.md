# TorusGeometry

EventDispatcher → BufferGeometry →

A geometry class for representing an torus.

Constructs a new torus geometry.

Radius of the torus, from the center of the torus to the center of the tube.

Default is 1.

Radius of the tube. Must be smaller than radius.

Default is 0.4.

The number of radial segments.

Default is 12.

The number of tubular segments.

Default is 48.

Central angle in radians.

Default is Math.PI*2.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/TorusGeometry.js

```javascript
const geometry = new THREE.TorusGeometry( 10, 3, 16, 100 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const torus = new THREE.Mesh( geometry, material );
scene.add( torus );
```

