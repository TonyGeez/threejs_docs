# ExtrudeGeometry

EventDispatcher → BufferGeometry →

Creates extruded geometry from a path shape.

Constructs a new extrude geometry.

A shape or an array of shapes.

The extrude settings.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

An array of shapes.

Represents the options type of the geometry's constructor.

Number of points on the curves.

Default is 12.

Number of points used for subdividing segments along the depth of the extruded spline.

Default is 1.

Depth to extrude the shape.

Default is 1.

Whether to beveling to the shape or not.

Default is true.

How deep into the original shape the bevel goes.

Default is 0.2.

Distance from the shape outline that the bevel extends.

Default is bevelThickness-0.1.

Distance from the shape outline that the bevel starts.

Default is 0.

Number of bevel layers.

Default is 3.

A 3D spline path along which the shape should be extruded. Bevels not supported for path extrusion.

Default is null.

An object that provides UV generator functions for custom UV generation.

src/geometries/ExtrudeGeometry.js

```javascript
const length = 12, width = 8;
const shape = new THREE.Shape();
shape.moveTo( 0,0 );
shape.lineTo( 0, width );
shape.lineTo( length, width );
shape.lineTo( length, 0 );
shape.lineTo( 0, 0 );
const geometry = new THREE.ExtrudeGeometry( shape );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const mesh = new THREE.Mesh( geometry, material ) ;
scene.add( mesh );
```

