# Curve

An abstract base class for creating an analytic curve object that contains methods
for interpolation.

Constructs a new curve.

This value determines the amount of divisions when calculating the
cumulative segment lengths of a curve via Curve#getLengths. To ensure
precision when using methods like Curve#getSpacedPoints, it is
recommended to increase the value of this property if the curve is very large.

Default is 200.

Must be set to true if the curve parameters have changed.

Default is false.

The type property is used for detecting the object type
in context of serialization/deserialization.

Returns a new curve with copied values from this instance.

Generates the Frenet Frames. Requires a curve definition in 3D space. Used
in geometries like TubeGeometry or ExtrudeGeometry.

The number of segments.

Whether the curve is closed or not.

Default is false.

Copies the values of the given curve to this instance.

The curve to copy.

Deserializes the curve from the given JSON.

The JSON holding the serialized curve.

Returns the total arc length of the curve.

Returns an array of cumulative segment lengths of the curve.

The number of divisions.

Default is this.arcLengthDivisions.

This method returns a vector in 2D or 3D space (depending on the curve definition)
for the given interpolation factor.

A interpolation factor representing a position on the curve. Must be in the range [0,1].

The optional target vector the result is written to.

This method returns a vector in 2D or 3D space (depending on the curve definition)
for the given interpolation factor. Unlike Curve#getPoint, this method honors the length
of the curve which equidistant samples.

A interpolation factor representing a position on the curve. Must be in the range [0,1].

The optional target vector the result is written to.

This method samples the curve via Curve#getPoint and returns an array of points representing
the curve shape.

The number of divisions.

Default is 5.

This method samples the curve via Curve#getPointAt and returns an array of points representing
the curve shape. Unlike Curve#getPoints, this method returns equi-spaced points across the entire
curve.

The number of divisions.

Default is 5.

Returns a unit vector tangent for the given interpolation factor.
If the derived curve does not implement its tangent derivation,
two points a small delta apart will be used to find its gradient
which seems to give a reasonable approximation.

The interpolation factor.

The optional target vector the result is written to.

Same as Curve#getTangent but with equidistant samples.

The interpolation factor.

The optional target vector the result is written to.

Given an interpolation factor in the range [0,1], this method returns an updated
interpolation factor in the same range that can be ued to sample equidistant points
from a curve.

The interpolation factor.

An optional distance on the curve.

Default is null.

Serializes the curve into JSON.

Update the cumulative segment distance cache. The method must be called
every time curve parameters are changed. If an updated curve is part of a
composed curve like CurvePath, this method must be called on the
composed curve, too.

src/extras/core/Curve.js

- Curve#getPointAt

- ObjectLoader#parse

