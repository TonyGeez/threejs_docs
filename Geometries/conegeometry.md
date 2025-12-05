# ConeGeometry

EventDispatcher → BufferGeometry → CylinderGeometry →

A geometry class for representing a cone.

Constructs a new cone geometry.

Radius of the cone base.

Default is 1.

Height of the cone.

Default is 1.

Number of segmented faces around the circumference of the cone.

Default is 32.

Number of rows of faces along the height of the cone.

Default is 1.

Whether the base of the cone is open or capped.

Default is false.

Start angle for first segment, in radians.

Default is 0.

The central angle, often called theta, of the circular sector, in radians.
The default value results in a complete cone.

Default is Math.PI*2.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/ConeGeometry.js

```javascript
const geometry = new THREE.ConeGeometry( 5, 20, 32 );
const material = new THREE.MeshBasicMaterial( { color: 0xffff00 } );
const cone = new THREE.Mesh(geometry, material );
scene.add( cone );
```

