# Path

Curve → CurvePath →

A 2D path representation. The class provides methods for creating paths
and contours of 2D shapes similar to the 2D Canvas API.

Constructs a new path.

An array of 2D points defining the path.

The current offset of the path. Any new curve added will start here.

Adds an absolutely positioned arc as an instance of EllipseCurve to the path.

The x coordinate of the center of the arc.

Default is 0.

The y coordinate of the center of the arc.

Default is 0.

The radius of the arc.

Default is 1.

The start angle in radians.

Default is 0.

The end angle in radians.

Default is Math.PI*2.

Whether to sweep the arc clockwise or not.

Default is false.

Adds an absolutely positioned ellipse as an instance of EllipseCurve to the path.

The x coordinate of the absolute center of the ellipse.

Default is 0.

The y coordinate of the absolute center of the ellipse.

Default is 0.

The radius of the ellipse in the x axis.

Default is 1.

The radius of the ellipse in the y axis.

Default is 1.

The start angle in radians.

Default is 0.

The end angle in radians.

Default is Math.PI*2.

Whether to sweep the ellipse clockwise or not.

Default is false.

The rotation angle of the ellipse in radians, counterclockwise from the positive X axis.

Default is 0.

Adds an arc as an instance of EllipseCurve to the path, positioned relative
to the current point.

The x coordinate of the center of the arc offsetted from the previous curve.

Default is 0.

The y coordinate of the center of the arc offsetted from the previous curve.

Default is 0.

The radius of the arc.

Default is 1.

The start angle in radians.

Default is 0.

The end angle in radians.

Default is Math.PI*2.

Whether to sweep the arc clockwise or not.

Default is false.

Adds an instance of CubicBezierCurve to the path by connecting
the current point with the given one.

The x coordinate of the first control point.

The y coordinate of the first control point.

The x coordinate of the second control point.

The y coordinate of the second control point.

The x coordinate of the end point.

The y coordinate of the end point.

Adds an ellipse as an instance of EllipseCurve to the path, positioned relative
to the current point

The x coordinate of the center of the ellipse offsetted from the previous curve.

Default is 0.

The y coordinate of the center of the ellipse offsetted from the previous curve.

Default is 0.

The radius of the ellipse in the x axis.

Default is 1.

The radius of the ellipse in the y axis.

Default is 1.

The start angle in radians.

Default is 0.

The end angle in radians.

Default is Math.PI*2.

Whether to sweep the ellipse clockwise or not.

Default is false.

The rotation angle of the ellipse in radians, counterclockwise from the positive X axis.

Default is 0.

Adds an instance of LineCurve to the path by connecting
the current point with the given one.

The x coordinate of the end point.

The y coordinate of the end point.

Moves Path#currentPoint to the given point.

The x coordinate.

The y coordinate.

Adds an instance of QuadraticBezierCurve to the path by connecting
the current point with the given one.

The x coordinate of the control point.

The y coordinate of the control point.

The x coordinate of the end point.

The y coordinate of the end point.

Creates a path from the given list of points. The points are added
to the path as instances of LineCurve.

An array of 2D points.

Adds an instance of SplineCurve to the path by connecting
the current point with the given list of points.

An array of points in 2D space.

src/extras/core/Path.js

```javascript
const path = new THREE.Path();
path.lineTo( 0, 0.8 );
path.quadraticCurveTo( 0, 1, 0.2, 1 );
path.lineTo( 1, 1 );
const points = path.getPoints();
const geometry = new THREE.BufferGeometry().setFromPoints( points );
const material = new THREE.LineBasicMaterial( { color: 0xffffff } );
const line = new THREE.Line( geometry, material );
scene.add( line );
```

