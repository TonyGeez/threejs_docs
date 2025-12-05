# Vector4

Class representing a 4D vector. A 4D vector is an ordered quadruplet of numbers
(labeled x, y, z and w), which can be used to represent a number of things, such as:

There are other things a 4D vector can be used to represent, however these
are the most common uses in three.js.

Iterating through a vector instance will yield its components (x, y, z, w) in
the corresponding order.

Constructs a new 4D vector.

The x value of this vector.

Default is 0.

The y value of this vector.

Default is 0.

The z value of this vector.

Default is 0.

The w value of this vector.

Default is 1.

Alias for Vector4#w.

This flag can be used for type testing.

Default is true.

The w value of this vector.

Alias for Vector4#z.

The x value of this vector.

The y value of this vector.

The z value of this vector.

Adds the given vector to this instance.

The vector to add.

Adds the given scalar value to all components of this instance.

The scalar to add.

Adds the given vector scaled by the given factor to this instance.

The vector.

The factor that scales v.

Adds the given vectors and stores the result in this instance.

The first vector.

The second vector.

Multiplies this vector with the given 4x4 matrix.

The 4x4 matrix.

The components of this vector are rounded up to the nearest integer value.

If this vector's x, y, z or w value is greater than the max vector's x, y, z or w
value, it is replaced by the corresponding value.
If this vector's x, y, z or w value is less than the min vector's x, y, z or w value,
it is replaced by the corresponding value.

The minimum x, y and z values.

The maximum x, y and z values in the desired range.

If this vector's length is greater than the max value, it is replaced by
the max value.
If this vector's length is less than the min value, it is replaced by the
min value.

The minimum value the vector length will be clamped to.

The maximum value the vector length will be clamped to.

If this vector's x, y, z or w values are greater than the max value, they are
replaced by the max value.
If this vector's x, y, z or w values are less than the min value, they are
replaced by the min value.

The minimum value the components will be clamped to.

The maximum value the components will be clamped to.

Returns a new vector with copied values from this instance.

Copies the values of the given vector to this instance.

The vector to copy.

Divides this instance by the given vector.

The vector to divide.

Divides this vector by the given scalar.

The scalar to divide.

Calculates the dot product of the given vector with this instance.

The vector to compute the dot product with.

Returns true if this vector is equal with the given one.

The vector to test for equality.

The components of this vector are rounded down to the nearest integer value.

Sets this vector's x value to be array[ offset ], y value to be array[ offset + 1 ],
z value to be array[ offset + 2 ], w value to be array[ offset + 3 ].

An array holding the vector component values.

The offset into the array.

Default is 0.

Sets the components of this vector from the given buffer attribute.

The buffer attribute holding vector data.

The index into the attribute.

Returns the value of the vector component which matches the given index.

The component index. 0 equals to x, 1 equals to y,
2 equals to z, 3 equals to w.

Computes the  Euclidean length (straight-line length) from (0, 0, 0, 0) to (x, y, z, w).

Computes the square of the Euclidean length (straight-line length) from
(0, 0, 0, 0) to (x, y, z, w). If you are comparing the lengths of vectors, you should
compare the length squared instead as it is slightly more efficient to calculate.

Linearly interpolates between the given vector and this instance, where
alpha is the percent distance along the line - alpha = 0 will be this
vector, and alpha = 1 will be the given one.

The vector to interpolate towards.

The interpolation factor, typically in the closed interval [0, 1].

Linearly interpolates between the given vectors, where alpha is the percent
distance along the line - alpha = 0 will be first vector, and alpha = 1 will
be the second one. The result is stored in this instance.

The first vector.

The second vector.

The interpolation factor, typically in the closed interval [0, 1].

Computes the Manhattan length of this vector.

If this vector's x, y, z or w value is less than the given vector's x, y, z or w
value, replace that value with the corresponding max value.

The vector.

If this vector's x, y, z or w value is greater than the given vector's x, y, z or w
value, replace that value with the corresponding min value.

The vector.

Multiplies the given vector with this instance.

The vector to multiply.

Multiplies the given scalar value with all components of this instance.

The scalar to multiply.

Inverts this vector - i.e. sets x = -x, y = -y, z = -z, w = -w.

Converts this vector to a unit vector - that is, sets it equal to a vector
with the same direction as this one, but with a vector length of 1.

Sets each component of this vector to a pseudo-random value between 0 and
1, excluding 1.

The components of this vector are rounded to the nearest integer value

The components of this vector are rounded towards zero (up if negative,
down if positive) to an integer value.

Sets the vector components.

The value of the x component.

The value of the y component.

The value of the z component.

The value of the w component.

Sets the x, y and z components of this
vector to the quaternion's axis and w to the angle.

The Quaternion to set.

Sets the x, y and z components of this
vector to the axis of rotation and w to the angle.

A 4x4 matrix of which the upper left 3x3 matrix is a pure rotation matrix.

Allows to set a vector component with an index.

The component index. 0 equals to x, 1 equals to y,
2 equals to z, 3 equals to w.

The value to set.

Sets the vector components to the position elements of the
given transformation matrix.

The 4x4 matrix.

Sets this vector to a vector with the same direction as this one, but
with the specified length.

The new length of this vector.

Sets the vector components to the same value.

The value to set for all vector components.

Sets the vector's w component to the given value

The value to set.

Sets the vector's x component to the given value

The value to set.

Sets the vector's y component to the given value

The value to set.

Sets the vector's z component to the given value

The value to set.

Subtracts the given vector from this instance.

The vector to subtract.

Subtracts the given scalar value from all components of this instance.

The scalar to subtract.

Subtracts the given vectors and stores the result in this instance.

The first vector.

The second vector.

Writes the components of this vector to the given array. If no array is provided,
the method returns a new instance.

The target array holding the vector components.

Default is [].

Index of the first element in the array.

Default is 0.

src/math/Vector4.js

```javascript
const a = new THREE.Vector4( 0, 1, 0, 0 );
//no arguments; will be initialised to (0, 0, 0, 1)
const b = new THREE.Vector4( );
const d = a.dot( b );
```

- A point in 4D space.
- A direction and length in 4D space. In three.js the length will
always be the Euclidean distance(straight-line distance) from (0, 0, 0, 0) to (x, y, z, w)
and the direction is also measured from (0, 0, 0, 0) towards (x, y, z, w).
- Any arbitrary ordered quadruplet of numbers.

