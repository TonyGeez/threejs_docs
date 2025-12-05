# Triangle

A geometric triangle as defined by three vectors representing its three corners.

Constructs a new triangle.

The first corner of the triangle.

Default is (0,0,0).

The second corner of the triangle.

Default is (0,0,0).

The third corner of the triangle.

Default is (0,0,0).

The first corner of the triangle.

The second corner of the triangle.

The third corner of the triangle.

Returns a new triangle with copied values from this instance.

Returns the closest point on the triangle to the given point.

The point to compute the closest point for.

The target vector that is used to store the method's result.

Returns true if the given point, when projected onto the plane of the
triangle, lies within the triangle.

The point in 3D space to test.

Copies the values of the given triangle to this instance.

The triangle to copy.

Returns true if this triangle is equal with the given one.

The triangle to test for equality.

Computes the area of the triangle.

Computes a barycentric coordinates from the given vector.
Returns null if the triangle is degenerate.

A point in 3D space.

The target vector that is used to store the method's result.

Computes the value barycentrically interpolated for the given point on the
triangle. Returns null if the triangle is degenerate.

Position of interpolated point.

Value to interpolate of first vertex.

Value to interpolate of second vertex.

Value to interpolate of third vertex.

The target vector that is used to store the method's result.

Computes the midpoint of the triangle.

The target vector that is used to store the method's result.

Computes the normal of the triangle.

The target vector that is used to store the method's result.

Computes a plane the triangle lies within.

The target vector that is used to store the method's result.

Returns true if this triangle intersects with the given box.

The box to intersect.

Returns true if the triangle is oriented towards the given direction.

The (normalized) direction vector.

Sets the triangle's vertices by copying the given values.

The first corner of the triangle.

The second corner of the triangle.

The third corner of the triangle.

Sets the triangle's vertices by copying the given attribute values.

A buffer attribute with 3D points data.

The attribute index representing the first corner of the triangle.

The attribute index representing the second corner of the triangle.

The attribute index representing the third corner of the triangle.

Sets the triangle's vertices by copying the given array values.

An array with 3D points.

The array index representing the first corner of the triangle.

The array index representing the second corner of the triangle.

The array index representing the third corner of the triangle.

Returns true if the given point, when projected onto the plane of the
triangle, lies within the triangle.

The point in 3D space to test.

The first corner of the triangle.

The second corner of the triangle.

The third corner of the triangle.

Computes a barycentric coordinates from the given vector.
Returns null if the triangle is degenerate.

A point in 3D space.

The first corner of the triangle.

The second corner of the triangle.

The third corner of the triangle.

The target vector that is used to store the method's result.

Computes the value barycentrically interpolated for the given attribute and indices.

The attribute to interpolate.

Index of first vertex.

Index of second vertex.

Index of third vertex.

The barycoordinate value to use to interpolate.

The target vector that is used to store the method's result.

Computes the value barycentrically interpolated for the given point on the
triangle. Returns null if the triangle is degenerate.

Position of interpolated point.

The first corner of the triangle.

The second corner of the triangle.

The third corner of the triangle.

Value to interpolate of first vertex.

Value to interpolate of second vertex.

Value to interpolate of third vertex.

The target vector that is used to store the method's result.

Computes the normal vector of a triangle.

The first corner of the triangle.

The second corner of the triangle.

The third corner of the triangle.

The target vector that is used to store the method's result.

Returns true if the triangle is oriented towards the given direction.

The first corner of the triangle.

The second corner of the triangle.

The third corner of the triangle.

The (normalized) direction vector.

src/math/Triangle.js

