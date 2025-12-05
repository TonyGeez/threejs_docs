# Euler

A class representing Euler angles.

Euler angles describe a rotational transformation by rotating an object on
its various axes in specified amounts per axis, and a specified axis
order.

Iterating through an instance will yield its components (x, y, z,
order) in the corresponding order.

Constructs a new euler instance.

The angle of the x axis in radians.

Default is 0.

The angle of the y axis in radians.

Default is 0.

The angle of the z axis in radians.

Default is 0.

A string representing the order that the rotations are applied.

Default is Euler.DEFAULT_ORDER.

This flag can be used for type testing.

Default is true.

A string representing the order that the rotations are applied.

Default is 'XYZ'.

The angle of the x axis in radians.

Default is 0.

The angle of the y axis in radians.

Default is 0.

The angle of the z axis in radians.

Default is 0.

The default Euler angle order.

Default is 'XYZ'.

Returns a new Euler instance with copied values from this instance.

Copies the values of the given Euler instance to this instance.

The Euler instance to copy.

Returns true if this Euler instance is equal with the given one.

The Euler instance to test for equality.

Sets this Euler instance's components to values from the given array. The first three
entries of the array are assign to the x,y and z components. An optional fourth entry
defines the Euler order.

An array holding the Euler component values.

Resets the euler angle with a new order by creating a quaternion from this
euler angle and then setting this euler angle with the quaternion and the
new order.

Warning: This discards revolution information.

A string representing the new order that the rotations are applied.

Sets the Euler components.

The angle of the x axis in radians.

The angle of the y axis in radians.

The angle of the z axis in radians.

A string representing the order that the rotations are applied.

Sets the angles of this Euler instance from a normalized quaternion.

A normalized Quaternion.

A string representing the order that the rotations are applied.

Whether the internal onChange callback should be executed or not.

Default is true.

Sets the angles of this Euler instance from a pure rotation matrix.

A 4x4 matrix of which the upper 3x3 of matrix is a pure rotation matrix (i.e. unscaled).

A string representing the order that the rotations are applied.

Whether the internal onChange callback should be executed or not.

Default is true.

Sets the angles of this Euler instance from the given vector.

The vector.

A string representing the order that the rotations are applied.

Writes the components of this Euler instance to the given array. If no array is provided,
the method returns a new instance.

The target array holding the Euler components.

Default is [].

Index of the first element in the array.

Default is 0.

src/math/Euler.js

```javascript
const a = new THREE.Euler( 0, 1, 1.57, 'XYZ' );
const b = new THREE.Vector3( 1, 0, 1 );
b.applyEuler(a);
```

