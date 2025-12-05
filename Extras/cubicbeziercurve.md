# CubicBezierCurve

A curve representing a 2D Cubic Bezier curve.

Constructs a new Cubic Bezier curve.

The start point.

The first control point.

The second control point.

The end point.

This flag can be used for type testing.

Default is true.

The start point.

The first control point.

The second control point.

The end point.

Returns a point on the curve.

A interpolation factor representing a position on the curve. Must be in the range [0,1].

The optional target vector the result is written to.

src/extras/curves/CubicBezierCurve.js

```javascript
const curve = new THREE.CubicBezierCurve(
	new THREE.Vector2( - 0, 0 ),
	new THREE.Vector2( - 5, 15 ),
	new THREE.Vector2( 20, 15 ),
	new THREE.Vector2( 10, 0 )
);
const points = curve.getPoints( 50 );
const geometry = new THREE.BufferGeometry().setFromPoints( points );
const material = new THREE.LineBasicMaterial( { color: 0xff0000 } );
// Create the final object to add to the scene
const curveObject = new THREE.Line( geometry, material );
```

