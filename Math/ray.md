# Ray

A ray that emits from an origin in a certain direction. The class is used by
Raycaster to assist with raycasting. Raycasting is used for
mouse picking (working out what objects in the 3D space the mouse is over)
amongst other things.

Constructs a new ray.

The origin of the ray.

Default is (0,0,0).

The (normalized) direction of the ray.

Default is (0,0,-1).

The (normalized) direction of the ray.

The origin of the ray.

Transforms this ray with the given 4x4 transformation matrix.

The transformation matrix.

Returns a vector that is located at a given distance along this ray.

The distance along the ray to retrieve a position for.

The target vector that is used to store the method's result.

Returns a new ray with copied values from this instance.

Returns the point along this ray that is closest to the given point.

A point in 3D space to get the closet location on the ray for.

The target vector that is used to store the method's result.

Copies the values of the given ray to this instance.

The ray to copy.

Returns the squared distance of the closest approach between this ray and the given point.

A point in 3D space to compute the distance to.

Returns the squared distance between this ray and the given line segment.

The start point of the line segment.

The end point of the line segment.

When provided, it receives the point on this ray that is closest to the segment.

When provided, it receives the point on the line segment that is closest to this ray.

Computes the distance from the ray's origin to the given plane. Returns null if the ray
does not intersect with the plane.

The plane to compute the distance to.

Returns the distance of the closest approach between this ray and the given point.

A point in 3D space to compute the distance to.

Returns true if this ray is equal with the given one.

The ray to test for equality.

Intersects this ray with the given bounding box, returning the intersection
point or null if there is no intersection.

The box to intersect.

The target vector that is used to store the method's result.

Intersects this ray with the given plane, returning the intersection
point or null if there is no intersection.

The plane to intersect.

The target vector that is used to store the method's result.

Intersects this ray with the given sphere, returning the intersection
point or null if there is no intersection.

The sphere to intersect.

The target vector that is used to store the method's result.

Intersects this ray with the given triangle, returning the intersection
point or null if there is no intersection.

The first vertex of the triangle.

The second vertex of the triangle.

The third vertex of the triangle.

Whether to use backface culling or not.

The target vector that is used to store the method's result.

Returns true if this ray intersects with the given box.

The box to intersect.

Returns true if this ray intersects with the given plane.

The plane to intersect.

Returns true if this ray intersects with the given sphere.

The sphere to intersect.

Adjusts the direction of the ray to point at the given vector in world space.

The target position.

Shift the origin of this ray along its direction by the given distance.

The distance along the ray to interpolate.

Sets the ray's components by copying the given values.

The origin.

The direction.

src/math/Ray.js

