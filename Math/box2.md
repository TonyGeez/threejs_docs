# Box2

Represents an axis-aligned bounding box (AABB) in 2D space.

Constructs a new bounding box.

A vector representing the lower boundary of the box.

Default is (Infinity,Infinity).

A vector representing the upper boundary of the box.

Default is (-Infinity,-Infinity).

This flag can be used for type testing.

Default is true.

The upper boundary of the box.

The lower boundary of the box.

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

Expands the boundaries of this box to include the given point.

The point that should be included by the bounding box.

Expands each dimension of the box by the given scalar. If negative, the
dimensions of the box will be contracted.

The scalar value that should expand the bounding box.

Expands this box equilaterally by the given vector. The width of this
box will be expanded by the x component of the vector in both
directions. The height of this box will be expanded by the y component of
the vector in both directions.

The vector that should expand the bounding box.

Returns the center point of this box.

The target vector that is used to store the method's result.

Returns a point as a proportion of this box's width and height.

A point in 2D space.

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

Returns true if this box includes zero points within its bounds.
Note that a box with equal lower and upper bounds still includes one
point, the one both bounds share.

Makes this box empty which means in encloses a zero space in 2D.

Sets the lower and upper boundaries of this box.
Please note that this method only copies the values from the given objects.

The lower boundary of the box.

The upper boundary of the box.

Centers this box on the given center vector and sets this box's width, height and
depth to the given size values.

The center of the box.

The x and y dimensions of the box.

Sets the upper and lower bounds of this box so it encloses the position data
in the given array.

An array holding 2D position data as instances of Vector2.

Adds the given offset to both the upper and lower bounds of this bounding box,
effectively moving it in 2D space.

The offset that should be used to translate the bounding box.

Computes the union of this box and another and the given one, setting the upper
bound of this box to the greater of the two boxes' upper bounds and the
lower bound of this box to the lesser of the two boxes' lower bounds.

The bounding box that will be unioned with this instance.

src/math/Box2.js

