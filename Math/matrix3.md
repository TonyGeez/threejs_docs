# Matrix3

Represents a 3x3 matrix.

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

Constructs a new 3x3 matrix. The arguments are supposed to be
in row-major order. If no arguments are provided, the constructor
initializes the matrix as an identity matrix.

1-1 matrix element.

1-2 matrix element.

1-3 matrix element.

2-1 matrix element.

2-2 matrix element.

2-3 matrix element.

3-1 matrix element.

3-2 matrix element.

3-3 matrix element.

A column-major list of matrix values.

This flag can be used for type testing.

Default is true.

Returns a matrix with copied values from this instance.

Copies the values of the given matrix to this instance.

The matrix to copy.

Computes and returns the determinant of this matrix.

Returns true if this matrix is equal with the given one.

The matrix to test for equality.

Extracts the basis of this matrix into the three axis vectors provided.

The basis's x axis.

The basis's y axis.

The basis's z axis.

Sets the elements of the matrix from the given array.

The matrix elements in column-major order.

Index of the first element in the array.

Default is 0.

Computes the normal matrix which is the inverse transpose of the upper
left 3x3 portion of the given 4x4 matrix.

The 4x4 matrix.

Sets this matrix to the 3x3 identity matrix.

Inverts this matrix, using the analytic method.
You can not invert with a determinant of zero. If you attempt this, the method produces
a zero matrix instead.

Sets this matrix as a 2D rotational transformation.

The rotation in radians.

Sets this matrix as a 2D scale transform.

The amount to scale in the X axis.

The amount to scale in the Y axis.

Sets this matrix as a 2D translation transform.

The amount to translate in the X axis or alternatively a translation vector.

The amount to translate in the Y axis.

Post-multiplies this matrix by the given 3x3 matrix.

The matrix to multiply with.

Multiples the given 3x3 matrices and stores the result
in this matrix.

The first matrix.

The second matrix.

Multiplies every component of the matrix by the given scalar.

The scalar.

Pre-multiplies this matrix by the given 3x3 matrix.

The matrix to multiply with.

Rotates this matrix by the given angle.

The rotation in radians.

Scales this matrix with the given scalar values.

The amount to scale in the X axis.

The amount to scale in the Y axis.

Sets the elements of the matrix.The arguments are supposed to be
in row-major order.

1-1 matrix element.

1-2 matrix element.

1-3 matrix element.

2-1 matrix element.

2-2 matrix element.

2-3 matrix element.

3-1 matrix element.

3-2 matrix element.

3-3 matrix element.

Set this matrix to the upper 3x3 matrix of the given 4x4 matrix.

The 4x4 matrix.

Sets the UV transform matrix from offset, repeat, rotation, and center.

Rotation, in radians. Positive values rotate counterclockwise.

Center x of rotation.

Center y of rotation

Writes the elements of this matrix to the given array. If no array is provided,
the method returns a new instance.

The target array holding the matrix elements in column-major order.

Default is [].

Index of the first element in the array.

Default is 0.

Translates this matrix by the given scalar values.

The amount to translate in the X axis.

The amount to translate in the Y axis.

Transposes this matrix in place.

Transposes this matrix into the supplied array, and returns itself unchanged.

An array to store the transposed matrix elements.

src/math/Matrix3.js

```javascript
m.elements = [ 11, 21, 31,
               12, 22, 32,
               13, 23, 33 ];
```

```javascript
const m = new THREE.Matrix();
m.set( 11, 12, 13,
       21, 22, 23,
       31, 32, 33 );
```

