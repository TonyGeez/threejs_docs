# ShapePath

This class is used to convert a series of paths to an array of
shapes. It is specifically used in context of fonts and SVG.

Constructs a new shape path.

The color of the shape.

The current path that is being generated.

Default is null.

The paths that have been generated for this shape.

Default is null.

Adds an instance of CubicBezierCurve to the path by connecting
the current point with the given one.

The x coordinate of the first control point.

The y coordinate of the first control point.

The x coordinate of the second control point.

The y coordinate of the second control point.

The x coordinate of the end point.

The y coordinate of the end point.

Adds an instance of LineCurve to the path by connecting
the current point with the given one.

The x coordinate of the end point.

The y coordinate of the end point.

Creates a new path and moves it current point to the given one.

The x coordinate.

The y coordinate.

Adds an instance of QuadraticBezierCurve to the path by connecting
the current point with the given one.

The x coordinate of the control point.

The y coordinate of the control point.

The x coordinate of the end point.

The y coordinate of the end point.

Adds an instance of SplineCurve to the path by connecting
the current point with the given list of points.

An array of points in 2D space.

Converts the paths into an array of shapes.

By default solid shapes are  defined clockwise (CW) and holes are defined counterclockwise (CCW).
If this flag is set to true, then those are flipped.

src/extras/core/ShapePath.js

