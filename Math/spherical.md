# Spherical

This class can be used to represent points in 3D space as
Spherical coordinates.

Constructs a new spherical.

The radius, or the Euclidean distance (straight-line distance) from the point to the origin.

Default is 1.

The polar angle in radians from the y (up) axis.

Default is 0.

The equator/azimuthal angle in radians around the y (up) axis.

Default is 0.

The polar angle in radians from the y (up) axis.

Default is 0.

The radius, or the Euclidean distance (straight-line distance) from the point to the origin.

Default is 1.

The equator/azimuthal angle in radians around the y (up) axis.

Default is 0.

Returns a new spherical with copied values from this instance.

Copies the values of the given spherical to this instance.

The spherical to copy.

Restricts the polar angle [page:.phi phi] to be between 0.000001 and pi -
0.000001.

Sets the spherical components by copying the given values.

The radius.

The polar angle.

The azimuthal angle.

Sets the spherical components from the given Cartesian coordinates.

The x value.

The y value.

The z value.

Sets the spherical components from the given vector which is assumed to hold
Cartesian coordinates.

The vector to set.

src/math/Spherical.js

