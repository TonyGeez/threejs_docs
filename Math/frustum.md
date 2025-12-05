# Frustum

Frustums are used to determine what is inside the camera's field of view.
They help speed up the rendering process - objects which lie outside a camera's
frustum can safely be excluded from rendering.

This class is mainly intended for use internally by a renderer.

Constructs a new frustum.

The first plane that encloses the frustum.

The second plane that encloses the frustum.

The third plane that encloses the frustum.

The fourth plane that encloses the frustum.

The fifth plane that encloses the frustum.

The sixth plane that encloses the frustum.

This array holds the planes that enclose the frustum.

Returns a new frustum with copied values from this instance.

Returns true if the given point lies within the frustum.

The point to test.

Copies the values of the given frustum to this instance.

The frustum to copy.

Returns true if the given bounding box is intersecting this frustum.

The bounding box to test.

Returns true if the 3D object's bounding sphere is intersecting this frustum.

Note that the 3D object must have a geometry so that the bounding sphere can be calculated.

The 3D object to test.

Returns true if the given bounding sphere is intersecting this frustum.

The bounding sphere to test.

Returns true if the given sprite is intersecting this frustum.

The sprite to test.

Sets the frustum planes by copying the given planes.

The first plane that encloses the frustum.

The second plane that encloses the frustum.

The third plane that encloses the frustum.

The fourth plane that encloses the frustum.

The fifth plane that encloses the frustum.

The sixth plane that encloses the frustum.

Sets the frustum planes from the given projection matrix.

The projection matrix.

The coordinate system.

Whether to use a reversed depth.

Default is false.

src/math/Frustum.js

