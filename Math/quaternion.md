# Quaternion

Class for representing a Quaternion. Quaternions are used in three.js to represent rotations.

Iterating through a vector instance will yield its components (x, y, z, w) in
the corresponding order.

Note that three.js expects Quaternions to be normalized.

Constructs a new quaternion.

The x value of this quaternion.

Default is 0.

The y value of this quaternion.

Default is 0.

The z value of this quaternion.

Default is 0.

The w value of this quaternion.

Default is 1.

This flag can be used for type testing.

Default is true.

The w value of this quaternion.

Default is 1.

The x value of this quaternion.

Default is 0.

The y value of this quaternion.

Default is 0.

The z value of this quaternion.

Default is 0.

Returns the angle between this quaternion and the given one in radians.

The quaternion to compute the angle with.

Returns a new quaternion with copied values from this instance.

Returns the rotational conjugate of this quaternion. The conjugate of a
quaternion represents the same rotation in the opposite direction about
the rotational axis.

Copies the values of the given quaternion to this instance.

The quaternion to copy.

Calculates the dot product of this quaternion and the given one.

The quaternion to compute the dot product with.

Returns true if this quaternion is equal with the given one.

The quaternion to test for equality.

Sets this quaternion's components from the given array.

An array holding the quaternion component values.

The offset into the array.

Default is 0.

Sets the components of this quaternion from the given buffer attribute.

The buffer attribute holding quaternion data.

The index into the attribute.

Sets this quaternion to the identity quaternion; that is, to the
quaternion that represents "no rotation".

Inverts this quaternion via Quaternion#conjugate. The
quaternion is assumed to have unit length.

Computes the Euclidean length (straight-line length) of this quaternion,
considered as a 4 dimensional vector.

Computes the squared Euclidean length (straight-line length) of this quaternion,
considered as a 4 dimensional vector. This can be useful if you are comparing the
lengths of two quaternions, as this is a slightly more efficient calculation than
Quaternion#length.

Multiplies this quaternion by the given one.

The quaternion.

Multiplies the given quaternions and stores the result in this instance.

The first quaternion.

The second quaternion.

Normalizes this quaternion - that is, calculated the quaternion that performs
the same rotation as this one, but has a length equal to 1.

Pre-multiplies this quaternion by the given one.

The quaternion.

Sets this quaternion to a uniformly random, normalized quaternion.

Rotates this quaternion by a given angular step to the given quaternion.
The method ensures that the final quaternion will not overshoot q.

The target quaternion.

The angular step in radians.

Sets the quaternion components.

The x value of this quaternion.

The y value of this quaternion.

The z value of this quaternion.

The w value of this quaternion.

Sets this quaternion from the given axis and angle.

The normalized axis.

The angle in radians.

Sets this quaternion from the rotation specified by the given
Euler angles.

The Euler angles.

Whether the internal onChange callback should be executed or not.

Default is true.

Sets this quaternion from the given rotation matrix.

A 4x4 matrix of which the upper 3x3 of matrix is a pure rotation matrix (i.e. unscaled).

Sets this quaternion to the rotation required to rotate the direction vector
vFrom to the direction vector vTo.

The first (normalized) direction vector.

The second (normalized) direction vector.

Performs a spherical linear interpolation between quaternions.

The target quaternion.

The interpolation factor in the closed interval [0, 1].

Performs a spherical linear interpolation between the given quaternions
and stores the result in this quaternion.

The source quaternion.

The target quaternion.

The interpolation factor in the closed interval [0, 1].

Writes the components of this quaternion to the given array. If no array is provided,
the method returns a new instance.

The target array holding the quaternion components.

Default is [].

Index of the first element in the array.

Default is 0.

This methods defines the serialization result of this class. Returns the
numerical elements of this quaternion in an array of format [x, y, z, w].

Multiplies two quaternions. This implementation assumes the quaternion data are managed
in flat arrays.

The destination array.

An offset into the destination array.

The source array of the first quaternion.

An offset into the first source array.

The source array of the second quaternion.

An offset into the second source array.

Interpolates between two quaternions via SLERP. This implementation assumes the
quaternion data are managed in flat arrays.

The destination array.

An offset into the destination array.

The source array of the first quaternion.

An offset into the first source array.

The source array of the second quaternion.

An offset into the second source array.

The interpolation factor in the range [0,1].

src/math/Quaternion.js

```javascript
const quaternion = new THREE.Quaternion();
quaternion.setFromAxisAngle( new THREE.Vector3( 0, 1, 0 ), Math.PI / 2 );
const vector = new THREE.Vector3( 1, 0, 0 );
vector.applyQuaternion( quaternion );
```

- Quaternion#multiplyQuaternions.

- Quaternion#slerp

