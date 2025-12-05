# TorusKnotGeometry

EventDispatcher → BufferGeometry →

Creates a torus knot, the particular shape of which is defined by a pair
of coprime integers, p and q. If p and q are not coprime, the result will
be a torus link.

Constructs a new torus knot geometry.

Radius of the torus knot.

Default is 1.

Radius of the tube.

Default is 0.4.

The number of tubular segments.

Default is 64.

The number of radial segments.

Default is 8.

This value determines, how many times the geometry winds around its axis of rotational symmetry.

Default is 2.

This value determines, how many times the geometry winds around a circle in the interior of the torus.

Default is 3.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/TorusKnotGeometry.js

```javascript
const geometry = new THREE.TorusKnotGeometry( 10, 3, 100, 16 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const torusKnot = new THREE.Mesh( geometry, material );
scene.add( torusKnot );
```

