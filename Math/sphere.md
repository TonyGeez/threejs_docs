# Sphere

An analytical 3D sphere defined by a center and radius. This class is mainly
used as a Bounding Sphere for 3D objects.

Constructs a new sphere.

The center of the sphere

Default is (0,0,0).

The radius of the sphere.

Default is -1.

The center of the sphere

This flag can be used for type testing.

Default is true.

The radius of the sphere.

Transforms this sphere with the given 4x4 transformation matrix.

The transformation matrix.

Clamps a point within the sphere. If the point is outside the sphere, it
will clamp it to the closest point on the edge of the sphere. Points
already inside the sphere will not be affected.

The plane to clamp.

The target vector that is used to store the method's result.

Returns a new sphere with copied values from this instance.

Returns true if this sphere contains the given point inclusive of
the surface of the sphere.

The point to check.

Copies the values of the given sphere to this instance.

The sphere to copy.

Returns the closest distance from the boundary of the sphere to the
given point. If the sphere contains the point, the distance will
be negative.

The point to compute the distance to.

Returns true if this sphere is equal with the given one.

The sphere to test for equality.

Expands the boundaries of this sphere to include the given point.

The point to include.

Returns a serialized structure of the bounding sphere.

The serialized json to set the sphere from.

Returns a bounding box that encloses this sphere.

The target box that is used to store the method's result.

Returns true if this sphere intersects with the given box.

The box to test.

Returns true if this sphere intersects with the given plane.

The plane to test.

Returns true if this sphere intersects with the given one.

The sphere to test.

Returns true if the sphere is empty (the radius set to a negative number).

Spheres with a radius of 0 contain only their center point and are not
considered to be empty.

Makes this sphere empty which means in encloses a zero space in 3D.

Sets the sphere's components by copying the given values.

The center.

The radius.

Computes the minimum bounding sphere for list of points.
If the optional center point is given, it is used as the sphere's
center. Otherwise, the center of the axis-aligned bounding box
encompassing the points is calculated.

A list of points in 3D space.

The center of the sphere.

Returns a serialized structure of the bounding sphere.

Translates the sphere's center by the given offset.

The offset.

Expands this sphere to enclose both the original sphere and the given sphere.

The sphere to include.

src/math/Sphere.js

