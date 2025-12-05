# Box3

Represents an axis-aligned bounding box (AABB) in 3D space.

Constructs a new bounding box.

A vector representing the lower boundary of the box.

Default is (Infinity,Infinity,Infinity).

A vector representing the upper boundary of the box.

Default is (-Infinity,-Infinity,-Infinity).

This flag can be used for type testing.

Default is true.

The upper boundary of the box.

The lower boundary of the box.

Transforms this bounding box by the given 4x4 transformation matrix.

The transformation matrix.

Clamps the given point within the bounds of this box.

The point to clamp.

The target vector that is used to store the method's result.

Returns a new box with copied values from this instance.

Returns true if this bounding box includes the entirety of the given bounding box.
If this box and the given one are identical, this function also returns true.

The bounding box to test.

Returns true if the given point lies within or on the boundaries of this box.

The point to test.

Copies the values of the given box to this instance.

The box to copy.

Returns the euclidean distance from any edge of this box to the specified point. If
the given point lies inside of this box, the distance will be 0.

The point to compute the distance to.

Returns true if this bounding box is equal with the given one.

The box to test for equality.

Expands the boundaries of this box to include the given 3D object and
its children, accounting for the object's, and children's, world
transforms. The function may result in a larger box than strictly
necessary (unless the precise parameter is set to true).

The 3D object that should expand the bounding box.

If set to true, the method expands the bounding box
as little as necessary at the expense of more computation.

Default is false.

Expands the boundaries of this box to include the given point.

The point that should be included by the bounding box.

Expands each dimension of the box by the given scalar. If negative, the
dimensions of the box will be contracted.

The scalar value that should expand the bounding box.

Expands this box equilaterally by the given vector. The width of this
box will be expanded by the x component of the vector in both
directions. The height of this box will be expanded by the y component of
the vector in both directions. The depth of this box will be
expanded by the z component of the vector in both directions.

The vector that should expand the bounding box.

Returns a serialized structure of the bounding box.

The serialized json to set the box from.

Returns a bounding sphere that encloses this bounding box.

The target sphere that is used to store the method's result.

Returns the center point of this box.

The target vector that is used to store the method's result.

Returns a point as a proportion of this box's width, height and depth.

A point in 3D space.

The target vector that is used to store the method's result.

Returns the dimensions of this box.

The target vector that is used to store the method's result.

Computes the intersection of this bounding box and the given one, setting the upper
bound of this box to the lesser of the two boxes' upper bounds and the
lower bound of this box to the greater of the two boxes' lower bounds. If
there's no overlap, makes this box empty.

The bounding box to intersect with.

Returns true if the given bounding box intersects with this bounding box.

The bounding box to test.

Returns true if the given plane intersects with this bounding box.

The plane to test.

Returns true if the given bounding sphere intersects with this bounding box.

The bounding sphere to test.

Returns true if the given triangle intersects with this bounding box.

The triangle to test.

Returns true if this box includes zero points within its bounds.
Note that a box with equal lower and upper bounds still includes one
point, the one both bounds share.

Makes this box empty which means in encloses a zero space in 3D.

Sets the lower and upper boundaries of this box.
Please note that this method only copies the values from the given objects.

The lower boundary of the box.

The upper boundary of the box.

Sets the upper and lower bounds of this box so it encloses the position data
in the given array.

An array holding 3D position data.

Sets the upper and lower bounds of this box so it encloses the position data
in the given buffer attribute.

A buffer attribute holding 3D position data.

Centers this box on the given center vector and sets this box's width, height and
depth to the given size values.

The center of the box.

The x, y and z dimensions of the box.

Computes the world-axis-aligned bounding box for the given 3D object
(including its children), accounting for the object's, and children's,
world transforms. The function may result in a larger box than strictly necessary.

The 3D object to compute the bounding box for.

If set to true, the method computes the smallest
world-axis-aligned bounding box at the expense of more computation.

Default is false.

Sets the upper and lower bounds of this box so it encloses the position data
in the given array.

An array holding 3D position data as instances of Vector3.

Returns a serialized structure of the bounding box.

Adds the given offset to both the upper and lower bounds of this bounding box,
effectively moving it in 3D space.

The offset that should be used to translate the bounding box.

Computes the union of this box and another and the given one, setting the upper
bound of this box to the greater of the two boxes' upper bounds and the
lower bound of this box to the lesser of the two boxes' lower bounds.

The bounding box that will be unioned with this instance.

src/math/Box3.js

