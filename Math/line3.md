# Line3

An analytical line segment in 3D space represented by a start and end point.

Constructs a new line segment.

Start of the line segment.

Default is (0,0,0).

End of the line segment.

Default is (0,0,0).

End of the line segment.

Start of the line segment.

Applies a 4x4 transformation matrix to this line segment.

The transformation matrix.

Returns a vector at a certain position along the line segment.

A value between [0,1] to represent a position along the line segment.

The target vector that is used to store the method's result.

Returns a new line segment with copied values from this instance.

Returns the closest point on the line for a given point.

The point to compute the closest point on the line for.

Whether to clamp the result to the range [0,1] or not.

The target vector that is used to store the method's result.

Returns a point parameter based on the closest point as projected on the line segment.

The point for which to return a point parameter.

Whether to clamp the result to the range [0,1] or not.

Copies the values of the given line segment to this instance.

The line segment to copy.

Returns the delta vector of the line segment's start and end point.

The target vector that is used to store the method's result.

Returns the Euclidean distance between the line' start and end point.

Returns the squared Euclidean distance between the line' start and end point.

Returns the closest squared distance between this line segment and the given one.

The line segment to compute the closest squared distance to.

The closest point on this line segment.

The closest point on the given line segment.

Returns true if this line segment is equal with the given one.

The line segment to test for equality.

Returns the center of the line segment.

The target vector that is used to store the method's result.

Sets the start and end values by copying the given vectors.

The start point.

The end point.

src/math/Line3.js

