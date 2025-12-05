# BoxGeometry

EventDispatcher → BufferGeometry →

A geometry class for a rectangular cuboid with a given width, height, and depth.
On creation, the cuboid is centred on the origin, with each edge parallel to one
of the axes.

Constructs a new box geometry.

The width. That is, the length of the edges parallel to the X axis.

Default is 1.

The height. That is, the length of the edges parallel to the Y axis.

Default is 1.

The depth. That is, the length of the edges parallel to the Z axis.

Default is 1.

Number of segmented rectangular faces along the width of the sides.

Default is 1.

Number of segmented rectangular faces along the height of the sides.

Default is 1.

Number of segmented rectangular faces along the depth of the sides.

Default is 1.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/BoxGeometry.js

```javascript
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
const cube = new THREE.Mesh( geometry, material );
scene.add( cube );
```

