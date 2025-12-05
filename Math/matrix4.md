# Matrix4

Represents a 4x4 matrix.

The most common use of a 4x4 matrix in 3D computer graphics is as a transformation matrix.
For an introduction to transformation matrices as used in WebGL, check out this tutorial

This allows a 3D vector representing a point in 3D space to undergo
transformations such as translation, rotation, shear, scale, reflection,
orthogonal or perspective projection and so on, by being multiplied by the
matrix. This is known as applying the matrix to the vector.

A Note on Row-Major and Column-Major Ordering:

The constructor and Matrix3#set method take arguments in
row-major
order, while internally they are stored in the Matrix3#elements array in column-major order.
This means that calling:

will result in the elements array containing:

and internally all calculations are performed using column-major ordering.
However, as the actual ordering makes no difference mathematically and
most people are used to thinking about matrices in row-major order, the
three.js documentation shows matrices in row-major order. Just bear in
mind that if you are reading the source code, you'll have to take the
transpose of any matrices outlined here to make sense of the calculations.

Constructs a new 4x4 matrix. The arguments are supposed to be
in row-major order. If no arguments are provided, the constructor
initializes the matrix as an identity matrix.

1-1 matrix element.

1-2 matrix element.

1-3 matrix element.

1-4 matrix element.

2-1 matrix element.

2-2 matrix element.

2-3 matrix element.

2-4 matrix element.

3-1 matrix element.

3-2 matrix element.

3-3 matrix element.

3-4 matrix element.

4-1 matrix element.

4-2 matrix element.

4-3 matrix element.

4-4 matrix element.

A column-major list of matrix values.

This flag can be used for type testing.

Default is true.

Returns a matrix with copied values from this instance.

Sets this matrix to the transformation composed of the given position,
rotation (Quaternion) and scale.

The position vector.

The rotation as a Quaternion.

The scale vector.

Copies the values of the given matrix to this instance.

The matrix to copy.

Copies the translation component of the given matrix
into this matrix's translation component.

The matrix to copy the translation component.

Decomposes this matrix into its position, rotation and scale components
and provides the result in the given objects.

Note: Not all matrices are decomposable in this way. For example, if an
object has a non-uniformly scaled parent, then the object's world matrix
may not be decomposable, and this method may not be appropriate.

The position vector.

The rotation as a Quaternion.

The scale vector.

Computes and returns the determinant of this matrix.

Based on the method outlined here.

Returns true if this matrix is equal with the given one.

The matrix to test for equality.

Extracts the basis of this matrix into the three axis vectors provided.

The basis's x axis.

The basis's y axis.

The basis's z axis.

Extracts the rotation component of the given matrix
into this matrix's rotation component.

Note: This method does not support reflection matrices.

The matrix.

Sets the elements of the matrix from the given array.

The matrix elements in column-major order.

Index of the first element in the array.

Default is 0.

Gets the maximum scale value of the three axes.

Sets this matrix to the 4x4 identity matrix.

Inverts this matrix, using the analytic method.
You can not invert with a determinant of zero. If you attempt this, the method produces
a zero matrix instead.

Sets the rotation component of the transformation matrix, looking from eye towards
target, and oriented by the up-direction.

The eye vector.

The target vector.

The up vector.

Sets the given basis vectors to this matrix.

The basis's x axis.

The basis's y axis.

The basis's z axis.

Creates a orthographic projection matrix. This is used internally by
OrthographicCamera#updateProjectionMatrix.

Left boundary of the viewing frustum at the near plane.

Right boundary of the viewing frustum at the near plane.

Top boundary of the viewing frustum at the near plane.

Bottom boundary of the viewing frustum at the near plane.

The distance from the camera to the near plane.

The distance from the camera to the far plane.

The coordinate system.

Default is WebGLCoordinateSystem.

Whether to use a reversed depth.

Default is false.

Creates a perspective projection matrix. This is used internally by
PerspectiveCamera#updateProjectionMatrix.

Left boundary of the viewing frustum at the near plane.

Right boundary of the viewing frustum at the near plane.

Top boundary of the viewing frustum at the near plane.

Bottom boundary of the viewing frustum at the near plane.

The distance from the camera to the near plane.

The distance from the camera to the far plane.

The coordinate system.

Default is WebGLCoordinateSystem.

Whether to use a reversed depth.

Default is false.

Sets this matrix as a rotational transformation around the given axis by
the given angle.

This is a somewhat controversial but mathematically sound alternative to
rotating via Quaternions. See the discussion here.

The normalized rotation axis.

The rotation in radians.

Sets the rotation component (the upper left 3x3 matrix) of this matrix to
the rotation specified by the given Euler angles. The rest of
the matrix is set to the identity. Depending on the Euler#order,
there are six possible outcomes. See this page
for a complete list.

The Euler angles.

Sets the rotation component of this matrix to the rotation specified by
the given Quaternion as outlined here
The rest of the matrix is set to the identity.

The Quaternion.

Sets this matrix as a rotational transformation around the X axis by
the given angle.

The rotation in radians.

Sets this matrix as a rotational transformation around the Y axis by
the given angle.

The rotation in radians.

Sets this matrix as a rotational transformation around the Z axis by
the given angle.

The rotation in radians.

Sets this matrix as a scale transformation.

The amount to scale in the X axis.

The amount to scale in the Y axis.

The amount to scale in the Z axis.

Sets this matrix as a shear transformation.

The amount to shear X by Y.

The amount to shear X by Z.

The amount to shear Y by X.

The amount to shear Y by Z.

The amount to shear Z by X.

The amount to shear Z by Y.

Sets this matrix as a translation transform from the given vector.

The amount to translate in the X axis or alternatively a translation vector.

The amount to translate in the Y axis.

The amount to translate in the z axis.

Post-multiplies this matrix by the given 4x4 matrix.

The matrix to multiply with.

Multiples the given 4x4 matrices and stores the result
in this matrix.

The first matrix.

The second matrix.

Multiplies every component of the matrix by the given scalar.

The scalar.

Pre-multiplies this matrix by the given 4x4 matrix.

The matrix to multiply with.

Multiplies the columns of this matrix by the given vector.

The scale vector.

Sets the elements of the matrix.The arguments are supposed to be
in row-major order.

1-1 matrix element.

1-2 matrix element.

1-3 matrix element.

1-4 matrix element.

2-1 matrix element.

2-2 matrix element.

2-3 matrix element.

2-4 matrix element.

3-1 matrix element.

3-2 matrix element.

3-3 matrix element.

3-4 matrix element.

4-1 matrix element.

4-2 matrix element.

4-3 matrix element.

4-4 matrix element.

Set the upper 3x3 elements of this matrix to the values of given 3x3 matrix.

The 3x3 matrix.

Sets the position component for this matrix from the given vector,
without affecting the rest of the matrix.

The x component of the vector or alternatively the vector object.

The y component of the vector.

The z component of the vector.

Writes the elements of this matrix to the given array. If no array is provided,
the method returns a new instance.

The target array holding the matrix elements in column-major order.

Default is [].

Index of the first element in the array.

Default is 0.

Transposes this matrix in place.

src/math/Matrix4.js

```javascript
m.elements = [ 11, 21, 31, 41,
               12, 22, 32, 42,
               13, 23, 33, 43,
               14, 24, 34, 44 ];
```

```javascript
const m = new THREE.Matrix4();
m.set( 11, 12, 13, 14,
       21, 22, 23, 24,
       31, 32, 33, 34,
       41, 42, 43, 44 );
```

