# ShapeGeometry

EventDispatcher → BufferGeometry →

Creates an one-sided polygonal geometry from one or more path shapes.

Constructs a new shape geometry.

A shape or an array of shapes.

Number of segments per shape.

Default is 12.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

An array of shapes.

src/geometries/ShapeGeometry.js

```javascript
const arcShape = new THREE.Shape()
	.moveTo( 5, 1 )
	.absarc( 1, 1, 4, 0, Math.PI * 2, false );
const geometry = new THREE.ShapeGeometry( arcShape );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00, side: THREE.DoubleSide } );
const mesh = new THREE.Mesh( geometry, material ) ;
scene.add( mesh );
```

