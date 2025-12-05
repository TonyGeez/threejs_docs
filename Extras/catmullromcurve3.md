# CatmullRomCurve3

A curve representing a Catmull-Rom spline.

Constructs a new Catmull-Rom curve.

An array of 3D points defining the curve.

Whether the curve is closed or not.

Default is false.

The curve type.

Default is 'centripetal'.

Tension of the curve.

Default is 0.5.

Whether the curve is closed or not.

Default is false.

The curve type.

Default is 'centripetal'.

This flag can be used for type testing.

Default is true.

An array of 3D points defining the curve.

Tension of the curve.

Default is 0.5.

Returns a point on the curve.

A interpolation factor representing a position on the curve. Must be in the range [0,1].

The optional target vector the result is written to.

src/extras/curves/CatmullRomCurve3.js

```javascript
//Create a closed wavey loop
const curve = new THREE.CatmullRomCurve3( [
	new THREE.Vector3( -10, 0, 10 ),
	new THREE.Vector3( -5, 5, 5 ),
	new THREE.Vector3( 0, 0, 0 ),
	new THREE.Vector3( 5, -5, 5 ),
	new THREE.Vector3( 10, 0, 10 )
] );
const points = curve.getPoints( 50 );
const geometry = new THREE.BufferGeometry().setFromPoints( points );
const material = new THREE.LineBasicMaterial( { color: 0xff0000 } );
// Create the final object to add to the scene
const curveObject = new THREE.Line( geometry, material );
```

