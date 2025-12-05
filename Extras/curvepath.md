# CurvePath

A base class extending Curve. CurvePath is simply an
array of connected curves, but retains the API of a curve.

Constructs a new curve path.

Whether the path should automatically be closed
by a line curve.

Default is false.

An array of curves defining the
path.

Adds a curve to this curve path.

The curve to add.

Adds a line curve to close the path.

Returns list of cumulative curve lengths of the defined curves.

This method returns a vector in 2D or 3D space (depending on the curve definitions)
for the given interpolation factor.

A interpolation factor representing a position on the curve. Must be in the range [0,1].

The optional target vector the result is written to.

src/extras/core/CurvePath.js

