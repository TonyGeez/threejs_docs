# PolyhedronGeometry

EventDispatcher → BufferGeometry →

A polyhedron is a solid in three dimensions with flat faces. This class
will take an array of vertices, project them onto a sphere, and then
divide them up to the desired level of detail.

Constructs a new polyhedron geometry.

A flat array of vertices describing the base shape.

A flat array of indices describing the base shape.

The radius of the shape.

Default is 1.

How many levels to subdivide the geometry. The more detail, the smoother the shape.

Default is 0.

Holds the constructor parameters that have been
used to generate the geometry. Any modification
after instantiation does not change the geometry.

Factory method for creating an instance of this class from the given
JSON object.

A JSON object representing the serialized geometry.

src/geometries/PolyhedronGeometry.js

