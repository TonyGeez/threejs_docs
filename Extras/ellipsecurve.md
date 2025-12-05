# EllipseCurve

A curve representing an ellipse.

Constructs a new ellipse curve.

The X center of the ellipse.

Default is 0.

The Y center of the ellipse.

Default is 0.

The radius of the ellipse in the x direction.

Default is 1.

The radius of the ellipse in the y direction.

Default is 1.

The start angle of the curve in radians starting from the positive X axis.

Default is 0.

The end angle of the curve in radians starting from the positive X axis.

Default is Math.PI*2.

Whether the ellipse is drawn clockwise or not.

Default is false.

The rotation angle of the ellipse in radians, counterclockwise from the positive X axis.

Default is 0.

Whether the ellipse is drawn clockwise or not.

Default is false.

The end angle of the curve in radians starting from the positive X axis.

Default is Math.PI*2.

The rotation angle of the ellipse in radians, counterclockwise from the positive X axis.

Default is 0.

The start angle of the curve in radians starting from the positive X axis.

Default is 0.

The X center of the ellipse.

Default is 0.

The Y center of the ellipse.

Default is 0.

This flag can be used for type testing.

Default is true.

The radius of the ellipse in the x direction.
Setting the this value equal to the EllipseCurve#yRadius will result in a circle.

Default is 1.

The radius of the ellipse in the y direction.
Setting the this value equal to the EllipseCurve#xRadius will result in a circle.

Default is 1.

Returns a point on the curve.

A interpolation factor representing a position on the curve. Must be in the range [0,1].

The optional target vector the result is written to.

src/extras/curves/EllipseCurve.js

```javascript
const curve = new THREE.EllipseCurve(
	0, 0,
	10, 10,
	0, 2 * Math.PI,
	false,
	0
);
const points = curve.getPoints( 50 );
const geometry = new THREE.BufferGeometry().setFromPoints( points );
const material = new THREE.LineBasicMaterial( { color: 0xff0000 } );
// Create the final object to add to the scene
const ellipse = new THREE.Line( geometry, material );
```

